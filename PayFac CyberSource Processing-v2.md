# PayFac Clearing & Settlement via CyberSource

## 1. Architectural Shift: Direct Visa vs. CyberSource-Integrated PayFac

Integrating **CyberSource (Visa Acceptance Solutions)** fundamentally shifts a Payment Facilitator’s (PayFac) technical responsibilities. Instead of building and maintaining direct `BASE I` ISO 8583 authorization pipes, 3-D Secure (3DS) directory server connections, and raw `BASE II` clearing generators from scratch, CyberSource acts as the **front-end acceptance, authentication, and capture orchestrator**, while the PayFac (or its Acquiring Processor) retains the **back-end clearing and settlement engine**.

In short: **CyberSource handles the real-time transaction lifecycle (Authentication, Authorization, and Capture) and delivers a pre-formatted clearing file (`TC33.A`) at cut-off so the PayFac can execute `BASE II` clearing and settlement.**

### Lifecycle Comparison Matrix

| Lifecycle Stage | Direct Visa Integration (No CyberSource) | CyberSource-Integrated PayFac |
| :--- | :--- | :--- |
| **Authentication** | PayFac builds 3DS Server integration; manually maps `CAVV`/`ECI` into ISO 8583 & `TCR 5`. | CyberSource runs EMV 3DS 2.x natively and persists `CAVV`/`ECI` directly into the Auth & `TC33.A` records. |
| **Authorization** | PayFac maintains ISO 8583 `BASE I` switch & EA Server TCP/IP socket connections. | PayFac calls CyberSource REST APIs; CyberSource handles `BASE I` translation & `PFID`/`Sub-MID` tagging. |
| **Clearing Input** | PayFac builds raw 168-byte `TC05` (`TCR 0, 1, 5, 7`) records from internal database logs. | CyberSource delivers pre-formatted **`TC33.A` (`TC33-CAP`)**; PayFac converts `TC33.A` → `TC05` for Edit Package `EPOUT`. |
| **Settlement** | Visa settles net funds via `VSS-110` to Sponsor Bank → PayFac Nodal Account. | **Unchanged.** CyberSource does not hold funds; Visa settles net funds to Sponsor Bank → PayFac Nodal Account. |

---

## 2. Online Payment Gateway (PG) Flow via CyberSource (Card-Not-Present)

### Why EMV 3DS 2.x Uses a Dual-Channel Handshake
During an EMV 3DS 2.x challenge (e.g., OTP or biometric step-up), two separate communication channels run in parallel:
1. **Back-Channel (Server-to-Server `RReq`/`RRes`):** Once the cardholder completes the OTP in the Issuer ACS iframe, the ACS sends a cryptographically signed **Results Request (`RReq`)** directly to the Visa Directory Server, which forwards it to CyberSource's 3DS Server. This back-channel carries the genuine **`CAVV`** and **`ECI`**.
2. **Front-Channel (Browser Iframe `CRes` Notification):** Simultaneously, the ACS performs an HTTP Form POST (`CRes` notification) through the customer's browser to the PG's `returnUrl` solely to close the iframe and signal that the challenge finished. For security, this browser payload **never contains the `CAVV`**.
3. **Bundled Validation & Authorization:** Rather than making a separate network call to validate the `CRes`, the PG passes `authenticationTransactionId` directly inside `POST /pts/v2/payments`. CyberSource internally verifies the back-channel `RReq`, attaches the `CAVV`/`ECI`, and executes `BASE I` authorization in a single API call.

