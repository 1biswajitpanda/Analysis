# Omnichannel Payment Gateway & Switch: Product Architecture & System Design Guide
**Target Context:** Product Lead Interview Preparation (Omnichannel Payments – Online PG + Offline POS Switch, e.g., Pine Labs Plural + Plutus Switch)  
**Jurisdiction & Regulatory Context:** India (RBI Master Directions on Payment Aggregators & Payment Gateways, Card-on-File Tokenisation, Additional Factor of Authentication / 3DS2)

---

## 1. Executive Summary & Architectural Vision
To build an omnichannel payment platform like Pine Labs, you must separate the architecture into two distinct, loosely coupled planes:
1. **The Merchant & Consumer Experience Layer (Payment Gateway / Checkout Layer):** Speaks modern web/mobile protocols (`HTTPS`, `JSON`, `REST`, `Webhooks`). Handles merchant onboarding, checkout UI, 3DS2 authentication orchestration, tokenization, offer/EMI discovery, and order state management.
2. **The Core Routing & Bank Connectivity Layer (Omnichannel Payment Switch):** Speaks banking & network protocols (`ISO 8583` over `TCP/IP`, `TLS`, `ISO 20022` for UPI/NEFT, proprietary bank XML/REST APIs). Ingests traffic from **both** the online PG and physical POS terminals, applies smart dynamic routing, translates message dialects, manages HSM cryptography, and drives clearing/reconciliation.

```
[Online Web/App Checkout] ──(HTTPS / JSON)──► ┌──────────────────────────────────────┐
                                              │       PAYMENT GATEWAY (PG LAYER)       │
                                              │ • Merchant APIs, Webhooks, Order State │
                                              │ • 3DS2 Orchestrator (AReq / Iframe)    │
                                              │ • Token Vault (CoFT) & Offer Engine    │
                                              └──────────────────┬─────────────────────┘
                                                                 │ (Internal gRPC / Kafka)
                                                                 ▼
[Physical POS Terminals] ───(ISO 8583/TLS)──► ┌──────────────────────────────────────┐
                                              │      OMNICHANNEL PAYMENT SWITCH        │
                                              │ • Smart BIN / SR / EMI Routing Engine  │
                                              │ • ISO 8583 Translator & Bank Adapters  │
                                              │ • HSM Manager (PIN / P2PE / Keys)      │
                                              │ • Clearing, Batch & Escrow Ledger      │
                                              └───────┬────────────┬────────────┬──────┘
                                                      │            │            │
                                                      ▼            ▼            ▼
                                                  [HDFC Acq]   [ICICI Acq]  [Axis Acq]
                                                      │            │            │
                                                      └────────────┼────────────┘
                                                                   ▼
                                                      [Visa / Mastercard / NPCI]
```

---

## 2. Step-by-Step Product Design Sequence

When answering a system/product design prompt in an interview, walk through these **7 sequential building blocks** from onboarding to settlement:

