# PayFac Clearing & Settlement Architecture with Visa (BASE II)

## 1. Architecture Overview

In a Payment Facilitator (PayFac) model (such as Pine Labs operating with a Sponsor Acquiring Bank), the PayFac often acts as the technical processor connecting directly to **VisaNet** via a **Visa Extended Access Server (EAS)** or **Direct Exchange (DEX)** using the Sponsor Bank's BIN/CIB.

* **BASE I:** Real-time online authorization network (ISO 8583 messages over TCP/IP via EAS).
* **BASE II:** Batch clearing and settlement network using **168-byte fixed-width records** packaged inside a **Center Transaction File (CTF)** and validated via Visa's **Edit Package (EP)**.
* **Fund Settlement:** While the PayFac manages the technical file exchange, net cash settlement occurs between Visa and the **Sponsor Acquiring Bank's settlement account**, which then sweeps funds to the PayFac's nodal/escrow account for sub-merchant payouts.

---

## 2. End-to-End Clearing & Settlement Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant PF as PayFac Core / Switch
    participant EP as BASE II Edit Package (Local)
    participant EAS as Visa EA Server / DEX
    participant VN as VisaNet (VIC)
    participant ISS as Issuing Bank
    participant SB as Sponsor Acquiring Bank

    Note over PF,EP: 1. Outgoing Clearing Generation (EPOUT)
    PF->>EP: Write Raw Outgoing CTF (TC90, TC91, TC05/TC06, TC92)
    EP->>EP: Validate formats, check digits & BINs against ARDEF/VID
    alt Local Validation Failure
        EP-->>PF: Generate EP-110 Reject Report (Fix & Re-inject)
    else Valid Records
        EP->>EAS: Output Validated Outgoing ITF
        EAS->>VN: Transmit Batch File to VisaNet
    end

    Note over VN,ISS: 2. VisaNet Central Processing & Routing
    VN->>VN: Match BASE I Auth (Tran ID), compute Interchange & Assessments
    alt Visa Host Rejection (Duplicate, Closed Acct, Late Presentment)
        VN-->>EAS: Return TC01 (Sales Reject) / TC02 (Credit Reject) with TCR 9
    else Accepted by VisaNet
        VN->>ISS: Forward TC05 (Sale) / TC06 (Refund) for Cardholder Posting
        VN-->>EAS: Send TC33 (Clearing & Settlement Advice + Interchange)
    end
    VN-->>EAS: Send EP747 / VSS Reports (VSS-110 Net Settlement, VSS-120 Fees)

    Note over EAS,PF: 3. Incoming Clearing Ingestion (EPIN)
    EAS->>EP: Feed Incoming Interchange CTF & VSS Reports
    EP->>PF: Parse TC33 (Cleared), TC01/TC02 (Rejects), TC15 (Chargebacks)
    EP-->>PF: Generate EP-200 Returned Items & Settlement Reports

    Note over VN,PF: 4. Financial Settlement & Sub-Merchant Payouts
    VN->>SB: Wire Net Settled Funds (Matches VSS-110)
    SB->>PF: Sweep Net Funds to PayFac Nodal / Escrow Account
    PF->>PF: Verify 3-Way Recon & Release Sub-Merchant Payouts