### Sequence Diagram: Online PG Flow

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Cardholder (Browser)
    participant PG as PayFac / PG Backend
    participant CS as CyberSource (3DS + Gateway)
    participant VisaDS as Visa DS / Issuer ACS
    participant VisaNet as VisaNet (BASE I & BASE II)
    participant EP as PayFac Edit Package & EA
    participant Bank as Sponsor Bank (Nodal)

    %% --- PHASE 1: AUTHENTICATION ---
    Note over Customer, VisaDS: Phase 1: Authentication (EMV 3DS 2.x Dual-Channel)
    Customer->>PG: 1. Enters card details at checkout
    PG->>CS: 2. POST /risk/v1/authentication-setups (PAN)
    CS-->>PG: 3. Returns JWT + DeviceDataCollectionUrl
    PG-->>Customer: 4. Loads hidden iframe for Device Fingerprinting
    Customer->>CS: 5. Browser posts device telemetry to CyberSource
    PG->>CS: 6. POST /risk/v1/authentications (Check Enrollment)
    Note right of CS: CyberSource builds EMV 3DS AReq<br/>from REST payload
    CS->>VisaDS: 7. Sends AReq (Authentication Request)
    VisaDS-->>CS: 8. Returns ARes (Frictionless Y or Challenge C + ACS URL)
    CS-->>PG: 9. Returns status + Step-Up JWT (if Challenge)

    alt Challenge Required (OTP / Biometric Step-Up)
        PG-->>Customer: 10a. Renders Step-Up Challenge iframe (ACS URL)
        Customer->>VisaDS: 10b. Enters OTP / Biometric directly with Issuer ACS
        VisaDS->>CS: 10c. Back-Channel RReq (CAVV + ECI) via Visa DS
        CS-->>VisaDS: 10d. Back-Channel RRes (Acknowledged)
        VisaDS-->>PG: 10e. Front-Channel CRes browser POST to returnUrl
    end

    %% --- PHASE 2: AUTHORIZATION & CAPTURE ---
    Note over PG, VisaNet: Phase 2: Bundled Validation, Authorization (BASE I) & Capture
    PG->>CS: 11. POST /pts/v2/payments (Auth + Capture, AuthTransID, PFID, Sub-MID)
    Note right of CS: CyberSource links RReq CAVV/ECI<br/>from AuthTransID automatically
    CS->>VisaNet: 12. Routes BASE I ISO 8583 (0100/0200) Auth Request
    VisaNet-->>CS: 13. Returns Auth Code + Visa Tran ID (Approval)
    CS-->>PG: 14. Returns Approved + Request ID
    PG-->>Customer: 15. Displays Payment Success

    %% --- PHASE 3: CLEARING & SETTLEMENT ---
    Note over CS, Bank: Phase 3: End-of-Day Clearing (TC33.A to TC05) & Settlement
    CS->>EP: 16. Delivers daily TC33.A Capture File (CP01 w/ Tran ID & CAVV)
    EP->>EP: 17. Converts TC33.A to TC05 (Sales) + ARN; runs EPOUT
    EP->>VisaNet: 18. Transmits CTF (TC90/TC91/TC05/TC92) via EA Server
    VisaNet-->>EP: 19. Returns Incoming CTF (TC33 Advices / TC01 Rejects) + EP747
    VisaNet->>Bank: 20. Wires Net Settlement Funds (Gross - Interchange - Fees)
    Bank->>PG: 21. Sweeps net funds to PayFac Nodal Account for Sub-Merchant Payout
