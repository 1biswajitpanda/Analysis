# UPI Acquiring Transaction Flows – Sequence Diagrams

This document contains Mermaid sequence diagrams covering the core UPI Dynamic QR acquiring flow along with four specialized UPI acquiring capabilities: Credit Line / RuPay Credit Card on UPI, UPI AutoPay (e-Mandates), Multi-Bank PSP Smart Routing, and Merchant Onboarding & Lifecycle Management.

---

## 1. Core UPI Dynamic QR Acquiring Flow (POS + Soundbox)
*Shows real-time push authorization (`ReqPay`), webhook confirmation (`RespPay`), and T+1 settlement via NPCI NTS/RD files.*

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant TPAP as Payer App (GPay/PhonePe)
    participant PayerPSP as Payer PSP Bank
    participant NPCI as NPCI UPI Switch
    participant Remitter as Remitter Bank (Customer)
    participant AcqBank as Payee PSP / Acquirer Bank
    participant PineLabs as Pine Labs Switch & POS

    PineLabs->>PineLabs: Generate Signed Dynamic QR (VPA, Amt, TxnID)
    Customer->>TPAP: Scan Dynamic QR & Enter UPI PIN
    TPAP->>PayerPSP: Initiate Payment (Encrypted PIN + Device Token)
    PayerPSP->>NPCI: ReqPay (Debit + Credit Request)
    NPCI->>Remitter: ReqPay (Debit Leg)
    Remitter->>Remitter: Validate HSM PIN & Debit Account
    Remitter-->>NPCI: RespPay (Debit Success)
    NPCI->>AcqBank: ReqPay (Credit Leg)
    AcqBank->>AcqBank: Credit Merchant Nodal/Pool Account
    AcqBank-->>NPCI: RespPay (Credit Success)
    NPCI-->>PayerPSP: RespPay (Overall Success)
    PayerPSP-->>TPAP: Show Green Checkmark to Customer
    AcqBank->>PineLabs: Real-time Webhook Callback (RRN, Status=SUCCESS)
    PineLabs->>PineLabs: Print POS Charge Slip & Trigger Soundbox Alert
    Note over NPCI,PineLabs: End of Cycle: NPCI sends NTS & Raw Data (RD) files for T+1 Merchant Payout
```

---

## 2. Credit Line / RuPay Credit Card on UPI
*Highlights Merchant Category Code (MCC) gating (blocking restricted categories like P2PM 7407) and routing to the Credit Card/Line Issuer Host instead of Savings CBS.*

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant TPAP as Payer App (TPAP)
    participant NPCI as NPCI UPI Switch
    participant CCIssuer as Credit Card / Line Issuer Host
    participant AcqBank as Payee PSP / Acquirer Bank
    participant PineLabs as Pine Labs Switch (MCC & MDR Engine)

    Customer->>TPAP: Scan Merchant QR & Select Linked RuPay CC / Credit Line
    TPAP->>NPCI: ReqPay (AccountType = CREDIT / CREDIT_LINE)
    NPCI->>NPCI: Validate Merchant Category Code (MCC) Eligibility
    alt Restricted MCC (e.g., P2PM 7407 / Fuel / Peer Transfer)
        NPCI-->>TPAP: Reject Transaction (MCC Not Permitted for Credit)
    else Eligible Commercial MCC
        NPCI->>CCIssuer: ReqPay (Authorize against Credit Limit)
        CCIssuer->>CCIssuer: Verify PIN, Credit Limit & Block Funds
        CCIssuer-->>NPCI: RespPay (Approved)
        NPCI->>AcqBank: ReqPay (Credit Merchant Pool)
        AcqBank-->>NPCI: RespPay (Credit Success)
        NPCI-->>TPAP: Transaction Approved
        AcqBank->>PineLabs: Webhook Callback (PaymentMode = CREDIT)
        PineLabs->>PineLabs: Apply Applicable MDR (e.g., ~2% for >₹2,000) & Notify POS
    end
```

---

