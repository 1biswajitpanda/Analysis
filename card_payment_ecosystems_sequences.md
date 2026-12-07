# Card Payment Ecosystems: End-to-End Sequence Diagrams

This reference guide covers the **Authentication, Authorization, Clearing, and Settlement** flows across all six card payment ecosystem models.

---

## Ecosystem Comparison Matrix

| # | Ecosystem Model | Who Owns the MID? | Whose Switch Routes First? | Who Settles Money to Merchant? |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Bank Direct POS** | Merchant (issued by Bank) | Acquiring Bank Switch | Acquiring Bank |
| **2** | **Bank Direct PG** | Merchant (issued by Bank) | Acquiring Bank PG/Switch | Acquiring Bank |
| **3** | **Physical/Online Aggregator (PA / PA-P)** | Aggregator (Master MID) | Aggregator Switch (e.g., Pine Labs) | Aggregator (via Escrow Account) |
| **4** | **Pure Tech Payment Gateway (PG)** | Merchant (issued by Bank) | PG Switch (e.g., Plural / Juspay) | Acquiring Bank (PG gets MIS report only) |
| **5** | **Bank-Sponsored POS (MSP)** | Merchant (issued by Bank) | Vendor Switch (e.g., Pine Labs/Worldline) | Acquiring Bank |
| **6** | **PayFac / Cross-Border (PA-CB)** | Platform / Cross-Border PA | Platform / Global Switch | Platform / Cross-Border PA |

---

## 1. Bank-Direct POS Terminal (In-Store)
*No 3DS authentication (uses EMV Chip/PIN instead). Direct connection from POS to Bank Switch; Bank settles directly with the Merchant.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant POS as Bank POS Terminal
    participant Acq as Acquiring Bank Switch
    participant Net as Card Network (Visa/MC/RuPay)
    participant Iss as Issuing Bank
    participant Merch as Merchant Bank Account

    rect rgb(245, 255, 245)
        Note over User, Iss: PHASE 1: EMV AUTHENTICATION & AUTHORIZATION (Real-Time)
        User->>POS: 1. Taps/Inserts Card + Enters PIN (EMV Cryptogram ARQC)
        POS->>Acq: 2. ISO 8583 Auth Request (0100 + DE 55 EMV Data)
        Acq->>Net: 3. Routes ISO 8583 (0100)
        Net->>Iss: 4. Routes ISO 8583 (0100)
        Iss->>Iss: 5. Verifies EMV ARQC, PIN & Balance
        Iss-->>Net: 6. ISO 8583 Approval (0110 + ARPC)
        Net-->>Acq: 7. Routes Approval
        Acq-->>POS: 8. Displays "Approved" & Prints Receipt
    end

    rect rgb(255, 248, 240)
        Note over POS, Merch: PHASE 2: CLEARING & SETTLEMENT (End of Day / T+1)
        POS->>Acq: 9. Batch Close / Upload (End of Day)
        Acq->>Net: 10. Sends Clearing File (Presentment)
        Net->>Iss: 11. Sends Clearing File (Posts to Cardholder Statement)
        Iss->>Net: 12. Transfers Funds (Amount minus Interchange Fee)
        Net->>Acq: 13. Transfers Funds (minus Network Scheme Fee)
        Acq->>Merch: 14. Credits Net Funds (minus Acquirer Markup)
    end
```

---

## 2. Bank-Direct Payment Gateway (Online)
*Bank hosts its own PG and 3DS Server. Runs 3DS authentication first, then ISO 8583 authorization, and settles directly to the Merchant.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant AcqPG as Acquiring Bank PG & 3DSS
    participant DS as Card Network DS
    participant ACS as Issuing Bank ACS
    participant AcqSw as Acquiring Bank Switch
    participant Net as Card Network Switch
    participant Iss as Issuing Bank Host
    participant Merch as Merchant Bank Account

    rect rgb(240, 248, 255)
        Note over User, ACS: PHASE 1: 3DS2 AUTHENTICATION (HTTPS / JSON)
        User->>AcqPG: 1. Enters Card on Bank Checkout Page
        AcqPG->>DS: 2. AReq (JSON over mTLS)
        DS->>ACS: 3. Routes AReq
        ACS-->>DS: 4. ARes (Challenge + acsURL)
        DS-->>AcqPG: 5. Returns acsURL
        AcqPG->>User: 6. Renders Bank ACS Iframe
        User->>ACS: 7. Submits OTP directly to ACS
        ACS->>DS: 8. RReq (Auth Success + CAVV + ECI)
        DS->>AcqPG: 9. Delivers CAVV + ECI
    end

    rect rgb(245, 255, 245)
        Note over AcqPG, Iss: PHASE 2: AUTHORIZATION (ISO 8583)
        AcqPG->>AcqSw: 10. Internal Auth Request (with CAVV + ECI)
        AcqSw->>Net: 11. ISO 8583 (0100)
        Net->>Iss: 12. Validates CAVV & Routes ISO 8583 (0100)
        Iss-->>Net: 13. ISO 8583 Approval (0110)
        Net-->>AcqSw: 14. Routes Approval
        AcqSw-->>User: 15. Shows "Order Confirmed"
    end

    rect rgb(255, 248, 240)
        Note over AcqSw, Merch: PHASE 3: CLEARING & SETTLEMENT (T+1)
        AcqSw->>Net: 16. Sends Clearing File
        Net->>Iss: 17. Sends Clearing File
        Iss->>Net: 18. Settles Funds (minus Interchange)
        Net->>AcqSw: 19. Settles Funds (minus Scheme Fee)
        AcqSw->>Merch: 20. Credits Net Payout (minus MDR)
    end
```

