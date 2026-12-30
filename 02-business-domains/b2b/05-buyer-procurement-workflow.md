# 05. Buyer Procurement & Approval Workflow Comparison

**Navigation**: [← 04. Payment, Credit & e-Invoice](04-payment-credit-and-einvoice.md) | [B2B Hub](README.md)

---

## 1. Comparison of 3 Buyer Segments & Procurement Models

| Criterion | 1. SMB / Small Store Owners & Dealers | 2. Mid-Market Companies | 3. Enterprise Accounts |
| :--- | :--- | :--- | :--- |
| **Buyer Org Structure** | Flat: 1 owner or 1–2 buyers placing orders. | 1 legal entity, 1–3 branches, purchasing staff + manager/accountant. | Multi-branch, multiple **Cost Centers / Departments / Projects**, multiple receiving docks. |
| **Approval Workflow** | **Self-serve**: add to cart and submit directly. | **1-level threshold approval**: e.g., `< 50M VND` auto-approved; `>= 50M VND` requires Manager approval. | **Multi-level dynamic rules** by order value, category, and Cost Center budget (e.g., `Buyer → Dept Head → Finance Director`). |
| **Purchase Order (PO)** | Optional (free-text note if needed). | Recommended internal **PO Number** for accounting reconciliation. | **Mandatory PO Number**, attached signed PO/contract file, and framework-contract budget checks. |
| **Preferred Ordering UX** | Mobile/web fast flow, **1-click Reorder**, favorites list. | **Quick Order Grid** (SKU + Qty), **CSV/Excel Upload**, Requisition Lists. | Standing/Recurring Orders, Multi-ship-to, direct **ERP/PunchOut (cXML/OCI)** integration. |
| **Technical & UX Effort** | **Low** — reuses much of existing `frontend`/`checkout`. | Medium — adds Approval Inbox and team member management. | **High** — dynamic policy engine, department budgets, multi-branch ACL, ERP connectors. |
| **Recommended Phase** | **Phase 1 — MVP** | **Phase 1+ / Phase 2** | **Phase 3** |

---

## 2. Procurement Workflow Across the 3 Operating Models

| Dimension | Hybrid B2C + B2B (1P) | B2B Direct (1P) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **Experience Switching** | Requires an explicit **Context Switcher** (Personal ↔ Company); carts, prices, and addresses stay strictly isolated to avoid ordering at the wrong price or issuing the wrong invoice. | No switcher required — entire site is a high-density B2B Buyer Portal (tables, SKU, UOM, live stock, volume breaks). | Similar to B2B Direct, plus explicit **Seller identity, ship-by SLA, return terms, and shipping fee per vendor**. |
| **Cart Splitting & Approval** | Single approval → single `order_id` sent to warehouse (with optional partial/split shipments). | Same as Hybrid 1P. | **Design decision required**: approve the **entire multi-seller cart once** (then split into N POs) or **split per seller before approval** (approver can approve Seller A and reject Seller B). |
| **Sales Rep Impersonation** | Internal Account Managers can order on behalf of assigned corporate accounts. | High-value capability — many wholesale buyers send orders via chat/email for Sales Reps to enter. | Restrict impersonation strictly to **Platform Reps** (or **single-seller Reps**) without exposing competing vendors' prices or orders. |

---

## 3. Buyer-Side Company RBAC Matrix

| Action | Company Admin | Buyer | Approver | Finance / Accountant | Sales Rep (Impersonator) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| View Assigned Catalog & Contract Pricing | ✅ | ✅ | ✅ | ✅ | ✅ *(assigned accounts only)* |
| Build Cart / Quick Order / CSV Upload | ✅ | ✅ | ✅ *(configurable)* | ❌ | ✅ *(impersonation logged)* |
| Submit RFQ (Quote Request) | ✅ | ✅ | ❌ *(configurable)* | ❌ | ✅ *(on behalf)* |
| Submit Order Within Auto-Approve Limit | ✅ | ✅ *(within limit)* | ✅ | ❌ | ⚠️ *(per policy)* |
| Submit Order Above Limit for Approval | ✅ | ✅ | ✅ | ❌ | ✅ |
| Approve / Reject `PENDING_APPROVAL` Order | ✅ | ❌ | ✅ *(matching threshold/Cost Center)* | ❌ | ❌ *(conflict-of-interest block)* |
| View VAT Invoices, AR Balance & Payments | ✅ | ❌ *(or own orders only)* | ⚠️ *(configurable)* | ✅ | ✅ *(read-only, assigned accounts)* |
| Manage Team, Branches & Approval Rules | ✅ | ❌ | ❌ | ❌ | ❌ |

