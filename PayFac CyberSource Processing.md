# PayFac Clearing, Settlement & Processing Architecture with CyberSource

## 1. Architectural Overview: How CyberSource Changes the PayFac Stack

When a Payment Facilitator (PayFac) integrates with **CyberSource (Visa Acceptance Solutions)**, CyberSource acts as the **front-end acceptance, authentication, and capture orchestrator**, while the PayFac (and its Sponsor Acquiring Bank) retains the **back-end `BASE II` clearing and settlement engine**.

* **Real-Time Orchestration (`BASE I` & EMV 3DS 2.x):** Instead of building raw ISO 8583 authorization sockets and maintaining a 3-D Secure Server (3DSS), the PayFac calls CyberSource's modern REST APIs. CyberSource translates requests into VisaNet `BASE I` messages and EMV 3DS `AReq`/`RReq` exchanges, tagging transactions with the PayFac's **Payment Facilitator ID (`PFID`)** and **Sub-Merchant ID (`Sub-MID`)**.
* **Automated Clearing Handover (`TC33.A`):** At the daily settlement cut-off, CyberSource aggregates all captured transactions into a pre-formatted **Visa Capture File (`TC33.A` / `TC33-CAP`)**. This file already contains the `BASE I` authorization linkage (`Visa Tran ID`, `Auth Code`, `CAVV/ECI`, and EMV TLV chip tags), allowing the PayFac's Edit Package preprocessor to convert `TC33.A` directly into `TC05` (Sales) and `TC06` (Refunds) without data mismatches.
* **Settlement Continuity:** CyberSource does not hold or settle funds. Once the PayFac transmits the converted `TC05`/`TC06` Center Transaction File (CTF) via its Extended Access Server (EAS), VisaNet settles net funds directly to the **Sponsor Bank's settlement account**, which then sweeps funds into the PayFac's nodal/escrow account for sub-merchant payouts.

---

## 2. Lifecycle Comparison: Direct Visa vs. CyberSource-Integrated PayFac

| Lifecycle Stage | Direct Visa Integration (No CyberSource) | CyberSource-Integrated PayFac |
| :--- | :--- | :--- |
| **Authentication** | PayFac integrates directly with a 3DS Server; manually maps `CAVV`/`ECI` into ISO 8583 & `TC05 TCR 5`. | CyberSource runs EMV 3DS 2.x natively (`AReq`/`RReq`) and auto-injects `CAVV`/`ECI` into Auth & `TC33.A`. |
| **Authorization** | PayFac maintains ISO 8583 `BASE I` switch & EA Server socket connections. | PayFac calls CyberSource REST APIs; CyberSource handles `BASE I` translation & `PFID`/`Sub-MID` tagging. |
| **Clearing Input** | PayFac builds raw 168-byte `TC05` (`TCR 0, 1, 5, 7`) records from internal DB logs. | CyberSource delivers pre-formatted **`TC33.A` (`TC33-CAP`)**; PayFac converts `TC33.A` → `TC05` for Edit Package `EPOUT`. |
| **Settlement** | Visa settles net funds via `VSS-110` to Sponsor Bank → PayFac Nodal Account. | **Unchanged.** Visa settles net funds to Sponsor Bank → PayFac Nodal Account. |

---

## 3. Flow 1: Online Payment Gateway (PG) Flow via CyberSource (Card-Not-Present)