## 3. UPI AutoPay (e-Mandate Creation & Recurring Execution)
*Covers one-time PIN registration (`ReqMandate`), mandatory 24-hour Pre-Debit Notification (PDN), and PIN-less recurring execution.*

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Merchant as Merchant App / Pine Labs Checkout
    participant AcqBank as Payee PSP / Acquirer Bank
    participant NPCI as NPCI UPI Switch
    participant Remitter as Remitter Bank

    rect rgb(240, 248, 255)
        Note over Customer,Remitter: Phase 1: One-Time Mandate Registration
        Merchant->>AcqBank: Initiate Mandate (Max Amt, Frequency, End Date)
        AcqBank->>NPCI: ReqMandate (CREATE)
        NPCI->>Customer: Push Approval Notification to UPI App
        Customer->>NPCI: Approve & Enter UPI PIN
        NPCI->>Remitter: Register Mandate & Lien/Limit Rules
        Remitter-->>NPCI: RespMandate (UMN - Unique Mandate Number Generated)
        NPCI-->>Merchant: Mandate Active (UMN Shared)
    end

    rect rgb(245, 255, 245)
        Note over Customer,Remitter: Phase 2: Recurring Execution (Every Billing Cycle)
        Merchant->>AcqBank: Trigger Pre-Debit Notification (≥ 24 hrs before due date)
        AcqBank->>NPCI: ReqMandateNotification (PDN)
        NPCI->>Customer: Alert Customer ("₹X will be debited in 24 hrs")
        Note over Merchant,Remitter: 24 Hours Later (Due Date)
        Merchant->>AcqBank: Execute Recurring Debit (using UMN, No PIN)
        AcqBank->>NPCI: ReqPay (Mandate Execution)
        NPCI->>Remitter: Debit Customer Account (Within ₹15k / ₹1L AutoPay Limit)
        Remitter-->>NPCI: RespPay (Success)
        NPCI-->>Merchant: Settlement Confirmation & Webhook
    end
```

---

## 4. Multi-Bank PSP Smart Routing (Failover & SR Optimization)
*Demonstrates how an acquiring switch dynamically selects the healthiest sponsor bank to protect Transaction Success Rates (SR).*

```mermaid
sequenceDiagram
    autonumber
    participant POS as Pine Labs POS / Checkout
    participant Router as Smart Acquiring Switch (Routing Engine)
    participant BankA as Sponsor Bank A (@okaxis)
    participant BankB as Sponsor Bank B (@icici)
    participant NPCI as NPCI UPI Switch

    POS->>Router: Request Dynamic QR / UPI Intent (₹1,500)
    Router->>Router: Check Real-Time Bank Health, Latency & SR Metrics
    alt Bank A Healthy (SR > 98%, Low Latency)
        Router->>BankA: Generate QR / Intent under Bank A VPA
        BankA->>NPCI: Process Transaction via Bank A PSP
        NPCI-->>POS: Success Confirmation
    else Bank A Degraded / High Timeout Rate
        Router->>Router: Auto-Failover Rule Triggered
        Router->>BankB: Route Request to Bank B VPA Handle
        BankB->>NPCI: Process Transaction via Bank B PSP
        NPCI-->>POS: Success Confirmation (Zero Merchant Drop)
    end
```

---

## 5. Merchant Onboarding & Lifecycle Management (P2M vs. P2PM)
*Shows digital KYC, ₹1 penny-drop bank verification, MCC classification, and instant POS/Soundbox hardware mapping.*

```mermaid
sequenceDiagram
    autonumber
    actor Merchant
    participant Onboarding as Pine Labs Onboarding Engine
    participant KYCApi as Bureau / GST / Bank Penny-Drop API
    participant AcqBank as Sponsor Payee PSP Bank
    participant NPCI as NPCI UPI Mapper
    participant Hardware as POS Terminal & Soundbox

    Merchant->>Onboarding: Submit PAN, Business Docs, Bank A/C & Store Category
    Onboarding->>KYCApi: Verify PAN/GST & Execute ₹1 Penny-Drop
    KYCApi-->>Onboarding: Verified Legal Name & Active Bank Account
    Onboarding->>Onboarding: Assign MCC & Tier (P2PM MCC 7407 vs Full KYC P2M)
    Onboarding->>AcqBank: Request VPA Creation (merchant@sponsorbank)
    AcqBank->>NPCI: Register Merchant VPA & MCC in NPCI Central Mapper
    NPCI-->>AcqBank: VPA Active
    AcqBank-->>Onboarding: Confirm VPA & Settlement Rules
    Onboarding->>Hardware: Bind VPA to POS Terminal ID (TID) & Soundbox Serial
    Hardware-->>Merchant: Ready to Accept QR & Soundbox Payments
```
