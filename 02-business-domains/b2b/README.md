# 🏢 B2B Commerce — Business Model Analysis & Comparison

**Purpose**: Business analysis (BA) and decision matrices supporting the evolution of the current e-commerce microservices platform into a B2B commerce model  
**Audience**: Product Sponsor, Product Manager, Business Analyst, Solution/Technical Architect, Finance & Legal  
**Navigation**: [← Business Domains](../README.md) | [← Main Docs](../../README.md) | [01. Operating Models →](01-operating-models-comparison.md)

---

## 📋 Documents in This Folder

| # | Document | Primary Focus |
| :---: | :--- | :--- |
| **01** | [01-operating-models-comparison.md](01-operating-models-comparison.md) | Detailed comparison of **Hybrid B2C + B2B (1P)**, **B2B Direct (1P)**, and **Multi-Seller B2B Marketplace (3P)** — money/goods flow, impact across 21 services, and weighted scoring matrix. |
| **02** | [02-industry-and-selling-units.md](02-industry-and-selling-units.md) | Comparison of **5 common B2B verticals in Vietnam**, units of measure (UOM), MOQ/MOV/Step Qty, Lot/Expiry/Serial tracking, regulated licensing, and stock isolation. |
| **03** | [03-pricing-and-negotiation-mvp.md](03-pricing-and-negotiation-mvp.md) | Comparison of **4 pricing & negotiation mechanisms for MVP** (Tiered/Volume Pricing, Contract Price Books, RFQ/Quote-to-Order, Rebates), Pricing Waterfall, and RFQ state machine. |
| **04** | [04-payment-credit-and-einvoice.md](04-payment-credit-and-einvoice.md) | Comparison of **Payment & Credit Terms** (Prepaid/VietQR, Deposit/Milestones, Net Terms/Credit Limit) and **3 Vietnam VAT e-Invoice options** (Decree 123/2020, Decree 70/2025, Circular 78). |
| **05** | [05-buyer-procurement-workflow.md](05-buyer-procurement-workflow.md) | Comparison of **Buyer Procurement Workflows** (SMB/Small Dealers, Mid-Market, Enterprise), buyer-side RBAC matrix, approval workflow, bulk ordering, and impersonation. |

---

## 🧭 Platform Baseline (As-Is Ground Truth)

The current platform consists of **23 deployable services** (**21 Go microservices** + **2 frontends**: `frontend` Next.js 16 and `admin` React 19 + Vite), built primarily for **B2C commerce in Vietnam** (VND default currency, VNPay/MoMo/Bank Transfer/COD, GHN/Grab).

### Existing B2B Seeds Already in the Codebase
- **Customer Groups (`customer`)**: Migration `customer/migrations/20260313000001_add_b2b_fields_to_customer_groups.sql` adds 5 columns to `stable_customer_groups`: `is_tax_exempt`, `pricing_tier`, `requires_approval`, `payment_terms`, and `max_credit_limit` *(group-level only; no `Company` legal entity or multi-user hierarchy exists yet)*.
- **Product Visibility (`catalog`)**: Migration `catalog/migrations/024_create_product_visibility_rules.sql` supports visibility rules for `customer_group`, `geographic`, `license_required`, `age_restriction`, and `prescription_required` with an audit history table.
- **Contextual Pricing & Tax (`pricing`)**: Migration `pricing/migrations/002_create_price_rules_table.sql` supports `rule_type` values `bulk`, `customer_segment`, `time_based`, `category`, and `brand`; migration `pricing/migrations/006_enhance_tax_rules_for_context.sql` supports `applicable_customer_groups`, `postcode`, and `priority`. The engine already has 4-level fallback base pricing (SKU+Warehouse → SKU → Product+Warehouse → Product) and multi-currency conversion (see [Pricing Management](../commerce/pricing-management.md)).
- **Warehouse & Payment (`warehouse`, `payment`)**: Multi-warehouse WMS (bin/aisle locations, batch picking, stock transfers, TTL reservations, `BackorderQueue`); VNPay, MoMo, Stripe, PayPal, Bank Transfer, COD, 3-Phase Payment Saga, and escrow release (`MarkPaymentCompleted`).
- **Conceptual Flow Sketches**: [Seller & Merchant Flow](../../05-workflows/operational-flows/seller-merchant.md) §10 outlines initial B2B/Wholesale ideas (B2B buyer registration, tiered pricing, quote requests, Net 30).