In an e-commerce Payment Gateway flow, EMV 3DS 2.x uses a **dual-channel handshake** during a step-up challenge:
1. **Back-Channel (Server-to-Server):** The Issuer ACS sends the cryptographic `CAVV` and `ECI` directly to CyberSource's 3DS Server via Visa Directory Server (`RReq` / `RRes`) so sensitive cryptograms never pass through the customer's browser.
2. **Front-Channel (Browser Iframe Redirect):** The Issuer ACS posts a lightweight `CRes` notification to the PG's `notificationURL` (`returnUrl`) solely to close the bank's OTP iframe and wake up the checkout session.
3. **Bundled Validation & Authorization:** Rather than making a separate `Validate Authentication Results` API call, the PG passes the `authenticationTransactionId` directly inside `POST /pts/v2/payments` so CyberSource internally attaches the verified `CAVV`/`ECI` and immediately triggers `BASE I` authorization.

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Cardholder (Browser/App)
    participant PG as PayFac / PG Backend
    participant CS as CyberSource (3DS + Gateway)
    participant VisaDS as Visa Directory Server / Issuer ACS
    participant VisaNet as VisaNet (BASE I & BASE II)
    participant EP as PayFac Edit Package & EA Server
    participant Bank as Sponsor Bank (Nodal Account)

    %% --- PHASE 1: AUTHENTICATION (EMV 3DS 2.x) ---
    rect rgb(240, 248, 255)
        Note over Customer, VisaDS: Phase 1: Authentication (EMV 3DS 2.x Dual-Channel Handshake)
        Customer->>PG: 1. Enters card details at checkout
        PG->>CS: 2. POST /risk/v1/authentication-setups (Card PAN)
        CS-->>PG: 3. Returns JWT + DeviceDataCollectionUrl
        PG-->>Customer: 4. Loads hidden 10x10 iframe for Device Fingerprinting
        Customer->>CS: 5. Browser posts device telemetry to CyberSource
        PG->>CS: 6. POST /risk/v1/authentications (Check Enrollment)
        Note right of CS: CyberSource builds EMV 3DS AReq<br/>from REST payload
        CS->>VisaDS: 7. Sends AReq (Authentication Request)
        VisaDS-->>CS: 8. Returns ARes (Frictionless 'Y' OR Challenge 'C' + ACS URL)
        CS-->>PG: 9. Returns status + Step-Up JWT (if Challenge)
        
        alt Challenge Required (OTP / Biometric)
            PG-->>Customer: 10a. Renders Step-Up Challenge iframe (ACS URL)
            Customer->>VisaDS: 10b. Enters OTP / Biometric directly with Issuer ACS
            VisaDS-->>CS: 10c. Back-Channel RReq (Sends real CAVV + ECI server-to-server)
            CS-->>VisaDS: 10d. Returns RRes acknowledgment
            VisaDS-->>PG: 10e. Front-Channel CRes Form POST to PG returnUrl (closes iframe)
        end
    end

    %% --- PHASE 2: BUNDLED VALIDATE + AUTHORIZATION & CAPTURE ---
    rect rgb(245, 255, 245)
        Note over PG, VisaNet: Phase 2: Bundled Auth + Capture (BASE I)
        PG->>CS: 11. POST /pts/v2/payments (Auth + Capture, PFID, Sub-MID, authenticationTransactionId)
        Note right of CS: CyberSource fetches CAVV/ECI<br/>from internal 3DS RReq session
        CS->>VisaNet: 12. Routes BASE I ISO 8583 (0100/0200 w/ Field 48/126 CAVV & ECI)
        VisaNet-->>CS: 13. Returns Auth Code + Visa Tran ID (Approval)
        CS-->>PG: 14. Returns Approved + Request ID
        PG-->>Customer: 15. Displays Payment Success
    end

    %% --- PHASE 3: CLEARING & SETTLEMENT ---
    rect rgb(255, 250, 240)
        Note over CS, Bank: Phase 3: End-of-Day Clearing (TC33.A -> TC05) & Settlement
        CS->>EP: 16. Delivers daily TC33.A Capture File (CP01 records w/ Tran ID & CAVV)
        EP->>EP: 17. Converts TC33.A -> TC05 (TCR 0, 1, 5) + appends ARN; runs EPOUT
        EP->>VisaNet: 18. Transmits CTF (TC90/TC91/TC05/TC92) via EA Server
        VisaNet-->>EP: 19. Returns Incoming CTF (TC33 Advices / TC01 Rejects) + EP747 (VSS-110)
        VisaNet->>Bank: 20. Wires Net Settlement Funds (Gross - Interchange - Fees)
        Bank->>PG: 21. Sweeps net funds to PayFac Nodal Account for Sub-Merchant Payout
    end
