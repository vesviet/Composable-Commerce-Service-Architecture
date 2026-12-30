# 04. Payment, Credit Terms & Vietnam VAT e-Invoice Comparison

**Navigation**: [← 03. Pricing & Negotiation](03-pricing-and-negotiation-mvp.md) | [B2B Hub](README.md) | [05. Buyer Procurement Workflow →](05-buyer-procurement-workflow.md)

---

## Part A — Payment & Credit Terms

### 1. Comparison of 3 B2B Payment Options

| Criterion | 1. Prepaid / Bank Transfer (VietQR / Virtual Account) *(Recommended MVP)* | 2. Deposit & Milestone / Partial Payment | 3. Net Terms & Credit Limit (Net 7/15/30/60/EOM) |
| :--- | :--- | :--- | :--- |
| **Cash Flow** | 100% paid prior to dispatch (plus VNPay/MoMo for smaller orders). | Deposit upfront (e.g., 30%) at PO confirmation → balance (70%) on delivery/acceptance. | Ship now, pay later within agreed term (`Net 15/30/60` or End of Month `EOM`). |
| **Bad-Debt Risk** | **Near zero**. | **Low–Medium** (upfront deposit covers production/freight exposure). | **High** — requires KYB underwriting, credit limits, Credit Hold, and Dunning. |
| **Technical Complexity** | **Low** — reuses `payment` (Bank Transfer, VNPay, MoMo) + VietQR/VA webhook matching. | Medium — extends `payment` to track multiple payment legs against one `order_id`. | **High** — requires new **`billing-credit`** Bounded Context (Credit Ledger, AR Aging, Dunning, Credit Notes). |
| **Enterprise Adoption** | Medium (many large corporations run scheduled AP payment cycles rather than prepay). | Strong for custom/project orders. | **Very High** — often decisive for mid-market and enterprise retention. |
| **Recommended Phase** | **Phase 1 — MVP** | **Phase 1+ / Phase 2** | **Phase 2** *(pull into MVP only if commercially mandatory)* |

### 2. Core Credit Differences Across the 3 Operating Models

| Dimension | Hybrid B2C + B2B (1P) | B2B Direct (1P) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **Credit Ledger Topology** | **1-to-N** (platform ↔ N buyer companies). | **1-to-N** (selling entity ↔ N dealers/companies). | **M-to-N** (M sellers ↔ N buyer companies). |
| **Default Risk Owner** | Platform owner directly. | Platform owner directly. | Must explicitly decide: *(a)* **Seller underwrites & bears risk**, *(b)* **Platform guarantees** (high capital risk), or *(c)* **3rd-party BNPL/Factoring partner**. |
| **Escrow & Payout Impact** | No escrow required (single treasury account). | No escrow required. | **Very complex**: Net 30 orders lack collected cash at delivery → requires factoring advances or delayed payout until buyer settles. |
| **AR Reconciliation** | Matches directly by `order_id` / `invoice_id`. | Matches directly by `order_id` / `invoice_id` (cleanly automated via Virtual Accounts). | Must reconcile per `sub_order_id`, net out platform commission, and manage cross-period return adjustments. |

### 3. AR Ledger Conservation Laws & Dunning Lifecycle

All credit implementations (`billing-credit`) must enforce these financial invariants:

- **`BR-AR-01` (Accounts Receivable Conservation Law)**:
  - `AR_Balance = ∑ Invoices (Debits) − ∑ Payments (Credits) − ∑ Credit_Notes (Credits)`
  - Record all balance movements as **immutable, append-only ledger entries** — never overwrite running balances directly.
- **`BR-AR-02` (Available Credit Invariant)**:
  - `Available_Credit = Credit_Limit − Credit_Reserved (Pending Orders) − AR_Balance`
  - Reject new Net Terms orders when `Order_Total > Available_Credit` or status is `CREDIT_HOLD` *(except audited Finance/Director overrides)*.
- **`BR-AR-03` (Returns Against Credit Orders)**: Valid returns on unpaid or partially paid credit orders must issue a **Credit Note** reducing `AR_Balance` directly — **never refund cash** exceeding actual funds collected.
- **`BR-AR-04` (Block Credit, Allow Repayment)**: Accounts in `CREDIT_HOLD` or `SUSPENDED` cannot place new credit orders or quotes, but **must still be able** to place prepaid orders and pay overdue invoices.

**Dunning Timeline (extending [Seller & Merchant Flow](../../05-workflows/operational-flows/seller-merchant.md))**:
- `T − 3 days`: Pre-due reminder (Email + In-app to `Finance/Accountant` & `Company Admin`).
- `T = 0 days`: Due-date notice with invoice reference and VietQR/bank transfer instructions.
- `T + 5 days`: Overdue warning level 1 (copy assigned Sales Rep / Account Manager).
- `T + 15 days` *(configurable)*: Automatic `CREDIT_HOLD` (blocks new Net Terms orders).
- `T + 30 / 45 days`: Escalate to Finance & Legal collections workflow.

