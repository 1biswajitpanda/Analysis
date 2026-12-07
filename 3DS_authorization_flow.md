# 3D Secure (3DS2) & Card Authorization Flow Architecture

## Overview
**3D Secure (3DS2)** is an authentication protocol designed to verify a cardholder's identity with their issuing bank before payment authorization takes place. The end-to-end payment lifecycle splits into two distinct phases:
1. **Authentication Phase (3DS2):** Modern JSON/HTTPS APIs over mutual TLS (mTLS) involving the Merchant/Payment Gateway (3DS Server), Card Network Directory Server (DS), and Issuing Bank's Access Control Server (ACS).
2. **Authorization Phase (Clearing):** Traditional financial messaging using **ISO 8583** over TCP/IP involving the Acquirer, Card Network Switch, and Issuing Bank's Core Host.

---

## End-to-End Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder (Browser)
    participant PG as Merchant / Payment Gateway<br/>(3DS Server)
    participant DS as Card Network DS<br/>(Visa / MC / RuPay)
    participant ACS as Issuer ACS + HSM<br/>(e.g., Wibmo / Fiserv)
    participant Net as Card Network Switch<br/>(ISO 8583 + HSM)
    participant Issuer as Issuing Bank Host<br/>(e.g., Axis Bank CBS)

    rect rgb(240, 248, 255)
        Note over User, ACS: PHASE 1: 3DS2 AUTHENTICATION (HTTPS / JSON APIs)
        User->>PG: 1. Enters card details & clicks Pay
        PG->>PG: 2. BIN lookup (identifies Visa/MC/RuPay)
        PG->>DS: 3. AReq (JSON over mTLS: PAN, Device Data, Amount)
        DS->>ACS: 4. Routes AReq to Issuer's ACS
        ACS->>ACS: 5. Risk Check (RBA) -> Decides Challenge (OTP)
        ACS-->>DS: 6. ARes (Challenge Required + acsURL)
        DS-->>PG: 7. Returns ARes with acsURL
        
        Note over User, ACS: Front-Channel Iframe (Direct Browser-to-Bank)
        PG->>User: 8. Opens Cross-Origin Iframe pointing to acsURL
        User->>ACS: 9. Enters OTP directly in Bank's Iframe (CReq)
        ACS->>ACS: 10. Validates OTP & HSM generates CAVV + ECI
        
        Note over PG, ACS: Back-Channel Result Delivery
        ACS->>DS: 11. RReq (JSON: Auth Success + CAVV + ECI)
        DS->>PG: 12. Forwards RReq (PG stores CAVV + ECI)
        PG-->>DS: 13. RRes (Acknowledges receipt)
        DS-->>ACS: 14. Forwards RRes
        ACS-->>User: 15. Closes Iframe & triggers PG redirect
    end

    rect rgb(245, 255, 245)
        Note over PG, Issuer: PHASE 2: PAYMENT AUTHORIZATION (ISO 8583 / TCP-IP)
        PG->>Net: 16. ISO 8583 Auth (0100) via Acquirer<br/>(Includes PAN, Amount, ECI, Raw CAVV)
        Net->>Net: 17. Stand-In Validation: Network HSM verifies CAVV<br/>Replaces raw CAVV with Pass/Fail flag (e.g., DE 44.13 = Pass)
        Net->>Issuer: 18. Forwards ISO 8583 (0100) with CAVV Pass Flag
        Issuer->>Issuer: 19. Checks Flag == Pass + Account Balance
        Issuer-->>Net: 20. ISO 8583 Approval (0110)
        Net-->>PG: 21. Routes Approval to PG
        PG-->>User: 22. Displays "Order Confirmed"
    end
```

---

## Step-by-Step Breakdown

### Phase 1: 3DS2 Authentication (HTTPS / JSON)
* **Steps 1–2 (Initiation & BIN Lookup):** The cardholder submits card details on the merchant checkout page. The Payment Gateway (PG) checks the **BIN** (first 6–8 digits) to identify the card network (Visa, Mastercard, RuPay, etc.).
* **Steps 3–4 (AReq Routing):** The PG's 3DS Server sends an Authentication Request (`AReq`) over mTLS JSON API to the Card Network's **Directory Server (DS)** (e.g., Visa Secure, Mastercard Identity Check, RuPay PaySecure), which routes it to the issuing bank's **Access Control Server (ACS)**.
* **Steps 5–7 (Risk Evaluation):** The ACS (often managed by specialized vendors like Wibmo, Fiserv, or FIS) evaluates risk and local regulatory mandates (such as RBI Additional Factor of Authentication rules). It replies via `ARes` with an `acsURL` to trigger a challenge.
* **Steps 8–10 (Cross-Origin Iframe & Cryptogram):** The PG opens an `<iframe>` pointing directly to `acsURL`. The user enters the OTP directly into the bank's iframe (`CReq`)—completely bypassing the merchant and PG. Upon verification, the ACS's Hardware Security Module (HSM) signs the transaction using a shared secret key to generate a **CAVV** (Cardholder Authentication Verification Value) and **ECI** (Electronic Commerce Indicator).
* **Steps 11–15 (Back-Channel Delivery):** The ACS sends the `RReq` (Results Request) containing the CAVV and ECI back through the Directory Server to the PG, while closing the front-channel iframe.

### Phase 2: Payment Authorization (ISO 8583 / TCP-IP)
* **Step 16 (Authorization Request):** The PG passes the card details, ECI, and raw CAVV to the Acquiring Bank, which constructs an **ISO 8583 `0100`** message and transmits it over dedicated TCP/IP rails to the Card Network Switch.
* **Step 17 (Network Stand-In CAVV Validation):** If the issuing bank uses Card Network Stand-In Validation, the Card Network's central HSM verifies the raw CAVV using the bank's registered key. It then replaces/strips the raw CAVV and sets a simple Pass/Fail indicator (such as Visa's **Field 44.13**) before forwarding the message. *(Note: If the issuer performs self-validation, the raw CAVV remains in the ISO 8583 payload).*
* **Steps 18–22 (Issuer Approval):** The Issuing Bank checks the validation flag and available balance/credit limit, returning an **ISO 8583 `0110`** approval response back through the network to confirm the order.

---

## Key Entities & Protocols Summary

| Component | Protocol / Transport | Primary Responsibility |
| :--- | :--- | :--- |
| **3DS Server (Merchant / PG)** | JSON / HTTPS (mTLS) | Collects device fingerprint, performs BIN routing, renders ACS iframe, stores CAVV/ECI. |
| **Directory Server (DS)** | JSON / HTTPS (mTLS) | Card network router bridging merchants and issuing bank ACS platforms. |
| **Access Control Server (ACS)** | JSON / HTTPS (mTLS) | Evaluates transaction risk, hosts OTP/biometric challenge iframe, generates CAVV via HSM. |
| **Card Network Switch** | ISO 8583 (TCP/IP) | Routes financial messages and optionally performs Stand-In HSM validation of the CAVV. |
| **Issuing Bank Host (CBS)** | ISO 8583 (TCP/IP) | Verifies authentication flag/cryptogram, checks funds, and approves/declines authorization. |
