# 01. Operating Models Comparison

**Navigation**: [← B2B Hub](README.md) | [02. Industry & Selling Units →](02-industry-and-selling-units.md)

---

## 1. Overview of the 3 B2B Operating Models

| Criterion | Hybrid B2C + B2B (1P) | B2B Direct (1P / Wholesale) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **Business Model** | One company sells directly to both retail consumers (B2C) and business buyers/dealers (B2B) on a shared core. | One company/manufacturer/distributor sells exclusively to businesses, dealers, and project accounts. | Intermediary platform connecting multiple independent suppliers (Sellers) with multiple business buyers (Buyers). |
| **Goods Flow** | Shipped from platform-owned multi-warehouse WMS to both retail and wholesale buyers. | Shipped from platform warehouses (or primary dropship vendors) to businesses/job sites. | Fulfilled from multiple independent seller warehouses (or platform-managed consignment). |
| **Money & Invoice Flow** | Buyers pay the platform directly; platform issues 1 VAT invoice (retail or corporate). | Buyers pay directly or on Net Terms to the platform; platform issues corporate VAT invoices. | Buyers pay into platform escrow or directly to sellers; platform deducts commission and disburses payouts; invoicing splits by legal role. |
| **Target Users** | Individual consumers + Dealers / SMBs / Corporate procurement teams. | Store owners, Tier 1/2 distributors, corporate buyers, internal Sales Reps. | Multi-company Buyers + Multi-vendor Sellers + Marketplace Operations (Admin/Ops). |
| **Storefront UX** | Dual-mode storefront: hides wholesale pricing from retail users, unlocks tiered tables & Quick Order after B2B login. | Dedicated B2B ordering portal (optionally gated behind login — *Closed Storefront*). | Two full portals: B2B Buyer Portal + complete Seller Centre (SKUs, wholesale pricing, quotes, orders, payouts). |
| **Technical Complexity** | Medium | Low–Medium | Very High |
| **Operational Risk & Cost** | Must manage channel conflict (wholesale vs retail pricing and shared inventory contention). | Focused cleanly on margin control, Sales Reps, and 1-to-N credit risk. | Highest: supply–demand cold start, seller quality disputes, fraud, and M-to-N settlement reconciliation. |
| **Fit with Current Platform** | **Very High** (reuses existing B2C core + adds B2B layer). | **Highest** (simplifies retail UX, focuses engineering on B2B core). | **Low for MVP** (seller flows are currently *Partial*). |

---

## 2. Goods, Money & Invoicing Flow Comparison

```mermaid
flowchart LR
    subgraph M1["1P Models: Hybrid B2C+B2B & B2B Direct"]
        B1["Buyers (B2C / Corporate)"] -->|"Order / PO"| P1["Platform (Single Selling Entity)"]
        P1 -->|"Fulfill from Multi-Warehouse"| B1
        B1 -->|"Prepaid / 1-to-N Credit"| P1
        P1 -->|"Direct VAT e-Invoice"| B1
    end

    subgraph M2["3P Model: Multi-Seller B2B Marketplace"]
        B2["Business Buyer"] -->|"1 Cart / Multi-Seller PO"| MP["B2B Marketplace (Orchestrator & Escrow)"]
        MP -->|"Split-Order"| S1["Seller A"]
        MP -->|"Split-Order"| S2["Seller B"]
        S1 -->|"Ship & SLA"| B2
        S2 -->|"Ship & SLA"| B2
        B2 -->|"Payment (Escrow)"| MP
        MP -->|"Commission Deducted & Payout"| S1
        MP -->|"Commission Deducted & Payout"| S2
    end
```

---

## 3. Codebase Ground-Truth Alignment

Per [Seller / Merchant Review](../../10-appendix/checklists/workflow/seller-merchant-review.md):
- **Seller Onboarding (`12.1`), Dashboard (`12.2`), Performance (`12.3`)**: Currently *Partial* — missing duplicate seller tax ID guard (`P2-3`), KYC document cleanup on rejection (`P2-2`), automated seller SLA scoring (`P2-76`), and Seller Improvement Plan automation (`P2-6`).
- **Commission & Escrow (`payment`)**: Escrow release (`MarkPaymentCompleted`) is wired, but commission is hardcoded at **10%** (`P2-59` — no category or contract-based commission matrix).
- **B2B / Wholesale (`12.4`)**: **Not Implemented** (`P2-5`).
- **Ready-to-Reuse 1P Foundations**: `stable_customer_groups` (`customer/migrations/20260313000001_add_b2b_fields_to_customer_groups.sql`), `product_visibility_rules` (`catalog/migrations/024_create_product_visibility_rules.sql`), `price_rules` (`pricing/migrations/002_create_price_rules_table.sql`), and `tax_rules` (`pricing/migrations/006_enhance_tax_rules_for_context.sql`).

