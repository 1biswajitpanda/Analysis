# PayFac Clearing, Settlement & Acceptance Architecture with CyberSource

## 1. Architectural Shift: Direct Visa vs. CyberSource Integration

Integrating **CyberSource (Visa Acceptance Solutions)** transforms a Payment Facilitator's (PayFac) technical architecture. Instead of building and maintaining direct `BASE I` ISO 8583 authorization pipes, EMV 3-D Secure directory server connections, and raw `BASE II` clearing generators from scratch, CyberSource acts as the **front-end acceptance, authentication, and capture orchestrator**, while the PayFac (or its Sponsor Acquiring Processor) retains the **back-end clearing and settlement engine**.

In short: **CyberSource handles real-time transaction acceptance (Authentication, Authorization, and Capture) and delivers a pre-formatted clearing feed (`TC33.A`) at end-of-day so the PayFac can execute `BASE II` settlement.**

| Lifecycle Stage | Direct Visa Integration (Without CyberSource) | CyberSource-Integrated PayFac |
| :--- | :--- | :--- |
| **Authentication** | PayFac integrates directly with a 3DS Server; manually maps `CAVV`/`ECI` into ISO 8583 & `TC05 TCR 5`. | CyberSource executes EMV 3DS 2.x natively and auto-injects `CAVV`/`ECI` into Auth & `TC33.A`. |
| **Authorization** | PayFac maintains ISO 8583 `BASE I` switch & EA Server socket connections. | PayFac calls CyberSource REST APIs; CyberSource handles `BASE I` translation & `PFID`/`Sub-MID` tagging. |
| **Clearing Input** | PayFac builds raw 168-byte `TC05` (`TCR 0,1,5,7`) records from internal database logs. | CyberSource delivers pre-formatted **`TC33.A` (`TC33-CAP`)**; PayFac converts `TC33.A` to `TC05` for Edit Package `EPOUT`. |
| **Settlement** | Visa settles net funds via `VSS-110` to Sponsor Bank, which sweeps to PayFac Nodal Account. | **Unchanged.** CyberSource does not move funds; Visa settles to Sponsor Bank -> PayFac Nodal Account. |

---

## 2. How EMV 3DS 2.x Dual-Channel Authentication Works with CyberSource

Your Payment Gateway (PG) does **not** build or send a raw EMV 3DS `AReq` message directly to Visa. Instead, your PG calls CyberSource's REST Payer Authentication APIs (`/risk/v1/authentication-setups` and `/risk/v1/authentications`). CyberSource's built-in 3DS Server translates your REST request into the formal EMV 3DS `AReq` and routes it to the Visa Directory Server (DS) and Issuer Access Control Server (ACS).

When an Issuer ACS requires a step-up challenge (e.g., OTP or biometric prompt), EMV 3DS 2.x uses a **dual-channel handshake**:
1. **Back-Channel (Server-to-Server `RReq` / `RRes`):** Once the cardholder submits the OTP, the Issuer ACS sends the cryptographic Results Request (`RReq`) containing the genuine **`CAVV`** and **`ECI`** directly to the Visa Directory Server -> CyberSource 3DS Server.
2. **Front-Channel (Browser Iframe Redirect `CRes`):** Simultaneously, the Issuer ACS posts a lightweight Challenge Response (`CRes`) notification to your PG's `returnUrl` inside the customer's browser to close the challenge iframe and trigger authorization. Because browser traffic is untrusted, this front-channel `CRes` does **not** contain the `CAVV`.
3. **Bundled Validation + Authorization:** Rather than making a separate validation API call, your PG passes `authenticationTransactionId` directly into `POST /pts/v2/payments`. CyberSource retrieves the verified `CAVV`/`ECI` from its back-channel `RReq` session and immediately fires the `BASE I` authorization.

---

## 3. Flow 1: Online Payment Gateway (PG) Flow via CyberSource (Card-Not-Present)

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Cardholder Browser
    participant PG as PayFac PG Backend
    participant CS as CyberSource API and 3DS
    participant VisaDS as Visa DS and Issuer ACS
    participant VisaNet as VisaNet BASE I and II
    participant EP as PayFac Edit Package
    participant Bank as Sponsor Bank Nodal

    Note over Customer, VisaDS: Phase 1 - Authentication via EMV 3DS 2.x
    Customer->>PG: 1. Enters card details at checkout
    PG->>CS: 2. POST authentication-setups
    CS-->>PG: 3. Returns JWT and DeviceDataCollectionUrl
    PG-->>Customer: 4. Loads hidden device fingerprinting iframe
    Customer->>CS: 5. Browser posts device telemetry
    PG->>CS: 6. POST authentications Check Enrollment
    CS->>VisaDS: 7. Sends EMV 3DS AReq
    VisaDS-->>CS: 8. Returns ARes Frictionless Y or Challenge C
    CS-->>PG: 9. Returns status and Step-Up JWT

    alt Challenge Required
        PG-->>Customer: 10a. Renders Step-Up ACS iframe
        Customer->>VisaDS: 10b. Submits OTP or Biometric to Issuer ACS
        VisaDS->>CS: 10c. Back-channel RReq with CAVV and ECI
        CS-->>VisaDS: 10d. Acknowledges RRes
        VisaDS-->>PG: 10e. Front-channel CRes redirect to returnUrl
    end

    Note over PG, VisaNet: Phase 2 - Bundled Validation, Auth, and Capture
    PG->>CS: 11. POST payments with authenticationTransactionId
    CS->>VisaNet: 12. Routes BASE I ISO 8583 Auth with CAVV and ECI
    VisaNet-->>CS: 13. Returns Auth Code and Visa Tran ID
    CS-->>PG: 14. Returns Approved and Request ID
    PG-->>Customer: 15. Displays Payment Success

    Note over CS, Bank: Phase 3 - Clearing TC33.A to TC05 and Settlement
    CS->>EP: 16. Delivers daily TC33.A Capture File
    EP->>EP: 17. Maps TC33.A to TC05, adds ARN, runs EPOUT
    EP->>VisaNet: 18. Transmits CTF TC90 TC91 TC05 TC92
    VisaNet-->>EP: 19. Returns TC33 Advices, TC01 Rejects, and EP747
    VisaNet->>Bank: 20. Wires Net Settlement Funds
    Bank->>PG: 21. Sweeps net funds to PayFac Nodal Account