### Step 1: Merchant Onboarding, KYC & MID/TID Provisioning
* **Business Requirement:** Support both **Payment Aggregator (PA / PA-P)** merchants (using Pine Labs' Master MID + Escrow settlement) and **Enterprise Pure-PG / MSP** merchants (bringing their own Bank MIDs).
* **Key Entities:**
  * **Merchant ID (MID):** Unique identifier assigned by an Acquiring Bank to a merchant (or Master MID to the PA).
  * **Terminal ID (TID):** Unique identifier mapped to a specific physical POS device or virtual online checkout lane under a MID.
  * **Sub-Merchant ID:** Virtual identifier created inside the PA's ledger to track split payouts under a Master MID.
* **Product Capability:** Automated KYC/KYB engine (PAN, GST, Bank Account Penny-Drop verification) + **Dynamic MID/TID Mapping Table** so one POS machine or checkout page can hold multiple bank MIDs (e.g., HDFC for regular cards, ICICI for EMI, Axis for Brand Cashback).

### Step 2: Checkout / Terminal Initiation & Value-Added Discovery (EMI & Offers)
* **Business Requirement:** Before money moves, maximize conversion and ticket size via Brand EMI, Bank No-Cost EMI, and Instant Discounts.
* **Design Flow:**
  1. Customer enters first 6–8 digits of card (Online) or taps/inserts card (POS).
  2. **BIN Lookup Service** identifies Card Network (Visa/MC/RuPay/Amex), Issuer Bank (e.g., HDFC), Card Type (Credit/Debit), and Category (Corporate/Consumer).
  3. **Offer & EMI Engine** queries eligibility rules based on `BIN + SKU/Cart Category + Merchant ID` and displays eligible tenure options (3/6/9/12 months) and subvention discounts *before* triggering authentication.

### Step 3: Security, Tokenisation & Authentication Layer
* **Online Channel (3DS 2.x + RBI Tokenisation):**
  * **Card-on-File Tokenisation (CoFT):** PG never stores raw PANs. Calls Card Network / Issuer Token Requestor (`TRID`) to swap raw 16-digit PAN for a network token + dynamic **Cryptogram** for repeat checkouts.
  * **3DS2 Authentication Flow:**
    1. PG's **3DS Server (3DSS)** collects device fingerprint and sends **`AReq` (Authentication Request)** via mTLS JSON to the Card Network's **Directory Server (DS)**.
    2. DS routes to Issuing Bank's **ACS (Access Control Server)**.
    3. For Indian domestic cards (RBI AFA mandate), ACS returns **`ARes`** with `transStatus = C` (Challenge) and an `acsURL`.
    4. PG opens a cross-origin **Issuer-owned `<iframe>`**; user enters OTP/biometric directly to ACS.
    5. ACS validates OTP, signs transaction via its HSM, and sends **`RReq` (Results Request)** back through DS to PG containing **`CAVV`** (Cardholder Authentication Verification Value) and **`ECI`** (Electronic Commerce Indicator).
* **Offline POS Channel (EMV Chip + P2PE + Online PIN):**
  * No 3DS needed. POS terminal reads EMV chip, generates an **ARQC** (Authorization Request Cryptogram), encrypts the PIN block using **DUKPT** (Derived Unique Key Per Transaction) keys injected in the terminal's secure element, and transmits via Point-to-Point Encryption (**P2PE**).

### Step 4: Smart Payment Switch & Dynamic Routing
* **Business Requirement:** Maximize Authorization Success Rates (SR), minimize MDR cost, and honor bank-specific EMI/offer routing.
* **Routing Hierarchy (Rule Engine):**
  1. **Commercial / Offer Lock:** If transaction uses "ICICI No-Cost EMI," force-route to ICICI Acquiring Switch.
  2. **Health & Latency Check:** Monitor real-time bank switch heartbeats (`0800` Network Management echo messages). Auto-trip circuit breakers if an acquirer's timeout rate exceeds threshold (e.g., >3% over 2 minutes).
  3. **Success Rate (SR) & Cost Optimization:** Route remaining traffic to the Acquirer with the highest historical SR for that specific `Issuer BIN + Card Network + Ticket Size` bucket (e.g., routing HDFC cards to HDFC Acquirer for "On-Us" speed and lower MDR).
* **Protocol Translation & HSM Operations:**
  * Converts internal canonical JSON model into the target Acquirer's specific **ISO 8583 dialect** (1987 or 1993 version).
  * Calls internal **HSM (Hardware Security Module)** to translate PIN blocks from Terminal Zone Key to Bank Acquirer Zone Key (`ZPK`).

### Step 5: Real-Time Authorization Flow (ISO 8583)
* **Message Types:**
  * **`0100` (Authorization Request):** Used for Delayed Capture (e.g., Hotels, E-commerce shipping later) or Standard POS Auth before batch close.
  * **`0200` (Financial Sale Request):** Used for Online Auto-Capture (single-step auth + capture).
* **Critical Payload Fields Sent to Acquiring Bank:**
  * **DE 2:** Primary Account Number (PAN) or Network Token
  * **DE 3:** Processing Code (Purchase, Refund, Void, EMI Sale)
  * **DE 4:** Transaction Amount (in minor units / paise)
  * **DE 11:** STAN (Systems Trace Audit Number – unique per terminal/switch trace)
  * **DE 14:** Expiration Date (`YYMM`)
  * **DE 22:** POS Entry Mode (Chip, Contactless NFC, E-Commerce Credential-on-File)
  * **DE 35:** Track 2 Data (for POS swipe/dip)
  * **DE 37:** RRN (Retrieval Reference Number – 12-char universal reconciliation key across POS, Switch, Acquirer, and Issuer)
  * **DE 41 / DE 42:** Terminal ID (`TID`) and Merchant ID (`MID`)
  * **DE 48 / DE 126:** Additional Private Data carrying **3DS2 `CAVV` and `ECI`** (for online) or **EMI Tenure & Interest Subvention tags**
  * **DE 52:** Encrypted PIN Block (for POS Chip+PIN)
  * **DE 55:** EMV Chip TLV Tags (`ARQC`, TVR, ATC, Unpredictable Number – for POS)
* **Response (`0110` / `0210`):**
  * **DE 38:** Authorization Identification Response (6-digit Auth Code)
  * **DE 39:** Response Code (`00` = Approved, `51` = Insufficient Funds, `05` = Do Not Honor, `91` = Issuer Timeout)
  * **DE 55:** Issuer Authentication Data + **`ARPC`** (Authorization Response Cryptogram written back to physical EMV chip).

### Step 6: Clearing, Capture & Batch Close Interfaces
* **Triggering Finality (Presentment):**
  * **Online Auto-Capture:** If sent as `0200`, Acquirer marks it `Captured` immediately upon `0210` approval. If sent as `0100`, PG sends **`0220` (Completion Advice)** or an end-of-day **Capture File** once order ships.
  * **Physical POS Batch Close:** At end-of-day (manual or auto-settle), POS terminal sends **`0500` (Reconciliation / Batch Close Request)** with total count and debit/credit volume. If totals mismatch, switch triggers **`0320` (Batch Upload)** to sync individual receipts.
* **Standard Clearing Files Exchanged (Acquirer ↔ Card Network ↔ Issuer):**
  * **Visa:** **EPIN / TC05** (Base II Clearing File)
  * **Mastercard:** **IPM** (Integrated Product Message clearing file)
  * **RuPay (NPCI):** **RGCS** (RuPay Global Clearing & Settlement file)
  * *(Note: PG/Switch never sends files directly to Card Networks; the Acquiring Bank generates these files from captured/batched switch transactions and submits them before daily network cutoff windows).*

### Step 7: Reconciliation, Escrow Ledger & Merchant Payouts (T+1)
* **Three-Way Reconciliation Engine:** Matches internal Switch logs (`RRN` + `STAN` + `Auth Code`) against:
  1. **Acquirer MIS / MPR (Merchant Payment Report):** Daily settlement file pushed via SFTP by each Acquiring Bank confirming net funds credited to the PA's Nodal/Escrow account (or Merchant's account).
  2. **Bank Escrow Statement (MT940 / CAMT.053):** Actual cash movement into the RBI-regulated Escrow Account.