---

## 3. Physical / Online Payment Aggregator (e.g., Pine Labs PA-P, Razorpay)
*Aggregator owns a Master MID with the Acquirer. Transactions route through the Aggregator's switch, and settlement money lands in the Aggregator's RBI Escrow Account before paying out to the Merchant.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant PA as Aggregator (Switch + 3DSS)
    participant DS_ACS as Network DS & Issuer ACS
    participant Acq as Aggregator's Acquiring Bank
    participant Net as Card Network
    participant Iss as Issuing Bank
    participant Escrow as PA RBI Escrow Account
    participant Merch as Merchant Bank Account

    rect rgb(240, 248, 255)
        Note over User, DS_ACS: PHASE 1: AUTHENTICATION (3DS2 if Online / EMV Chip if POS)
        User->>PA: 1. Initiates Payment (Online Checkout or POS Tap)
        PA->>DS_ACS: 2. 3DS2 AReq -> OTP Challenge -> RReq (CAVV) [Skipped if POS]
        DS_ACS-->>PA: 3. Returns CAVV / EMV Cryptogram
    end

    rect rgb(245, 255, 245)
        Note over PA, Iss: PHASE 2: AUTHORIZATION (Multi-Acquirer Routing)
        PA->>PA: 4. Smart Switch selects Acquiring Bank (Master MID)
        PA->>Acq: 5. ISO 8583 Auth (0100 + Master MID + CAVV)
        Acq->>Net: 6. Routes ISO 8583 (0100)
        Net->>Iss: 7. Routes ISO 8583 (0100)
        Iss-->>Net: 8. Approval (0110)
        Net-->>Acq: 9. Routes Approval
        Acq-->>PA: 10. Routes Approval
        PA-->>User: 11. Payment Successful
    end

    rect rgb(255, 248, 240)
        Note over Acq, Merch: PHASE 3: CLEARING & ESCROW SETTLEMENT (T+1)
        Acq->>Net: 12. Sends Clearing File
        Net->>Iss: 13. Sends Clearing File
        Iss->>Net: 14. Transfers Funds (minus Interchange)
        Net->>Acq: 15. Transfers Funds (minus Scheme Fee)
        Acq->>Escrow: 16. Credits Pooled Funds into PA Escrow Account
        Escrow->>Merch: 17. PA splits pool, deducts MDR & pays Merchant
    end
```

---

## 4. Pure Tech Payment Gateway (e.g., Pine Labs Plural Tech Mode, Juspay)
*Merchant holds its own MID with the Acquiring Bank. The PG handles 3DS and technical routing, never touches the money, and only receives an MIS reconciliation report.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant PG as Pure Tech PG (3DSS + Router)
    participant DS_ACS as Network DS & Issuer ACS
    participant Acq as Merchant's Acquiring Bank
    participant Net as Card Network
    participant Iss as Issuing Bank
    participant Merch as Merchant Bank Account

    rect rgb(240, 248, 255)
        Note over User, DS_ACS: PHASE 1: 3DS2 AUTHENTICATION
        User->>PG: 1. Enters Card on Merchant Site (e.g., IRCTC)
        PG->>DS_ACS: 2. 3DS2 AReq -> Issuer ACS OTP Iframe -> RReq
        DS_ACS-->>PG: 3. Returns CAVV + ECI
    end

    rect rgb(245, 255, 245)
        Note over PG, Iss: PHASE 2: AUTHORIZATION (Using Merchant's Own MID)
        PG->>Acq: 4. Sends Auth Request (Merchant MID + CAVV)
        Acq->>Net: 5. ISO 8583 (0100)
        Net->>Iss: 6. ISO 8583 (0100)
        Iss-->>Net: 7. Approval (0110)
        Net-->>Acq: 8. Routes Approval
        Acq-->>PG: 9. Routes Approval
        PG-->>User: 10. Order Confirmed
    end

    rect rgb(255, 248, 240)
        Note over PG, Merch: PHASE 3: DIRECT CLEARING & SETTLEMENT (PG Never Touches Funds)
        Acq->>Net: 11. Sends Clearing File
        Net->>Iss: 12. Sends Clearing File
        Iss->>Net: 13. Settles Funds (minus Interchange)
        Net->>Acq: 14. Settles Funds (minus Scheme Fee)
        Acq->>Merch: 15. Credits Funds DIRECTLY to Merchant Account
        Acq-->>PG: 16. Sends MIS / Reconciliation File (to update PG Dashboard)
    end
```