```

---

## 4. Flow 2: POS Terminal Flow via CyberSource (Card-Present)

In a physical POS Terminal flow, **3-D Secure (`AReq`) is not used**. Instead, authentication occurs locally between the EMV chip card and the terminal kernel via **Offline Data Authentication (ODA)**, **PIN verification**, and **ARQC (Authorization Request Cryptogram)** generation.

```mermaid
sequenceDiagram
    autonumber
    actor Cardholder as Cardholder (Tap / Dip)
    participant POS as POS Terminal (EMV L2 Kernel)
    participant Switch as PayFac Terminal Switch / Cloud
    participant CS as CyberSource (Card-Present API)
    participant VisaNet as VisaNet (BASE I & BASE II)
    participant EP as PayFac Edit Package & EA Server
    participant Bank as Sponsor Bank (Nodal Account)

    %% --- PHASE 1: LOCAL EMV AUTHENTICATION ---
    rect rgb(240, 248, 255)
        Note over Cardholder, POS: Phase 1: Card-Present Authentication (EMV Chip & PIN)
        Cardholder->>POS: 1. Taps or Dips EMV Card & Enters PIN
        POS->>POS: 2. Card & Terminal perform Offline Data Auth (ODA) & PIN verification
        POS->>POS: 3. EMV Chip generates ARQC (Authorization Request Cryptogram) + TLV Tags
    end

    %% --- PHASE 2: AUTHORIZATION & TERMINAL CAPTURE ---
    rect rgb(245, 255, 245)
        Note over POS, VisaNet: Phase 2: Real-Time Authorization (BASE I) & ARPC Validation
        POS->>Switch: 4. Sends encrypted ISO/JSON payload (EMV TLV Tags, Encrypted PIN Block)
        Switch->>CS: 5. POST /pts/v2/payments (Card-Present Auth + Capture, PFID, Sub-MID, EMV Tags)
        CS->>VisaNet: 6. Routes BASE I ISO 8583 (Field 55 EMV Data + Field 52 PIN)
        VisaNet-->>CS: 7. Issuer validates ARQC/PIN; returns Auth Code + ARPC (Issuer Script)
        CS-->>Switch: 8. Returns Approval + ARPC + Request ID
        Switch-->>POS: 9. Sends Approval + ARPC to Terminal
        POS->>Cardholder: 10. Card validates ARPC, generates TC (Transaction Certificate) & prints receipt
    end

    %% --- PHASE 3: CLEARING & SETTLEMENT ---
    rect rgb(255, 250, 240)
        Note over CS, Bank: Phase 3: End-of-Day Clearing (TC33.A -> TC05 w/ TCR 7) & Settlement
        CS->>EP: 11. Delivers daily TC33.A Capture File (CP01 w/ EMV Chip Tags & POS Entry Mode)
        EP->>EP: 12. Converts TC33.A -> TC05 (TCR 0, 1, 5, and TCR 7 EMV data); runs EPOUT
        EP->>VisaNet: 13. Transmits CTF (TC90/TC91/TC05/TC92) via EA Server
        VisaNet-->>EP: 14. Returns Incoming CTF (TC33 Advices / TC01 Rejects) + EP747 (VSS-110)
        VisaNet->>Bank: 15. Wires Net Settlement Funds to Sponsor Bank
        Bank->>Switch: 16. Sweeps funds to PayFac Nodal Account for Merchant Payout
    end
```

---

## 5. Key Differences Between PG & Terminal Clearing Records

| Dimension | Payment Gateway (PG) Flow | POS Terminal Flow |
| :--- | :--- | :--- |
| **Authentication Mechanism** | **EMV 3DS 2.x** (`Setup` → `Check Enrollment` → `Bundled Validate & Auth`) via CyberSource Payer Auth API. | **EMV Chip (`ARQC` / `ARPC`) + PIN** executed on the physical POS terminal hardware. |
| **Cryptographic Proof in `BASE I`** | **CAVV / AAV** & **ECI** injected by CyberSource into ISO 8583 Field 48/126. | **EMV TLV Tags** (`9F26` ARQC, `95` TVR, `9F36` ATC) & **PIN Block** sent in Field 55/52. |
| **Resulting `TC05` Clearing Lines** | `TCR 0` + `TCR 1` + **`TCR 5`** (carries 3DS `Tran ID`, `CAVV`, and `ECI`). | `TCR 0` + `TCR 1` + `TCR 5` + **`TCR 7`** (carries full EMV Chip Cryptogram & TVR). |
| **Reconciliation Chain** | CyberSource Batch Report → `TC33.A` → `TC05` → Visa `TC33` Advice → `VSS-110` Bank Wire. | POS Batch Total → CyberSource Report → `TC33.A` → `TC05` → Visa `TC33` Advice → `VSS-110` Bank Wire. |
