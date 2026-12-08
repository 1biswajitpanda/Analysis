# Dynamic Currency Conversion (DCC): Technical Architecture & Implementation Guide

This document outlines the technical architecture, message flows, ISO 8583 specifications, BIN/FX data pipelines, and clearing reconciliation mechanics for implementing **Dynamic Currency Conversion (DCC)** across a **Payment Aggregator (PA) / Payment Gateway (PG)** ecosystem (such as Pine Labs).

---

## 1. Core Architectural Principles

1. **Pre-Authorization Quote Lookup:** DCC eligibility and FX rate calculation occur *before* the ISO 8583 `0100` Authorization Request is sent, keeping latency low and avoiding unnecessary network round-trips.
2. **Treasury-Driven Pricing vs. Network Benchmarks:**
   * **Offered FX Rate:** Sourced from an Acquiring Bank's FX Treasury desk or a specialized DCC liquidity partner (e.g., Bloomberg/Refinitiv feeds), refreshed intraday with an embedded markup (typically 3%–5%).
   * **Benchmark Base Rate:** Sourced daily from card networks (Visa `TC 56`, Mastercard `T057`/`T067`) and central banks (ECB XML feed) strictly to calculate and display the mandatory regulatory markup percentage.
3. **Single Customer Prompt:** The terminal or checkout UI presents both the local currency and the converted currency—along with the exact exchange rate and benchmark markup percentage—in a single screen before customer confirmation.

---

## 2. Physical POS Terminal Flow (Card-Present)

In a physical retail environment, the POS terminal uses EMV chip tags (**Tag `5F28`** Issuer Country Code and **Tag `9F42`** Application Currency Code) and a locally cached BIN exclusion table to detect foreign cards before making a lightweight out-of-band REST/JSON quote call to the PA switch.

### POS Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant POS as POS Terminal
    participant Switch as PA Switch (e.g., Pine Labs)
    participant DCC as DCC Microservice & FX Engine
    participant Acquirer as Acquirer -> Visa/MC -> Issuer

    Customer->>POS: Tap / Dip Foreign Card
    POS->>POS: Read EMV Tags (5F28, 9F42) & Check Local BIN Cache
    
    alt Card Currency != INR & Not Excluded
        POS->>Switch: POST /v1/dcc/quote (PAN/BIN, Amount: 10000 INR)
        Switch->>DCC: Verify Server BIN Table & Fetch Treasury FX Rate
        DCC-->>Switch: Rate (1 USD = 86.42 INR), USD Amt ($115.71), Markup (+3.5%)
        Switch-->>POS: Return DCC Quote Payload
        
        POS->>Customer: Prompt: Pay ₹10,000.00 INR or $115.71 USD (Markup 3.5%)?
        Customer->>POS: Selects USD & Enters PIN
        
        POS->>Switch: ISO 8583 0100 (DE4=115.71, DE49=840, DE10=Rate, DE63=DCC_FLAG)
        Switch->>Acquirer: Route ISO 8583 0100 Auth Request
        Acquirer-->>Switch: ISO 8583 0110 (DE39=00 Approved)
        Switch-->>POS: ISO 8583 0110 Approved
        POS->>Customer: Print Compliant Dual-Currency Receipt
    else Domestic Card or DCC Excluded
        POS->>Switch: Standard ISO 8583 0100 (DE4=10000, DE49=356)
        Switch->>Acquirer: Route Standard Auth Request
        Acquirer-->>Switch: ISO 8583 0110 (DE39=00 Approved)
        Switch-->>POS: Approved
    end