---

## 5. Bank-Sponsored POS / Managed Services Provider (MSP)
*Vendor (e.g., Pine Labs, Worldline) supplies the POS machine and runs the first-hop switch, but the Bank owns the Merchant MID and settles money directly to the Merchant.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant POS as Vendor POS Terminal
    participant MSP as Vendor Switch (MSP Mode)
    participant Acq as Sponsoring Acquiring Bank
    participant Net as Card Network
    participant Iss as Issuing Bank
    participant Merch as Merchant Bank Account

    rect rgb(245, 255, 245)
        Note over User, Iss: PHASE 1: EMV AUTHENTICATION & AUTHORIZATION
        User->>POS: 1. Taps/Inserts Card + PIN (EMV ARQC)
        POS->>MSP: 2. ISO 8583 (0100 + Bank's Merchant MID)
        MSP->>Acq: 3. Routes ISO 8583 to Sponsoring Bank Switch
        Acq->>Net: 4. Routes ISO 8583 (0100)
        Net->>Iss: 5. Routes ISO 8583 (0100)
        Iss-->>Net: 6. Approval (0110 + ARPC)
        Net-->>Acq: 7. Routes Approval
        Acq-->>MSP: 8. Routes Approval
        MSP-->>POS: 9. Prints Receipt
    end

    rect rgb(255, 248, 240)
        Note over MSP, Merch: PHASE 2: CLEARING & DIRECT BANK SETTLEMENT
        POS->>MSP: 10. Batch Close
        MSP->>Acq: 11. Forwards Batch File to Bank
        Acq->>Net: 12. Sends Clearing File
        Net->>Iss: 13. Sends Clearing File
        Iss->>Net: 14. Settles Funds (minus Interchange)
        Net->>Acq: 15. Settles Funds (minus Scheme Fee)
        Acq->>Merch: 16. Credits Funds DIRECTLY to Merchant (MSP gets rental fee only)
    end
```

---

## 6. Payment Facilitator (PayFac) / Cross-Border Aggregator (PA-CB)
*Software platform (e.g., Shopify, Uber, Stripe) acts as a Master Merchant, programmatically splitting settlement payouts to sub-merchants/sellers (and handling FX conversion if cross-border).*

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant PF as PayFac / Platform (Switch + 3DSS)
    participant DS_ACS as Network DS & Issuer ACS
    participant Acq as Sponsor Acquiring Bank
    participant Net as Card Network (FX Engine)
    participant Iss as Issuing Bank
    participant Sub as Sub-Merchant / Seller Account

    rect rgb(240, 248, 255)
        Note over User, DS_ACS: PHASE 1: 3DS2 AUTHENTICATION
        User->>PF: 1. Checks out on Platform / Marketplace
        PF->>DS_ACS: 2. 3DS2 AReq -> Issuer OTP Challenge -> RReq
        DS_ACS-->>PF: 3. Returns CAVV + ECI
    end

    rect rgb(245, 255, 245)
        Note over PF, Iss: PHASE 2: AUTHORIZATION (Master MID + Sub-Merchant ID Tag)
        PF->>Acq: 4. Auth Request (Master MID + Sub-Merchant ID + CAVV)
        Acq->>Net: 5. ISO 8583 (0100)
        Net->>Iss: 6. ISO 8583 (0100)
        Iss-->>Net: 7. Approval (0110)
        Net-->>Acq: 8. Routes Approval
        Acq-->>PF: 9. Routes Approval
        PF-->>User: 10. Order Confirmed
    end

    rect rgb(255, 248, 240)
        Note over Acq, Sub: PHASE 3: CLEARING, FX & SPLIT SETTLEMENT
        Acq->>Net: 11. Sends Clearing File
        Net->>Iss: 12. Sends Clearing File
        Iss->>Net: 13. Settles Funds (Applies FX rate if Cross-Border)
        Net->>Acq: 14. Transfers Net Settlement to Acquirer
        Acq->>PF: 15. Deposits into PayFac Settlement / Nodal Account
        PF->>Sub: 16. Programmatically splits commission & pays Sub-Merchant
    end
```