### 3 Blocking Prerequisites to Resolve Before B2B Launch
1. **Tax Context Defect (`P1` — Verify Checkout Path)**: `order/internal/biz/checkout/` no longer exists, and `order/internal/biz/order_edit/order_edit.go:706` currently passes `nil` for `customerGroupID` (see [Tax Calculation](../commerce/tax-calculation.md)). Group-based B2B VAT and tax-exempt calculations still require verifying end-to-end propagation of `customer_group_id` and `product_categories`.
2. **2FA Security Gap (`Resolved in Code`)**: `customer/internal/biz/customer/two_factor.go:176-207` now validates TOTP codes via `validateTOTPCode` with positive and negative unit tests (`two_factor_test.go`). Refresh the stale note in [Customer Management](../customer/customer-management.md).
3. **Seller Flow Maturity (Deferred with 3P Marketplace)**: Per [Seller / Merchant Review](../../10-appendix/checklists/workflow/seller-merchant-review.md), seller flows `12.1–12.3` are *Partial*, commission is hardcoded at 10% (`P2-59`), automated seller scoring (`P2-76`) is deferred, and `12.4 B2B / Wholesale` is **Not Implemented** (`P2-5`). Because **D1** selects **1P Hybrid**, 3P seller gaps do not block Phase 1 B2B MVP.

---

## 📊 Master Decision Matrix

| Comparison Dimension | Hybrid B2C + B2B (1P) | B2B Direct (1P / Wholesale) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **Inventory & Invoice Owner** | Single selling entity (1P) | Single selling entity (1P) | Multiple independent sellers (3P) |
| **Reuse of Existing 21 Services** | **Very High** (retains full B2C + adds B2B layer) | **High** (retires consumer-only extras such as retail reviews/loyalty) | **Medium–Low** (requires Seller KYC, Split-Order, Escrow, Commission Matrix) |
| **Selling Units & Inventory** | Shared warehouse → requires B2C vs B2B stock allocation/protection | Simpler; focused on large UOMs (cases/pallets) and scheduled delivery | Most complex: UOM/SKU normalization and real-time sync across sellers |
| **Pricing & Negotiation** | Must prevent wholesale price leakage and B2C promo stacking | Centralized margin floor control by tier and contract | Per-seller pricing rules, RFQ routing, and commission vs discount separation |
| **Credit Terms & e-Invoice** | **1-to-N** AR ledger (centralized, controlled credit risk) | **1-to-N** AR ledger (fits framework contracts and credit limits) | **M-to-N** ledger (complex bad-debt ownership and per-pair reconciliation) |
| **Buyer Procurement UX** | Requires clean dual-mode B2C vs B2B context switching | Dedicated B2B Buyer Portal (Quick Order, Approval, AR) | Complex: cart/PO splitting per seller before or after approval |
| **Implementation Risk & Time-to-Market** | **Low–Medium** | **Low** | **High** (typically 2–3× build cost vs 1P) |
| **Recommended Path** | **Primary choice** if retail already runs | **Primary choice** for wholesale-only / distribution | Defer to **Phase 3+** after 1P stabilizes |

### Recommended 3 New Bounded Contexts (Avoiding *Entity Smuggling*)
- **`company` (or `b2b-account`)**: Legal Entity, KYB / tax ID verification, branches/cost centers, buyer RBAC, and approval policies.
- **`quote`**: RFQ and multi-round negotiation lifecycle, quote versioning, price-validity lock, and 1-click Quote → Order conversion.
- **`billing-credit`**: Credit limit engine, AR ledger, dunning automation, credit notes, and Vietnam VAT e-Invoice / ERP adapter.

---

## 🗺️ Recommended Phased Roadmap