```

---

## 3. Online Payment Gateway Flow (Card-Not-Present)

Because browsers do not have access to an EMV chip, the PG uses a **two-tier lookup** triggered when the user enters the first 6–8 digits (BIN) of their card:
1. **Tier 1 (In-Memory Redis BIN Cache):** Sub-5ms check on the PG API Gateway. If `issuer_country == IN` or the BIN is ineligible, the flow short-circuits and never hits the DCC Engine.
2. **Tier 2 (DCC Quote Engine):** Invoked only for eligible foreign BINs, locking the offered exchange rate under a `quote_id` with a 5–15 minute TTL to cover 3D Secure (3DS 2.x) authentication.

### Online PG Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant UI as Checkout SDK / Browser
    participant PG as PG API Gateway & Redis BIN Cache
    participant DCC as DCC Quote Service
    participant Acquirer as 3DS / ACS & Acquirer Network

    Customer->>UI: Enters first 6-8 digits of Card (BIN)
    UI->>PG: POST /v1/bin/lookup (BIN, Base Amount: 10000 INR)
    PG->>PG: Query Redis BIN Cache (ARDEF / MPE Table)

    alt BIN is Foreign & DCC-Eligible
        PG->>DCC: Request FX Quote (BIN, 10000 INR)
        DCC->>DCC: Fetch Treasury Rate + Network Base Rate (TC56/T057/ECB)
        DCC-->>PG: Quote Payload + quote_id (TTL: 10 mins)
        PG-->>UI: { dcc_eligible: true, quote_id, usd_amt, rate, markup_pct }
        
        UI->>Customer: Render Currency Toggle (INR vs. USD + Markup Disclosure)
        Customer->>UI: Selects USD & Clicks "Pay $115.71"
        
        UI->>PG: POST /v1/pay (Card Details, quote_id)
        PG->>DCC: Validate quote_id & Lock Rate
        PG->>Acquirer: Initiate 3DS 2.x Authentication in USD ($115.71)
        Acquirer-->>PG: 3DS Authenticated (CAVV/ECI)
        PG->>Acquirer: ISO 8583 0100 Auth (DE4=115.71, DE49=840, DE63=DCC_FLAG)
        Acquirer-->>PG: ISO 8583 0110 (DE39=00 Approved)
        PG-->>UI: Payment Success + DCC Receipt
    else Domestic BIN or DCC Ineligible
        PG-->>UI: { dcc_eligible: false }
        UI->>Customer: Proceed with Standard INR Checkout
    end
```

---

## 4. POS vs. PG Architectural Comparison

| Dimension | Physical POS (Card-Present) | Online PG (Card-Not-Present) |
| :--- | :--- | :--- |
| **Card Origin Trigger** | EMV Chip Tags (`5F28`, `9F42`) + Track 2 PAN | First 6–8 digits (BIN) typed into checkout form |
| **Short-Circuit Mechanism** | Local terminal EMV check + cached exclusion list | Edge Redis BIN table lookup (`<5 ms`) |
| **Quote Protocol** | Proprietary TCP/ISO `0800` or POS REST API | Asynchronous HTTPS REST API (`POST /v1/dcc/quote`) |
| **Rate Lock Duration (TTL)** | Short (~30–60 seconds while user enters PIN) | Longer (~5–15 minutes to cover 3DS authentication) |
| **Authentication Step** | Offline/Online PIN or Tap | 3D Secure 2.x (Challenge/Frictionless in foreign currency) |
| **Timeout / Expiry Fallback** | Automatically falls back to base INR (`356`) | Defaults back to base INR (`356`) if `quote_id` expires |

---

## 5. ISO 8583 Message Mapping

When a customer accepts DCC, the ISO 8583 `0100` Authorization Request must carry both the converted transaction details and explicit network DCC indicators to prevent issuer double-conversion or compliance chargebacks.

| ISO 8583 Data Element | Customer Declines DCC (Pays INR) | Customer Accepts DCC (Pays USD) |
| :--- | :--- | :--- |
| **DE 4** *(Amount, Transaction)* | `000001000000` (₹10,000.00) | `000000011571` ($115.71) |
| **DE 49** *(Currency Code, Transaction)* | `356` (INR) | `840` (USD) |
| **DE 6** *(Amount, Cardholder Billing)* | *Omitted (populated by Visa/MC)* | `000000011571` ($115.71) |
| **DE 51** *(Currency Code, Cardholder)* | *Omitted (populated by Visa/MC)* | `840` (USD) |
| **DE 10** *(Conversion Rate, Cardholder)* | *Omitted* | Encoded FX conversion rate |
| **DE 48 / DE 63** *(Private/Additional Data)* | Standard POS/PG metadata | **Mandatory DCC Indicator Flag** + Base INR Amount + Markup % |

---

## 6. Network Files, BIN Refresh & Benchmark Rates