---

## Part B — Vietnam VAT e-Invoice Compliance

> **Regulatory Note**: B2B electronic invoicing in Vietnam must comply with **Decree 123/2020/ND-CP**, **Decree 70/2025/ND-CP** (amending Decree 123), and **Circular 78**. Final invoice templates, issuance timing, and adjustment procedures must be signed off by **Finance / Vietnam Accounting Specialist** and **Legal Counsel**.

### 1. Comparison of 3 e-Invoice Implementation Options

| Criterion | Option 1: Direct e-Invoice API (VNPT / Viettel S-Invoice / MISA meInvoice) | Option 2: Sync Orders to Existing ERP / Accounting Software (MISA AMIS / Fast / SAP / Odoo) | Option 3 (MVP Interim): Tax Info Capture + Batch Accounting Export |
| :--- | :--- | :--- | :--- |
| **Operating Flow** | `billing-credit` calls the e-Invoice provider API to sign, obtain tax-authority code (CQT), and share XML/PDF links. | Platform publishes order/payment/return payloads to ERP; accountants verify and issue e-Invoices inside ERP. | Checkout captures & validates tax ID, legal name, registered address, and invoice email; exports daily CSV/Excel for accounting. |
| **Strengths** | End-to-end automation; self-service invoice download inside B2B Portal; fewer manual typos. | Preserves a **single accounting source of truth** (prevents revenue, COGS, and inventory drift). | **Fastest launch**, lowest cost, avoids digital-signature integration in Phase 1. |
| **Weaknesses** | Must handle complex statutory flows (adjustment/replacement/cancellation invoices, digital certificates, ERP sync). | Requires reliable Outbox/Retry sync and SKU/customer code mapping with ERP. | Manual workload scales poorly; higher risk of delayed issuance or data entry errors. |
| **Compliance Risk** | Medium (must track XML schema/regulatory updates). | **Low** (maintained by audited accounting software vendors). | Medium–High (risk of missing statutory issuance timing as order volume grows). |
| **Best Fit** | Organizations **without a major ERP** or prioritizing full self-service portal downloads. | Organizations **already running ERP/accounting software** as their system of record. | **Phase 1 MVP** with low daily wholesale volume (<50 orders/day). |

### 2. Mandatory Business Data & Compliance Rules for Vietnam B2B Invoices

1. **Legal Invoice Profile (stored on `company`, snapshotted on `order`)**: Tax ID (`MST`), full registered legal entity name, registered business address (matching business registration), e-Invoice recipient email, and statutory payment method label (`Bank Transfer` / `Cash or Bank Transfer` / `Credit Offset`).
2. **Line-Item VAT Breakdown**: A single B2B order may mix **0%, 5%, 8%, 10%, and VAT-exempt (KCT)** items — never apply a flat order-level VAT rate. *(Requires fixing `product_categories` and `customer_group_id` defects in [Tax Calculation](../commerce/tax-calculation.md)).*
3. **Rounding Consistency**: Lock line-level vs invoice-total rounding rules to match the target e-Invoice provider's XML validation, avoiding 1–2 VND reconciliation discrepancies.
4. **Adjustment & Replacement Invoices**: Returns or post-invoice discounts/rebates must never delete the original issued e-Invoice; preserve immutable linkage across **Original Invoice** ↔ **Adjustment Minutes** ↔ **Adjustment / Replacement e-Invoice**.
5. **Multi-Seller Invoice Split (3P Marketplace Only)**: Product VAT invoices are issued by **each Seller** to the Buyer, while the **Platform** issues separate **commission/service fee** VAT invoices to Sellers.

---

## 3. Service Impact & MVP Recommendation

- **Extend Existing Services**:
  - **`payment`**: Support multi-leg partial/deposit payments, VietQR/Virtual Account reconciliation webhooks, and emit settlement events to `billing-credit`.
  - **`pricing`**: Complete line-item VAT calculation and fix `customer_group_id`/`product_categories` context propagation.
  - **`return`**: Trigger **Credit Note** requests rather than cash refunds for credit-term orders.
- **New Bounded Context**: **`billing-credit`** (decoupled from `payment` to own credit limits, AR ledger, dunning, and e-Invoice/ERP adapters).
- **Recommended MVP Choice**:
  - **Payment**: **VietQR / Bank Transfer + VNPay** *(optional 30/70 deposit for large orders)*.
  - **e-Invoice**: If an ERP already exists → **Option 2 (ERP Sync)**; otherwise start with **Option 3 (validated tax capture + batch export)** in Phase 1 and upgrade to **Option 1 (Direct API)** in Phase 2.

---

**Decision Needed from Sponsor (D4)**:
1. Are **Net 15/30/60 credit terms** mandatory in MVP, or can Phase 1 launch with **Prepaid/VietQR or Deposit**?
2. Will **VAT e-Invoices** integrate directly with a provider API (VNPT/Viettel/MISA), sync to an existing ERP, or use interim batch export in MVP?