| Phase | Core Scope | Business Validation Goal |
| :--- | :--- | :--- |
| **Phase 1 — MVP (B2B Wholesale)** | Fix `P0` prerequisites (2FA + Tax context) · Basic `company` (KYB/tax ID, Admin + Buyer) · Login-to-see-price, MOQ, Step Qty, single-level UOM · Tiered/Volume Pricing + tier price lists · Quick Order (SKU/CSV), PO Number · VietQR/Bank Transfer + tax info capture for invoicing | Process first real wholesale orders, issue compliant VAT invoices, and protect margins and retail inventory. |
| **Phase 2 — Enterprise Procurement & Credit** | `quote` (full RFQ negotiation + Sales Rep impersonation) · Threshold-based Approval Workflow · `billing-credit` (Net 15/30/60, AR Ledger, Credit Hold, Dunning, Partial Payments) · Automated VAT e-Invoice API & Credit Notes | Retain mid-market/enterprise buyers, reduce quote turnaround time, and control DSO. |
| **Phase 3 — Complex Logistics & Ecosystem** | Multi-address / Split Shipments, LTL/Freight/Self-pickup, digital POD · Framework contracts & period-end rebates · Standing orders / ERP PunchOut (cXML/OCI) · *(Optional)* Multi-seller B2B Marketplace expansion | Optimize multi-site fulfillment and scale GMV through partner ecosystems. |

---

## ⚠️ Living Assumption Register

> Risk formula: `Risk Score = Impact (1–5) × (6 − Confidence (1–5))`. Assumptions scoring **≥ 15** must be validated before locking BRDs or Feature Tickets.

| ID | Assumption | Impact | Confidence | Risk Score | Status | Mitigation / Basis |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **A1** | Target operating model is **1P Hybrid (B2C + B2B)** rather than **Multi-Seller Marketplace**. | 5 | 5 | **5** | **Locked (D1)** | Ratified 2027-01-02; 3P Marketplace deferred to Phase 3+. |
| **A2** | MVP launches with **Prepaid / VietQR / Bank Transfer** before introducing **Net Terms**. | 5 | 4 | **10** | **Locked (D4)** | Ratified 2027-01-02; `billing-credit` and Net Terms deferred to Phase 2. |
| **A3** | Phase 1 uses **interim tax capture / ERP sync** before direct **VN e-Invoice API** integration. | 5 | 4 | **10** | **Locked (D4)** | Ratified 2027-01-02; direct VNPT/Viettel/MISA adapter moves to Phase 2. |
| **A4** | B2B orders share physical warehouses with B2C (protected via allocation/safety stock). | 4 | 3 | **12** | **Active** | Validate concrete safety-stock percentages with Warehouse Ops before MVP launch. |
| **A5** | Initial launch vertical uses **single-level integer UOM** without **Lot/Expiry (FEFO)** or license gating. | 4 | 4 | **8** | **Locked (D2)** | Ratified 2027-01-02; revisit only if launch vertical switches to Pharma/Food/Chemicals. |

---

## ✅ Stakeholder Decision Sign-Off Checklist (Ratified 2027-01-02)

- [x] **D1 — Operating Model**: **Hybrid B2C + B2B (1P)** for Vietnam; Multi-Seller 3P Marketplace deferred to Phase 3+ *(details in [01](01-operating-models-comparison.md))*
- [x] **D2 — Vertical & Selling Units**: Single-level integer UOM (`Base UOM` ↔ `Case/Pack`) + MOQ/Step Qty; Lot/Expiry (FEFO) & license gating deferred unless required by a regulated launch vertical *(details in [02](02-industry-and-selling-units.md))*
- [x] **D3 — MVP Pricing & Negotiation**: **Tiered/Volume Pricing + Tier Price Lists** (Full RFQ deferred to Phase 2) *(details in [03](03-pricing-and-negotiation-mvp.md))*
- [x] **D4 — Payment, Credit & e-Invoice**: **Prepaid / VietQR / Bank Transfer** + interim tax-info capture / ERP sync (Net Terms & Direct VN e-Invoice API deferred to Phase 2) *(details in [04](04-payment-credit-and-einvoice.md))*
- [x] **D5 — Buyer Procurement Model**: **SMB / Mid-Market baseline** (`Company Admin` + `Buyer`, Quick Order/CSV/Reorder/PO Number; multi-level approval workflow deferred to Phase 2) *(details in [05](05-buyer-procurement-workflow.md))*

---

**Last Updated**: 2027-01-02 · **Owner**: Product & BA Team · **Related References**: [Seller & Merchant Flow](../../05-workflows/operational-flows/seller-merchant.md) · [Seller / Merchant Review](../../10-appendix/checklists/workflow/seller-merchant-review.md) · [Platform Comparison](../../01-architecture/platform-comparison-wc-shopify-magento.md)