> **Key Takeaway**: The platform can evolve rapidly into **1P (Hybrid or Direct)** without multi-seller architectural blockers. Going straight to a **B2B Marketplace** requires resolving both **seller marketplace debt** and **full B2B commerce scope** simultaneously.

---

## 4. Service Impact Matrix (21 Go Services + 2 Frontends + 3 Candidate New Contexts)

Legend: **🟢 Minimal / Reuse** · **🟡 Moderate–Major Extension** · **🔴 New Build / Major Redesign**

| Component | Hybrid B2C + B2B (1P) | B2B Direct (1P) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **`auth` & `gateway`** | 🟡 Add `company_id`, `company_role`, `impersonator_id`, and B2C/B2B session separation | 🟡 Add organization context + optional closed-storefront gating | 🔴 Multi-tenant identity: Buyer Org + Seller Org + Platform Admin + Impersonation |
| **`customer`** | 🟡 Fix 2FA (`P0`), keep retail profile, link users to `company` | 🟢 Fix 2FA (`P0`), slim down consumer-only features | 🟡 Fix 2FA (`P0`), separate Buyer Users and Seller Users |
| **`user`** | 🟡 Add Sales Rep / Account Manager roles | 🟡 Add Sales Rep, Territory, and KYB reviewer roles | 🔴 Complete Seller Admin/Staff, KYC Reviewer, and Dispute Ops RBAC |
| **`catalog`** | 🟡 UOM, MOQ, Step Qty, visibility rules per B2B group | 🟡 UOM, MOQ, Step Qty, Assigned Catalogs | 🔴 Master Product vs Seller Offer mapping, listing moderation, seller CSV import |
| **`search`** | 🟡 Catalog ACL filtering (hide B2B-only SKUs from retail) | 🟡 Filter by `company_id` / contract catalog | 🔴 ACL + seller rating, location, and multi-seller stock filtering |
| **`pricing`** | 🟡 Fix tax context bug, tier price lists, volume breaks, leak prevention | 🟡 Fix tax context bug, contract price books, Ex-VAT / Inc-VAT | 🔴 Price matrix by `(seller_id, company_id, sku)`, discount vs commission split |
| **`promotion`** | 🟡 Isolate B2C coupons from B2B contract pricing (no stacking) | 🟡 Commercial promos (FOC, MOV discounts, early-pay discounts) | 🔴 Platform-funded vs seller-funded vouchers and co-op budgets |
| **`checkout`** | 🟡 Dual-mode cart, Quick Order, CSV upload, PO Number | 🟡 Quick Order, CSV upload, Requisition Lists, PO Number | 🔴 Multi-seller cart splitting & per-seller shipping calculations |
| **`order`** | 🟡 `PENDING_APPROVAL` state, Quote → Order, Split Shipments | 🟡 `PENDING_APPROVAL`, Quote → Order, Standing Orders | 🔴 Parent Order + per-seller Sub-Orders with independent cancel/fulfill states |
| **`payment`** | 🟡 Partial/Deposit, VietQR/VA reconciliation, AR sync events | 🟡 Partial/Deposit, bank transfer auto-reconciliation | 🔴 Per-sub-order escrow, commission matrix (`P2-59`), T+N payout, dispute holds |
| **`warehouse`** | 🟡 UOM ↔ Base Unit conversion + **B2C vs B2B stock allocation** | 🟡 UOM conversion, optional Lot/Expiry, contract reserves | 🔴 Hybrid inventory: seller-managed stock + platform consignment |
| **`fulfillment` & `shipping`** | 🟡 Case/pallet packing, delivery slots, POD, self-pickup | 🟡 LTL/FTL, freight carriers, own fleet, Incoterms, POD | 🔴 Seller self-ship vs platform logistics, per-seller SLA enforcement (`P2-76`) |
| **`location`** | 🟢 Reuse + corporate receiving docks/branches | 🟢 Reuse + freight/truck delivery zones | 🟡 Per-seller serviceability and shipping origin zones |
| **`return`** | 🟡 RMA exchanges + **Credit Notes** for credit-term orders | 🟡 Lot/warranty RMA + Credit Notes | 🔴 Buyer–Seller dispute arbitration and partial commission clawbacks |
| **`loyalty-rewards` & `review`** | 🟢 Keep for B2C; disable or replace with dealer rebates for B2B | 🟢 Optional retirement or repurpose as dealer rebate tiers | 🟡 Seller performance reviews in addition to product reviews |
| **`analytics`** | 🟡 Split B2C vs B2B reporting (DSO, quote conversion, margin) | 🟡 B2B KPIs: DSO, Aging, contract fulfillment, repeat rate | 🔴 Three-sided analytics: Platform, Sellers, and Business Buyers |
| **`notification` & `common-operations`** | 🟡 Templates for approvals, quotes, dunning, and PDF documents | 🟡 Same + territory-based Sales Rep alerts | 🟡 Add seller SLA warnings, KYC outcomes, payouts, and disputes |
| **`frontend` (Next.js)** | 🟡 Add B2B Buyer Portal + personal/company context switcher | 🟡 Pure B2B UX (dense Quick Order grid, AR dashboard) | 🔴 Build both B2B Buyer Portal and complete Seller Centre |
| **`admin` (React + Vite)** | 🟡 KYB review, Price Lists, Quote Desk, AR/Credit Ops | 🟡 Same (minimal consumer screens) | 🔴 Add Seller KYC, listing moderation, commission matrix, payouts, disputes |
| **New: `company`** | 🔴 Legal Entity, KYB/tax ID, branches, RBAC, approval policy | 🔴 Same | 🔴 Must govern both Buyer Organizations and Seller Organizations |
| **New: `quote`** | 🔴 RFQ, negotiation rounds, price lock (Phase 2 or MVP+) | 🔴 Core engine for negotiated wholesale sales | 🔴 1-to-many RFQ routing (competitive vendor bidding) |
| **New: `billing-credit`** | 🔴 1-to-N Credit Limit, AR Ledger, Dunning, Credit Note, e-Invoice | 🔴 Same | 🔴 M-to-N credit exposure, payment guarantees, per-seller tax settlement |