```

---

## 4. Flow 2: POS Terminal Flow via CyberSource (Card-Present)

In a Card-Present POS terminal flow, **3DS (`AReq`) is not used**. Authentication occurs locally between the physical EMV chip/PIN pad and the card (`ARQC` cryptogram generation). The terminal switch calls CyberSource's Card-Present API, and CyberSource embeds the EMV chip TLV tags into the `TC33.A` file so Edit Package can generate `TC05 TCR 7`.

```mermaid
sequenceDiagram
    autonumber
    actor Cardholder as Cardholder Tap or Dip
    participant POS as POS Terminal EMV Kernel
    participant Switch as PayFac Terminal Switch
    participant CS as CyberSource Card-Present API
    participant VisaNet as VisaNet BASE I and II
    participant EP as PayFac Edit Package
    participant Bank as Sponsor Bank Nodal

    Note over Cardholder, POS: Phase 1 - Card-Present EMV Chip and PIN Auth
    Cardholder->>POS: 1. Taps or Dips EMV Card and enters PIN
    POS->>POS: 2. Performs Offline Data Auth and PIN check
    POS->>POS: 3. Chip generates ARQC cryptogram and TLV tags

    Note over POS, VisaNet: Phase 2 - Real-Time Authorization and ARPC Validation
    POS->>Switch: 4. Sends encrypted EMV TLV tags and PIN block
    Switch->>CS: 5. POST payments Card-Present Auth and Capture
    CS->>VisaNet: 6. Routes BASE I ISO 8583 Field 55 EMV and Field 52 PIN
    VisaNet-->>CS: 7. Issuer validates ARQC and returns Auth Code plus ARPC
    CS-->>Switch: 8. Returns Approval, ARPC, and Request ID
    Switch-->>POS: 9. Sends Approval and ARPC to Terminal
    POS->>Cardholder: 10. Card validates ARPC, generates TC, prints receipt

    Note over CS, Bank: Phase 3 - Clearing TC33.A to TC05 TCR 7 and Settlement
    CS->>EP: 11. Delivers daily TC33.A Capture File with EMV tags
    EP->>EP: 12. Maps TC33.A to TC05 TCR 0, 1, 5, 7 and runs EPOUT
    EP->>VisaNet: 13. Transmits CTF TC90 TC91 TC05 TC92
    VisaNet-->>EP: 14. Returns TC33 Advices, TC01 Rejects, and EP747
    VisaNet->>Bank: 15. Wires Net Settlement Funds to Sponsor Bank
    Bank->>Switch: 16. Sweeps funds to PayFac Nodal Account
```

---

## 5. Channel Comparison Matrix: Online PG vs. POS Terminal

| Dimension | Online Payment Gateway (PG) Flow | POS Terminal Flow |
| :--- | :--- | :--- |
| **Authentication Protocol** | **EMV 3DS 2.x** (`Setup` -> `Authentications` -> `Bundled Payment`) via CyberSource Payer Auth API. | **EMV Chip (`ARQC` / `ARPC`) + PIN** executed on physical POS terminal hardware. |
| **Who builds `AReq`?** | **CyberSource's 3DS Server** constructs `AReq` behind the scenes from your REST API call. | **Not applicable** (3DS applies strictly to Card-Not-Present transactions). |
| **Cryptographic Proof in `BASE I`** | **`CAVV` / `AAV`** and **`ECI`** injected by CyberSource into ISO 8583 Field 48/126. | **EMV TLV Tags** (`9F26` ARQC, `95` TVR, `9F36` ATC) & **PIN Block** sent in Field 55/52. |
| **Resulting `TC05` Clearing Lines** | `TCR 0` + `TCR 1` + **`TCR 5`** (carries 3DS `Tran ID`, `CAVV`, and `ECI`). | `TCR 0` + `TCR 1` + `TCR 5` + **`TCR 7`** (carries full EMV Chip Cryptogram & TVR). |
| **Reconciliation Chain** | CyberSource Capture Report -> `TC33.A` -> `TC05` -> `TC33` Advice -> `VSS-110` Bank Wire. | Terminal Batch -> CyberSource Report -> `TC33.A` -> `TC05` -> `TC33` Advice -> `VSS-110` Wire. |