### 6.1 BIN Exclusion Table Lifecycle
Card networks prohibit DCC on specific card types (e.g., corporate cards, multi-currency travel wallets). The BIN exclusion list cascades through three layers:
1. **Card Networks to Acquirer/PA (Daily/Weekly):**
   * **Visa:** Publishes **ARDEF** (*Account Range Definition File*) via the **BASE II Edit Package** and weekly Simplified BIN Account Range tables.
   * **Mastercard:** Delivers daily **IPM MPE** (*Mastercard Parameter Extract* — `T067` / `IP0040T1`) snapshots containing flags such as `cardholderCurrencyIndicator` (`C` = multi-currency, `T` = travel card).
2. **PA Switch to POS Terminal:** Compressed delta parameter files pushed during **End-of-Day (EOD) batch settlement** or **Terminal Management System (TMS)** heartbeats.
3. **Server-Side Fallback:** The central DCC switch always validates against the latest daily BIN table before returning a quote.

### 6.2 Why Is It Called the "Edit Package"?
In mainframe banking terminology, **"to edit" means to validate and format** clearing records. Visa's **BASE II Edit Package** (migrating toward **Visa Clearing Exchange / VCX**) is client-side clearing software provided to acquirers/processors that:
* Validates outgoing batch files (`TC 05` sales drafts) for syntax, BIN ranges, and currency rules before submission to VisaNet.
* Unpacks and parses incoming clearing files (`TC 33`) and parameter table updates (`TC 56`, `ARDEF`) into structured files for the bank/PG's database.

### 6.3 Multi-Network Benchmark Rate Ingestion
A PG supporting multi-scheme DCC and T+1 clearing reconciliation must maintain daily base rates from all supported networks and central bank feeds (sourced via Sponsor/Acquiring Bank SFTP drops or Network APIs):

| Source / Network | File / API Name | Purpose in PG Architecture |
| :--- | :--- | :--- |
| **Visa** | **BASE II `TC 56`** *(Currency Conversion Rate Table)* / **Visa FX Rates API** | Calculates `"Markup over Visa base rate"` disclosure and reconciles `TC 33` clearing records. |
| **Mastercard** | **IPM `T057` / `T058`** & **MPE `T067` / `T167`** | Calculates `"Markup over Mastercard base rate"` and reconciles IPM clearing files (`T112`). |
| **ECB (European Central Bank)** | **Daily EuroFX XML Feed** *(updated ~16:00 CET)* | **Mandatory** under EU Regulation 2019/518 to display markup over the ECB rate for EEA/UK-issued cards. |
| **RBI / FBIL (India)** | **FBIL Daily Reference Rate** *(published ~13:30 IST)* | Used for Indian regulatory reporting and accounting compliance (not used for live DCC pricing). |

---

## 7. Clearing & T+1 Settlement Reconciliation Flow

```mermaid
sequenceDiagram
    autonumber
    participant PG as PG Database (dcc_quotes)
    participant Acquirer as Acquiring Bank / Network
    participant Merchant as Merchant Settlement Engine

    Note over PG,Acquirer: End of Day (T+0) Clearing
    PG->>Acquirer: Submit Clearing Batch (Visa TC 05 / MC IPM) with ARN, USD Amt & Base INR Amt

    Note over PG,Acquirer: Next Business Day (T+1 / T+2) Settlement
    Acquirer->>PG: Drop Settled Clearing File (Visa TC 33 / MC IPM T112) + Bank Statement
    PG->>PG: Match Settled Records to dcc_quotes via ARN / RRN
    
    alt DCC Accepted Transaction
        PG->>PG: Verify Settled USD == quote.converted_amount
        PG->>PG: Verify Acquirer Credit == quote.base_inr_amount + DCC Rebate
    else DCC Declined (Cross-Border INR)
        PG->>PG: Verify INR Settlement against stored TC 56 / T057 Base Rate
    end

    PG->>Merchant: Settle Base INR Amount (minus MDR) + Merchant DCC Rebate Share
```

### Key Reconciliation Rules
* **Quote Persistence:** Every quote generated at checkout (`POST /v1/dcc/quote`) must be persisted with `quote_id`, `arn`/`rrn`, `base_inr_amount`, `converted_amount`, `dcc_offered_rate`, `network_base_rate`, and `markup_pct`.
* **Merchant Payout:** The merchant always receives their original **INR base amount** (minus standard MDR) plus their contracted share of the **DCC FX spread rebate**, completely insulating the merchant from currency fluctuations.
