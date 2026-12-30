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
1. **Tax Context Defect (`P0/P1`)**: Per [Tax Calculation](../commerce/tax-calculation.md), `order` currently passes `customer_id` into the `customer_group_id` slot and sends `product_categories=[]`. This must be fixed before introducing tax-exempt accounts or differentiated B2B VAT rates.
2. **2FA Security Gap (`P0`)**: Per [Customer Management](../customer/customer-management.md), `Verify2FACode` is currently a placeholder returning `true`. Enterprise accounts holding credit limits cannot go live until real TOTP verification is enforced.
3. **Seller Flow Maturity**: Per [Seller / Merchant Review](../../10-appendix/checklists/workflow/seller-merchant-review.md), seller flows `12.1–12.3` are *Partial*, commission is hardcoded at 10% (`P2-59`), automated seller scoring (`P2-76`) is deferred, and `12.4 B2B / Wholesale` is **Not Implemented** (`P2-5`).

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

| ID | Unverified Assumption | Impact | Confidence | Risk Score | Consequence if False | Validation Path |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **A1** | Target operating model is **1P (Hybrid or Direct)** rather than **Multi-Seller Marketplace**. | 5 | 2 | **20** | Changes order splitting, escrow, M-to-N credit architecture, and increases build cost 2–3×. | Confirm with Product Sponsor / Executive Team. |
| **A2** | MVP can launch with **Prepaid / Bank Transfer (or Deposit)** before introducing **Net Terms**. | 5 | 2 | **20** | If Net Terms are mandatory at launch, `billing-credit` and credit-risk ops move into Phase 1. | Align with Sales Director & Finance. |
| **A3** | E-commerce platform **integrates directly with a VN e-Invoice provider** (VNPT/Viettel/MISA) rather than syncing to an **existing ERP**. | 5 | 2 | **20** | Determines system boundary: direct e-Invoice adapter vs ERP order-sync integration. | Review with Chief Accountant & Legal. |
| **A4** | B2B orders share physical warehouses with B2C (protected via allocation/safety stock). | 4 | 2 | **16** | Risk of large wholesale orders depleting retail stock or delaying fulfillment SLAs. | Validate with Warehouse Operations (WMS). |
| **A5** | Initial launch vertical does **not** require **Lot/Expiry (FEFO)** or regulated-license gating in MVP. | 4 | 2 | **16** | Regulated verticals (Pharma/Food/Chemicals) require lot/expiry and license checks from Day 1. | Lock priority launch vertical. |

---

## ✅ Stakeholder Decision Sign-Off Checklist

Confirm these 5 decisions before advancing to **Event Storming**, **Use Cases**, and **Feature Tickets** for Phase 1:

- [ ] **D1 — Operating Model**: `[ ] Hybrid B2C + B2B (1P)` · `[ ] B2B Direct (1P)` · `[ ] Multi-Seller B2B Marketplace (3P)` *(details in [01](01-operating-models-comparison.md))*
- [ ] **D2 — Vertical & Selling Units**: Lock primary industry, UOM conversion depth, Lot/Expiry needs, and license checks *(details in [02](02-industry-and-selling-units.md))*
- [ ] **D3 — MVP Pricing & Negotiation**: `[ ] Tiered/Volume + Tier Price Lists` · `[ ] Include Full RFQ in MVP` *(details in [03](03-pricing-and-negotiation-mvp.md))*
- [ ] **D4 — Payment, Credit & e-Invoice**: `[ ] Prepaid/VietQR` vs `[ ] Deposit` vs `[ ] Net Terms in MVP`; e-Invoice approach `[ ] Direct API` vs `[ ] ERP Sync` vs `[ ] Interim Export` *(details in [04](04-payment-credit-and-einvoice.md))*
- [ ] **D5 — Buyer Procurement Model**: `[ ] SMB/Dealers (self-serve)` · `[ ] Mid-Market (1-level approval)` · `[ ] Enterprise (multi-level/cost centers)` *(details in [05](05-buyer-procurement-workflow.md))*

---

**Related References**: [Seller & Merchant Flow](../../05-workflows/operational-flows/seller-merchant.md) · [Seller / Merchant Review](../../10-appendix/checklists/workflow/seller-merchant-review.md) · [Platform Comparison](../../01-architecture/platform-comparison-wc-shopify-magento.md)