```

---

## 3. POS Terminal Flow via CyberSource (Card-Present)

In a physical Card-Present terminal flow (e.g., Android/Linux smart POS terminals), **EMV 3DS (`AReq`) is not used**. Authentication occurs locally between the EMV chip/PIN pad and the card via Offline Data Authentication (ODA) and cryptogram generation (`ARQC`). CyberSource receives the encrypted EMV TLV tags and PIN block via its Card-Present API and preserves them in the `TC33.A` capture file so the PayFac's Edit Package can populate **`TC05 TCR 7`** (EMV Chip Data).

### Sequence Diagram: POS Terminal Flow

```mermaid
sequenceDiagram
    autonumber
    actor Cardholder as Cardholder (Tap / Dip)
    participant POS as POS Terminal (EMV Kernel)
    participant Switch as PayFac Terminal Switch
    participant CS as CyberSource (Card-Present API)
    participant VisaNet as VisaNet (BASE I & BASE II)
    participant EP as PayFac Edit Package & EA
    participant Bank as Sponsor Bank (Nodal)

    %% --- PHASE 1: LOCAL EMV AUTHENTICATION ---
    Note over Cardholder, POS: Phase 1: Card-Present Authentication (EMV Chip & PIN)
    Cardholder->>POS: 1. Taps or Dips EMV Card & Enters PIN
    POS->>POS: 2. Performs Offline Data Auth (ODA) & PIN verification
    POS->>POS: 3. EMV Chip generates ARQC Cryptogram + TLV Tags

    %% --- PHASE 2: AUTHORIZATION & TERMINAL CAPTURE ---
    Note over POS, VisaNet: Phase 2: Real-Time Authorization (BASE I) & ARPC Validation
    POS->>Switch: 4. Sends encrypted payload (EMV TLV Tags, PIN Block)
    Switch->>CS: 5. POST /pts/v2/payments (Card-Present Auth + Capture, PFID, Sub-MID)
    CS->>VisaNet: 6. Routes BASE I ISO 8583 (Field 55 EMV + Field 52 PIN)
    VisaNet-->>CS: 7. Issuer validates ARQC/PIN; returns Auth Code + ARPC
    CS-->>Switch: 8. Returns Approval + ARPC + Request ID
    Switch-->>POS: 9. Sends Approval + ARPC to Terminal
    POS->>Cardholder: 10. Card validates ARPC, generates TC Certificate & prints receipt

    %% --- PHASE 3: CLEARING & SETTLEMENT ---
    Note over CS, Bank: Phase 3: End-of-Day Clearing (TC33.A to TC05 w/ TCR 7) & Settlement
    CS->>EP: 11. Delivers daily TC33.A Capture File (CP01 w/ EMV Tags)
    EP->>EP: 12. Converts TC33.A to TC05 (TCR 0, 1, 5, and TCR 7); runs EPOUT
    EP->>VisaNet: 13. Transmits CTF (TC90/TC91/TC05/TC92) via EA Server
    VisaNet-->>EP: 14. Returns Incoming CTF (TC33 Advices / TC01 Rejects) + EP747
    VisaNet->>Bank: 15. Wires Net Settlement Funds to Sponsor Bank
    Bank->>Switch: 16. Sweeps funds to PayFac Nodal Account for Merchant Payout
```

---

## 4. Channel Comparison: PG vs. POS Terminal

| Dimension | Online Payment Gateway (PG) Flow | POS Terminal Flow |
| :--- | :--- | :--- |
| **Authentication Mechanism** | **EMV 3DS 2.x** (`Setup` → `Check Enrollment` → `Validate`) via CyberSource Payer Auth API. | **EMV Chip (`ARQC` / `ARPC`) + PIN** executed on physical POS terminal hardware. |
| **Who builds `AReq`?** | **CyberSource's 3DS Server** builds `AReq` behind the scenes when `/risk/v1/authentications` is called. | **Not applicable** (3DS applies only to Card-Not-Present e-commerce). |
| **Cryptographic Proof in Auth** | **`CAVV` / `AAV`** & **`ECI`** value injected by CyberSource into `BASE I` Field 48/126. | **EMV TLV Tags** (`9F26` ARQC, `95` TVR, `9F36` ATC) & **PIN Block** sent in `BASE I` Field 55/52. |
| **Resulting `TC05` Clearing Lines** | `TCR 0` + `TCR 1` + **`TCR 5`** (contains 3DS `Tran ID`, `CAVV`, and `ECI`). | `TCR 0` + `TCR 1` + `TCR 5` + **`TCR 7`** (contains EMV Chip Cryptogram & Terminal Verification Results). |
| **Reconciliation Chain** | CyberSource Capture Report → `TC33.A` → `TC05` → `TC33` Advice → `VSS-110` Bank Wire. | POS Batch Close → CyberSource Capture Report → `TC33.A` → `TC05` → `TC33` Advice → `VSS-110`. |
