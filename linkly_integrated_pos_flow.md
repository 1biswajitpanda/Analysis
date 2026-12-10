# Linkly Integrated POS Transaction Flow & Switch Migration Guide

## 1. Overview & Architecture
**Linkly** acts as a hardware-agnostic POS integration middleware and cloud bridge sitting between a store's **Cash Register (ECR/POS software)**, physical **PIN Pads** (Ingenico, Verifone, PAX, Castles), and the **Bank's Acquiring Switch** (e.g., Base24-eps).

```
[ Store Cash Register (ECR) ] <---> [ Ingenico / Verifone / PAX PIN Pad ]
                                              |
                                              v
                                 [ LINKLY (Middleware / Cloud) ]
                                              |
                                              v
                              [ Bank Acquiring Switch (Base24-eps) ]
```

### Core Responsibilities of Linkly
* **Till-to-Terminal Integration:** Pushes the exact transaction amount from the ECR to the PIN pad so the cashier does not have to re-key amounts manually.
* **Hardware Abstraction:** Works across multiple terminal vendors (Ingenico, Verifone, PAX, Castles, Clover) and 800+ retail ECR systems.
* **Cloud Routing & Merchant Features:** Routes AS2805/ISO8583 messages to the bank switch while handling tip prompts, surcharging, multi-merchant splitting, and automated receipt formatting back to the ECR.

---

## 2. Linkly Integrated POS Transaction Flow (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor Cashier
    actor Customer
    participant ECR as Store Cash Register (ECR / POS App)
    participant Linkly as Linkly Client & Cloud Bridge
    participant PinPad as PIN Pad (Ingenico / Verifone / PAX)
    participant Switch as Bank Acquiring Switch (Base24-eps)
    participant Scheme as Visa / Mastercard / eftpos

    Cashier->>ECR: Scan items & hit "Card Payment ($50)"
    ECR->>Linkly: Send Payment Request ($50, TxnRef)
    Linkly->>PinPad: Wake up PIN Pad & Display "$50 - Tap/Insert Card"
    Customer->>PinPad: Tap Card & Enter PIN (if required)
    PinPad->>PinPad: Read EMV Chip (ARQC) & Encrypt PIN Block (DUKPT/TPK)
    PinPad->>Linkly: Send Encrypted Card/PIN Payload
    Linkly->>Switch: Forward AS2805 / ISO8583 Auth Request (0100)
    Switch->>Switch: HSM PIN Translation & BIN Routing Check
    Switch->>Scheme: Route Auth Request to Card Network / Issuer
    Scheme-->>Switch: Return Approval (Resp Code 00 + ARPC)
    Switch-->>Linkly: Send AS2805 / ISO8583 Auth Response (0110)
    Linkly->>PinPad: Write ARPC to Card & Print Merchant Copy (if configured)
    Linkly-->>ECR: Send "APPROVED" + Receipt Text to Cash Register
    ECR->>ECR: Automatically Close Bill & Print Customer Tax Invoice
```

---

## 3. Switch Migration Strategy (Legacy Switch to Cloud Switch)

When migrating Linkly acquiring traffic from a legacy switch (e.g., Connex) to a cloud-native switch (e.g., Base24-eps), the work splits cleanly into two layers:

### Layer 1: Physical Terminal Layer (Zero-Touch)
* **Terminal Keys:** By keeping the **exact same HSM LMK (Local Master Key)** on the new cloud switch as the legacy switch, existing terminal PIN and MAC keys remain valid—eliminating physical key re-injection.
* **Terminal Endpoints:** Because physical PIN pads connect to **Linkly's Cloud** rather than directly to the bank switch, no TMS endpoint parameter updates are required on store terminals.

### Layer 2: Linkly Cloud-to-Bank Switch Layer (Centralized Cutover)
1. **Endpoint & Network Cutover:** Update Linkly Cloud's outbound bank host configuration (or front-end Load Balancer/NAC) from the legacy switch IP/URL to the new cloud switch endpoint over VPN/Direct Connect with mutual TLS certificates.
2. **Link-Level Key Exchange (`0800` / `0820`):** Align host-to-host link keys (ZMK/ZPK/ZAK) under the shared LMK and verify AS2805 dynamic key exchange sign-on messages.
3. **AS2805 Message & Subfield Parity:** Validate Australian **eftpos** least-cost routing indicators, surcharge subfields, contactless flags, and formatted receipt text strings returned to the ECR.
4. **Canary MID Rollout:** Route a small pilot cohort of friendly Merchant IDs (MIDs) to the new switch first—verifying approval rates (`00`) and `VSS-110` T+1 settlement parity before scaling across all Linkly merchants.