---

## 5. Weighted Scoring Matrix

Scale **1–5** (5 = best for the criterion; for *Operational Risk*, 5 = lowest risk).

| Criterion | Weight | Hybrid B2C + B2B (1P) | B2B Direct (1P) | Multi-Seller B2B Marketplace (3P) |
| :--- | :---: | :---: | :---: | :---: |
| **Time-to-Market** | 25% | 4 *(1.00)* | **5** *(1.25)* | 1 *(0.25)* |
| **Reuse of Existing 21 Services** | 20% | **5** *(1.00)* | 4 *(0.80)* | 2 *(0.40)* |
| **Operational Safety & Low Risk** | 20% | 4 *(0.80)* | **5** *(1.00)* | 1 *(0.20)* |
| **Cashflow, Credit & e-Invoice Control** | 15% | 4 *(0.60)* | **5** *(0.75)* | 2 *(0.30)* |
| **GMV Ceiling & Supply Diversity** | 20% | 3 *(0.60)* | 3 *(0.60)* | **5** *(1.00)* |
| **Weighted Total** | **100%** | **4.00 / 5.00** | **4.40 / 5.00** | **2.15 / 5.00** |

---

## 6. Strategic Recommendation

- **Choose `Hybrid B2C + B2B (1P)`** if you **already operate or plan to operate retail** and want to launch a wholesale/dealer channel quickly using shared warehouses and brand equity.
- **Choose `B2B Direct (1P)`** if you are a **manufacturer, master distributor, or pure wholesaler** serving business customers only — highest execution efficiency and lowest risk (**4.40 / 5.00**).
- **Choose `Multi-Seller B2B Marketplace (3P)`** **only if** your core business is operating a third-party network with committed funding for Seller KYC, Split-Order, Escrow, commission matrices, and M-to-N credit settlement — or **launch 1P in Phase 1–2 and expand to 3P in Phase 3**.