* **Split Settlement & Payout Execution:**
  * Deducts Merchant Discount Rate (`MDR = Interchange + Network Scheme Fee + Acquirer/PA Margin`) + GST.
  * Triggers payouts via **NEFT / RTGS / IMPS / UPI** APIs or **H2H (Host-to-Host) Pain.001** payment files to the merchant's bank account on `T+1`.
  * Publishes **Settlement Webhook** and downloadable **MPR / UTR Report** on the Merchant Dashboard.

---

## 3. Master Interface & File Exchange Matrix

| Interface Pair | Protocol / Transport | Standard Message / File Format | Purpose & Key Identifiers |
| :--- | :--- | :--- | :--- |
| **Merchant ↔ PG** | HTTPS / REST (JSON) + Webhooks | `Create Order`, `Capture`, `Refund`, `Payment Webhook` | Order lifecycle management (`order_id`, `payment_id`, `status`) |
| **POS Terminal ↔ Switch** | TCP/IP over TLS 1.2+ | **ISO 8583** (`0200`, `0400` Reversal, `0500` Batch) | Real-time card present auth, PIN block, EMV `DE 55`, batch settlement |
| **PG (3DSS) ↔ Network DS** | HTTPS / mTLS (JSON) | **EMV 3DS 2.2/2.3** (`AReq`/`ARes`, `RReq`/`RRes`) | Cardholder authentication, ACS iframe URL, `CAVV` & `ECI` delivery |
| **Switch ↔ Acquiring Bank** | Dedicated Leased Line / VPN (TCP/IP) | **ISO 8583** (`0100`, `0200`, `0220`, `0420`, `0800`) | Real-time authorization, reversals, heartbeats (`STAN`, `RRN`, `MID`, `TID`) |
| **Acquirer ↔ Card Network** | Secure Network File Transfer (Connect:Direct) | **Visa EPIN (TC05)** / **Mastercard IPM** / **RuPay RGCS** | Daily clearing presentment, interchange calculation, chargeback lifecycles |
| **Acquirer ↔ PA / Switch** | SFTP (Encrypted PGP) | **MPR (Merchant Payment Report)** / **Daily MIS CSV/XML** | Transaction-level settlement confirmation, MDR deductions, `UTR` mapping |
| **PA Escrow ↔ Sponsor Bank** | SFTP / H2H API | **ISO 20022 (`pain.001`)** & **`MT940` / `camt.053`** | Bulk merchant payout disbursement & automated bank statement reconciliation |

---

## 4. Essential Payments Vocabulary for Product Lead Interviews

### Core Architecture & Entities
* **MID (Merchant ID) & TID (Terminal ID):** Bank-assigned identifiers tracking *who* is getting paid (`MID`) and *which device/lane* originated the transaction (`TID`).
* **On-Us vs. Off-Us Transaction:**
  * **On-Us:** Issuing Bank and Acquiring Bank are the same (e.g., HDFC card swiped on an HDFC MID). Faster, higher success rate, lower interchange.
  * **Off-Us:** Issuing Bank and Acquiring Bank differ (e.g., SBI card on an Axis MID). Must traverse the Card Network (Visa/MC/RuPay).