> **Security Prerequisite (`P0`)**: Per [Customer Management](../customer/customer-management.md), `Verify2FACode` is currently a placeholder returning `true`. **Real TOTP/2FA verification must be implemented** before granting `Company Admin`, `Approver`, or `Finance` access to corporate buyers.

---

## 4. Approval Workflow Flow

```mermaid
flowchart TD
    B["Buyer builds order (Quick Order / CSV / Reorder / Quote)"] --> SUB["Submit with PO Number + Ship-to Branch"]
    SUB --> CHK{"Validate MOQ / License / Credit Hold"}
    CHK -->|"Fail"| ERR["Reject with actionable validation errors"]
    CHK -->|"Pass"| THR{"Exceeds Buyer / Cost Center Threshold?"}
    THR -->|"No"| CONF["CONFIRMED -> Reserve Stock -> Fulfillment"]
    THR -->|"Yes"| PEND["PENDING_APPROVAL (no long-lived stock lock)"]
    PEND --> NOTIF["Notify Approver (Email / In-app)"]
    NOTIF --> DEC{"Approver Decision Within SLA (e.g., 48h)?"}
    DEC -->|"Approve"| REVAL["Re-validate stock, price & credit limit"]
    REVAL -->|"Valid"| CONF
    REVAL -->|"Price/stock drift"| BACK["Return to Buyer for re-confirmation"]
    DEC -->|"Reject"| REJ["REJECTED (reason + audit trail)"]
    DEC -->|"SLA Expired"| ESC["Remind / Escalate or Auto-Cancel per policy"]
```

---

## 5. Bulk & Repeat Procurement Capabilities

| Capability | Business Value | Recommended Priority |
| :--- | :--- | :---: |
| **Quick Order Grid** | Fast multi-line entry of SKU + UOM + Qty with instant per-row stock and MOQ validation. | **Phase 1 — MVP** |
| **CSV / Excel Upload** | Upload hundreds of order lines in one batch with row-level error reporting. | **Phase 1 — MVP** |
| **1-Click Reorder** | Clone any prior order into a fresh cart while re-checking live prices, stock, and MOQ. | **Phase 1 — MVP** |
| **Requisition Lists** | Saved recurring templates per branch/department (e.g., *Q1 Branch Supplies*), shared within the company. | **Phase 2** |
| **Standing / Recurring Orders** | Scheduled automatic orders (weekly/monthly) with optional pre-dispatch approval notice. | **Phase 3** |
| **Multi-ship-to & Split Shipments** | One PO delivered across multiple branches or partial shipments, backed by **Packing Lists & digital POD**. | **Phase 2–3** |

---

## 6. Core Business Rules & Invariants

- **`BR-ORG-01` (Actor vs Legal Entity Separation)**: Every order, quote, approval request, and invoice must record both `company_id` *(legally/financially liable entity)* and `actor_user_id` *(individual performing the action)*. Never overload a single `customer_id` field for both concepts.
- **`BR-APP-01` (No Long-Lived Stock Locks During Approval)**: Orders in `PENDING_APPROVAL` must not hold indefinite inventory reservations in `warehouse` and must not enter `fulfillment`. Re-validate stock, price, and available credit strictly at approval execution time.
- **`BR-APP-02` (No Self-Approval Above Threshold)**: In Mid-Market and Enterprise configurations, the creator (`actor_user_id`) of an over-threshold order cannot self-approve it *(unless explicitly permitted for a `Company Admin`)*.
- **`BR-IMP-01` (Impersonation Audit & Separation of Duties)**: Every Sales Rep action performed on behalf of a buyer must log `impersonated_by_user_id`, timestamp, and reason. Sales Reps may never approve orders on behalf of a customer's `Approver`.

---

## 7. Recommended MVP Scope

- **Phase 1 — MVP**: `Company` account (KYB/tax ID) + 2 basic roles (`Company Admin`, `Buyer`) + Quick Order Grid + CSV Upload + 1-Click Reorder + optional PO Number *(no multi-level approval engine yet)*.
- **Phase 2**: Add `Approver` and `Finance/Accountant` roles, 1-level threshold Approval Workflow, Requisition Lists, and audited Sales Rep Impersonation.
- **Phase 3**: Multi-branch/Cost Center budgets, multi-level approvals, Standing Orders, Multi-ship-to/digital POD, and ERP/PunchOut integration.

---

**Decision Needed from Sponsor (D5)**: In the first 6–12 months, is the primary buyer segment **SMBs / small dealers (single self-serve buyer)** or **mid-market / enterprise teams (mandatory Buyer → Approver workflow)**?