```

---

## 3. BASE II CTF File Hierarchy & Multi-Line TCR Structure

Every line in a BASE II file is strictly **168 bytes** long. Because a single card transaction requires more than 168 bytes of metadata, each financial transaction (`TC05` or `TC06`) is split into multiple stacked lines called **Transaction Component Records (TCRs)** in strict ascending numerical order.

### File Envelope Hierarchy
1. **`TC90` (File Header):** First line of the file (Sender BIN/CIB, Visa Center ID, Date).
2. **`TC91` (Batch Header):** Marks the start of a batch (grouped by currency/processing type).
3. **`TC05` / `TC06` (Transactions):** Multi-line blocks (`TCR 0` through `TCR 7`).
4. **`TC91` (Batch Trailer):** Marks the end of a batch (record counts & monetary hash totals).
5. **`TC92` (File Trailer):** Last line of the file (total batches, total records, grand monetary totals).

### Multi-Line `TC05` Breakdown
| Line Order | TC (Bytes 1–2) | TCR (Byte 4) | Requirement | Contents |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `05` | `TCR 0` | Mandatory | Core financial data: PAN, Amount, Currency, Purchase Date, Auth Code, ARN, Merchant Name/City/MCC. |
| **2** | `05` | `TCR 1` | Mandatory | POS Entry Mode, Terminal Capability, E-commerce/MOTO flags, Chargeback rights indicator. |
| **3** | `05` | `TCR 3` / `4` | Optional | Industry-specific (Airlines/Car Rental in `TCR 3`) or regional/domestic flags (e.g., India domestic data in `TCR 4`). |
| **4** | `05` | `TCR 5` | Conditional | Visa Transaction ID (`Tran ID` from `BASE I`), Authorized Amount, Validation Code, 3DS (ECI/CAVV) data. |
| **5** | `05` | `TCR 7` | Conditional | EMV Chip data: Cryptogram (ARQC), Terminal Verification Results (TVR), AIP, ATC. |

---

## 4. What the PayFac Sends vs. What the PayFac Receives

### Outgoing Stream (PayFac → Edit Package `EPOUT` → VisaNet)
| File / Record | Direction | Description & Purpose |
| :--- | :--- | :--- |
| **Raw Outgoing CTF (`TC05`)** | PayFac → EP → Visa | **Sales Drafts:** Captures approved `BASE I` authorizations for clearing and fund collection. |
| **Raw Outgoing CTF (`TC06`)** | PayFac → EP → Visa | **Credit Vouchers / Refunds:** Submits merchant-initiated refunds or partial reversals back to cardholders. |
| **Raw Outgoing CTF (`TC07`)** | PayFac → EP → Visa | **Cash Disbursements:** Used for quasi-cash or ATM cash advance transactions (if applicable). |
| **Representment (`TC16` / `TC17`)** | PayFac → EP → Visa | **Dispute Responses:** Submitted when the PayFac/merchant contests an Issuer chargeback (`TC15`) with compelling evidence. |
| **`EP-100` / `EP-110` Reports** | Local EP → PayFac Ops | **Local Pre-Edit Reject Reports:** Generated locally during `EPOUT`. Lists transactions stripped out *before* reaching Visa due to format, check-digit, or ARDEF errors. |

### Incoming Stream (VisaNet → Edit Package `EPIN` → PayFac)
| File / Record | Direction | Description & Purpose |
| :--- | :--- | :--- |
| **`TC33` (Clearing & Settlement Advice)** | Visa → EP → PayFac | **Confirmation of Cleared Items:** Returned for every `TC05`/`TC06` accepted by Visa. Contains the exact **Interchange Fee** and **Fee Program Descriptor**. |
| **`TC01` / `TC02` / `TC03` (Returned Items)** | Visa → EP → PayFac | **Visa Host Rejections:** Returned when Visa rejects an outgoing `TC05` (`TC01`), `TC06` (`TC02`), or `TC07` (`TC03`). Exact reject reason codes sit in **`TCR 9`**. |
| **`TC15` (Chargebacks)** | Issuer → Visa → PayFac | **Disputed Transactions:** Initiated by the Issuing Bank when a cardholder disputes a previously cleared `TC05`. |
| **`EP-200` Series Reports** | Local EP → PayFac Ops | **Incoming Returned Item Reports:** Human-readable summary generated by `EPIN` detailing all `TC01`/`TC02` rejects and `TC15` chargebacks. |
| **`EP747` (`VSS-110` & `VSS-120`)** | Visa → EP → PayFac Finance | **Visa Settlement Service (VSS) Reports:** `VSS-110` shows net cash settlement amounts; `VSS-120` details itemized Interchange and Visa Scheme/Assessment fees. |

---

## 5. Periodic Reference Files Shared by Visa

To ensure the local Edit Package catches formatting and routing errors before Visa penalizes the acquirer/PayFac, Visa periodically distributes reference files via EAS/DEX. Running Edit Package's **`AUTOUPDT`** job parses incoming `TC50` / `T162` administrative records to update the local repository automatically.

| Reference File | Typical Frequency | Purpose & Operational Impact |
| :--- | :--- | :--- |
| **ARDEF** *(Account Range Definition)* | Weekly | Master BIN/account range table. Defines valid card prefixes, PAN lengths (16–19 digits), Luhn check-digit rules, Product ID (Classic, Signature, Infinite), and Funding Source (Debit, Credit, Prepaid). |
| **VID Table** *(Visa Identifier Table)* | Monthly / Periodic | Maps valid Client IDs (CIBs), Business IDs (BIDs), and routing numbers to ensure files route only to active Visa participants. |
| **Repository Value Tables** | Semi-Annual (Visa Business Releases: Apr & Oct) | Master lookup tables for valid MCCs, ISO Country/Currency codes, POS Entry Modes, and Interchange Fee Program eligibility rules. |
| **Currency Conversion Rate File** | Daily | Provides Visa's wholesale FX rates for clearing multi-currency/cross-border `TC05` records and validating DCC/international assessment fees. |
| **Exception / Hot Card File** | Daily / Ad-hoc | Lists compromised, stolen, or blocked PANs that must be declined during stand-in or offline capture. |
| **`TC33.A` Capture File (`TC33-CAP`)** | Daily (Optional) | Provided if the PayFac uses Visa Acceptance / CyberSource for gateway capture; allows automated conversion of captured auths into `TC05` clearing records. |

---

## 6. How to Verify the System is Fully Settled (3-Way Reconciliation)

Before releasing payouts from the nodal/escrow account to sub-merchants, the PayFac's reconciliation engine must verify that the daily clearing cycle is balanced across three layers: **Switch/Database**, **Visa Clearing Advices (`EPIN`)**, and **Bank Cash Movement (`VSS` + Bank Statement)**.

### Step 1: Transaction Volume Reconciliation
Verify that every generated transaction is accounted for as either locally rejected, Visa-rejected, or cleared:
$$	ext{Total Generated } (TC05 - TC06) - 	ext{Local EP Rejects } (EP	ext{-}110) - 	ext{Visa Host Rejects } (TC01 - TC02) = 	ext{Net Cleared Volume } (\sum TC33)$$

### Step 2: Fee & Net Settlement Calculation
Reconcile transaction-level `TC33` records against the summary `EP747` (`VSS-110` and `VSS-120`) reports:
$$	ext{Net Cleared Volume } (\sum TC33) - 	ext{Interchange Fees } (\sum TC33 	ext{ fees}) - 	ext{Visa Scheme Assessments } (VSS	ext{-}120) - 	ext{Chargebacks } (TC15) = 	ext{Expected Net Settlement } (VSS	ext{-}110)$$

### Step 3: End-of-Day Settlement Sign-Off Checklist
1. **Zero Unmatched `BASE I` Auths:** All captured `BASE I` authorizations older than the cut-off window are mapped to a cleared `TC33` (matched via **ARN** and **Visa `Tran ID`**) or queued in an exception retry queue.
2. **All Rejects Triaged:** Every record in `EP-110` (local reject) and `TC01`/`TC02` (Visa reject) is flagged in the PayFac ledger so funds are **not** prematurely paid out to sub-merchants.
3. **VSS-110 Matches Sponsor Bank Credit:** The net settlement figure on `VSS-110` matches the exact wire credit received in the Sponsor Bank's Visa settlement account and swept into the PayFac's nodal/escrow account.
4. **Sub-Merchant Ledger Balanced:** The sum of sub-merchant net payables (Gross Sales minus PayFac MDR/Commission and Reserves) plus PayFac net margin equals the exact cash credited to the nodal/escrow account.