* **PA (Payment Aggregator) vs. PA-P (Physical PA) vs. TSP (Tech Service Provider):** Under RBI rules, PAs hold funds in an Escrow account and settle to merchants; TSPs/Pure PGs only provide the software pipe without touching money.
* **Escrow Account (RBI Mandated):** Ring-fenced bank account held by a Payment Aggregator where customer funds sit before `T+1` payout; strictly protected from PA operational creditors.

### Protocols, Cryptography & Security
* **ISO 8583:** The universal binary/bitmap messaging standard used by POS terminals, payment switches, banks, and card networks for real-time card financial transactions.
* **STAN vs. RRN:**
  * **STAN (Systems Trace Audit Number – DE 11):** 6-digit trace ID generated by the terminal/switch for a single leg/attempt.
  * **RRN (Retrieval Reference Number – DE 37):** 12-digit end-to-end reference ID (often embedding Julian date + hour + STAN) used across the entire lifecycle for reconciliation and disputes.
* **HSM (Hardware Security Module):** Tamper-resistant physical cryptographic appliance that stores master keys, translates PIN blocks, and generates/verifies `CAVV` and `ARQC` cryptograms.
* **P2PE (Point-to-Point Encryption) & DUKPT:** Encrypts card data inside the POS hardware at the exact moment of tap/swipe so intermediate networks cannot read PANs; `DUKPT` ensures every single swipe uses a unique derived encryption key.
* **PCI-DSS & PCI-3DS:** Mandatory global security compliance standards for storing/processing cardholder data and running 3DS servers.
* **CoFT (Card-on-File Tokenisation):** RBI mandate replacing raw 16-digit card numbers stored by merchants/PGs with network-issued surrogate tokens.

### 3DS2 & EMV Cryptograms
* **AReq / ARes / CReq / RReq:** The four core JSON messages of 3DS2 (`Authentication Request/Response`, `Challenge Request` in browser iframe, `Results Request` server-to-server).
* **CAVV (Cardholder Authentication Verification Value) / AAV:** Cryptographic proof generated by the Issuer's ACS proving the user passed 3DS authentication; shifts fraud liability from merchant to issuer.
* **ECI (Electronic Commerce Indicator):** 2-digit code (`05` for Visa/RuPay, `02` for MC) sent in authorization indicating full 3DS authentication succeeded.
* **EMV ARQC & ARPC:** `ARQC` is the dynamic cryptogram generated by a physical card's EMV chip during a dip/tap to prove the card isn't cloned; `ARPC` is the issuer's cryptographic response approving the chip.

### Clearing, Settlement & Operations
* **Auth vs. Capture:** `Auth` (`0100`) places a temporary hold on funds; `Capture` (`0200`/`0220`) confirms order fulfillment so the transaction enters clearing.
* **Reversal (`0400`/`0420`) vs. Void vs. Refund:**
  * **Reversal:** Automated technical message sent within seconds when a timeout or network drop occurs so the customer isn't double-charged.
  * **Void:** Merchant cancels an authorized transaction *before* end-of-day batch close/capture (releases hold immediately).
  * **Refund:** Merchant returns money *after* settlement/clearing has already occurred (creates a new credit clearing entry).
* **MDR (Merchant Discount Rate):** Total fee charged to the merchant (e.g., 1.8%), split into **Interchange** (paid to Issuing Bank), **Scheme Fee** (paid to Card Network), and **Acquirer/PA Margin**.
* **Chargeback & Representment:** A dispute raised by the cardholder with their Issuing Bank (`Reason Code`); the merchant/PA submits proof of delivery/3DS `CAVV` (`Representment`) to contest it.
* **UTR (Unique Transaction Reference):** Bank clearing reference number generated during NEFT/RTGS payout to prove money reached the merchant's bank account.

---

## 5. High-Impact Product Lead Interview Tips (Pine Labs Context)
1. **Always Frame Around Reliability & Success Rate (SR):** At Pine Labs' scale, a **0.5% improvement in Authorization SR** translates to hundreds of crores in GMV. Highlight **Smart Dynamic Routing**, **Auto-Reversals on Timeout**, and **Fallback Routing** (e.g., if Acquirer A fails with `91` Issuer/Switch Timeout, seamlessly retry on Acquirer B within milliseconds).
2. **Highlight Omnichannel Convergence:** Emphasize how a single **Canonical Transaction Model** in the Switch allows a customer to buy online via Plural PG and return/exchange in-store at a Pine Labs POS terminal using the exact same `RRN` / Token reference.
3. **Emphasize Affordability & Brand Ecosystems:** Pine Labs' competitive moat isn't just moving money—it's **Brand EMI, Bank Instant Discounts, and Loyalty Burn** executed inline during the `0200` authorization flow without breaking standard ISO 8583 rails.
