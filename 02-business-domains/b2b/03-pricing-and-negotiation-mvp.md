# 03. Pricing & Negotiation Mechanisms Comparison (MVP)

**Navigation**: [← 02. Industry & Selling Units](02-industry-and-selling-units.md) | [B2B Hub](README.md) | [04. Payment, Credit & e-Invoice →](04-payment-credit-and-einvoice.md)

---

## 1. Comparison of 4 B2B Pricing & Negotiation Mechanisms

| Criterion | 1. Tiered / Volume Pricing + Tier Price Lists *(Recommended MVP)* | 2. Company-Specific Contract Price Books | 3. RFQ / Quote-to-Order Negotiation | 4. Period-End Rebates / Volume Bonuses |
| :--- | :--- | :--- | :--- | :--- |
| **How It Works** | Shared price lists by tier (Silver / Gold / Distributor) plus quantity breaks (e.g., 1–9 / 10–49 / 50+). | Fixed prices or discounts scoped to `(company_id, sku)` within an effective contract window (`effective_from/to`). | Buyer submits RFQ from cart/SKU list → Sales replies with price & validity → multi-round negotiation → 1-click conversion to Order. | Standard invoicing prices apply; at month/quarter/year close, qualifying revenue earns a rebate payout or Credit Note. |
| **Delivery Speed** | **Fastest** — leverages existing `price_rules` and `pricing` architecture. | Medium — adds contract lifecycle and price-book versioning. | Medium–High — requires new `quote` Bounded Context and Sales Quote Desk UI. | High — requires net-revenue accrual tracking (after returns) and period-close reconciliation. |
| **Buyer Self-Service** | **Very High** — transparent 24/7 pricing and instant ordering. | **Very High** — buyers always see agreed contract rates. | Low–Medium — depends on Sales Rep response SLA. | Low (settled retroactively). |
| **Best-Fit Verticals** | FMCG, wholesale apparel, office supplies, standardized parts. | Mid-market/enterprise accounts with 6–12 month master agreements. | Volatile commodities (steel, construction), custom industrial equipment, large project bids. | Tier 1/2 dealer networks with annual volume targets. |
| **Sales Ops Load** | **Low** (fully automated). | Medium (managed at contract renewal). | **High** (requires quoting staff and margin approvals). | Medium (periodic finance sign-off). |
| **Recommended Phase** | **Phase 1 — MVP** | **Phase 1+ / Phase 2** | **Phase 2** *(pull into MVP only for project/volatile-price verticals)* | **Phase 3** |

---

## 2. Pricing Behavior Across the 3 Operating Models

| Dimension | Hybrid B2C + B2B (1P) | B2B Direct (1P) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **Price Leakage Control** | **High risk**: exposing wholesale rates to retail consumers damages brand equity. Enforce *Login to see price* and partition price caches by `customer_group_id`. | Lower risk with a *Closed Storefront* (KYB approval required before pricing is visible). | Sellers set their own visibility rules; platform must prevent contract price leaks across competing buyers. |
| **Promotion Stacking** | Default to **blocking** B2C coupons (flash sales, retail free-shipping) on top of B2B tier/contract pricing to protect margins. | Restrict promotions to B2B commercial rules (FOC, MOV discounts, early-payment discounts). | Must separate **Seller-funded discounts** from **Platform-funded subsidies** to calculate commissions accurately. |
| **VAT Price Display** | B2C expects **Inc-VAT** pricing; B2B negotiates **Ex-VAT** with line-item tax summarized at checkout. | Standardize side-by-side display: *Ex-VAT unit price*, *VAT rate %*, *Tax amount*, and *Total payable*. | Mandate uniform tax-basis declaration (Ex-VAT vs Inc-VAT) across all sellers for fair comparison. |
| **RFQ Routing** | Routes directly to internal Sales Team (by territory or account tier). | Routes directly to the assigned Account Manager for `company_id`. | Supports **1-to-many** (competitive bidding across sellers) or **1-to-1** (single seller) RFQs without leaking competing quotes. |

---

## 3. Deterministic Pricing Waterfall

The pricing engine must evaluate layers strictly from highest to lowest precedence (extending the existing 4-level fallback documented in [Pricing Management](../commerce/pricing-management.md)):

```mermaid
flowchart TD
    START["Price Request (company_id, sku, qty, warehouse_id, quote_token)"] --> Q{"Valid Locked Quote Token?"}
    Q -->|"Yes"| P1["Priority 1: Locked Quote Price (Quote Snapshot)"]
    Q -->|"No"| C{"Active Company Contract Price Book?"}
    C -->|"Yes"| P2["Priority 2: Contract Price (within effective dates)"]
    C -->|"No"| T{"Matches Volume / Customer Tier Rule?"}
    T -->|"Yes"| P3["Priority 3: Volume Break / Tier Price List"]
    T -->|"No"| P4["Priority 4: 4-Level Base Price (SKU+WH -> SKU -> Product+WH -> Product)"]
    P1 --> MG["Margin Guard / Floor Price Check"]
    P2 --> MG
    P3 --> MG
    P4 --> MG
    MG --> PROMO["Apply Eligible B2B Promos (only if stacking allowed)"]
    PROMO --> TAX["Line-Item VAT Calculation (Ex-VAT -> VAT -> Inc-VAT)"]
    TAX --> END["Final Price + Applied Source Trace (Audit)"]
```

---

## 4. Quote / RFQ State Machine (Phase 2 or MVP+)

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Buyer creates draft from cart or SKU list
    DRAFT --> SUBMITTED: Buyer submits RFQ
    SUBMITTED --> UNDER_REVIEW: Sales Rep picks up request
    UNDER_REVIEW --> QUOTED: Sales sends quote with valid_until
    QUOTED --> COUNTER_OFFERED: Buyer counters price / qty / delivery
    COUNTER_OFFERED --> UNDER_REVIEW: Sales reviews counter-offer
    QUOTED --> ACCEPTED: Buyer accepts quote
    ACCEPTED --> CONVERTED: 1-Click convert to Order (snapshot locked)
    QUOTED --> EXPIRED: valid_until elapsed
    SUBMITTED --> CANCELLED: Buyer withdraws RFQ
    UNDER_REVIEW --> REJECTED: Sales rejects with reason
    QUOTED --> REJECTED: Buyer rejects quote
    CONVERTED --> [*]
    EXPIRED --> [*]
    CANCELLED --> [*]
    REJECTED --> [*]
```

---

## 5. Platform Readiness & Core Business Rules

### Current Baseline Notes
- `pricing` already provides `price_rules` (`pricing/migrations/002_create_price_rules_table.sql`) supporting `bulk`, `customer_segment`, `category`, and `brand`, plus `tax_rules` (`pricing/migrations/006_enhance_tax_rules_for_context.sql`) supporting `applicable_customer_groups`, `postcode`, and `priority`.
- **Mandatory Prerequisite ([Tax Calculation](../commerce/tax-calculation.md))**: `order` currently passes `customer_id` into `customer_group_id` and leaves `product_categories=[]`. Fix this before enabling any B2B pricing or VAT rule sets.
- **Reliability Hardening ([Pricing Management](../commerce/pricing-management.md))**: Add Transactional Outbox reliability for price change events and remove silent fallbacks when rule evaluation fails — silently reverting a corporate contract order to base price causes high-severity financial disputes.

### Core Business Rules & Invariants
- **`BR-PRC-01` (Non-Negative & Margin Floor)**: Final unit prices after all discounts must satisfy `final_unit_price >= 0` and `final_unit_price >= floor_price` *(exceptions require audited Sales Manager approval)*.
- **`BR-PRC-02` (No Default Stacking)**: Prices sourced from **Quotes** or **Contract Price Books** must **not** stack with B2C coupons by default (opt-in only via `allow_stacking = true`).
- **`BR-PRC-03` (Quote Expiry & Snapshot Immutability)**: Expired quotes (`now > valid_until`) cannot convert to orders without issuing a new quote version. Converted `OrderItem` rows store immutable snapshots of quoted price, tax rate, and terms.
- **`BR-PRC-04` (Explainable Price Trace)**: Every calculated price response must expose `price_source` (`QUOTE` | `CONTRACT` | `VOLUME_TIER` | `BASE`) for buyer transparency and accounting audits.

---

## 6. Recommended MVP Scope

- **Default MVP Recommendation (Lowest Risk, Fast ROI)**: **Tiered / Volume Pricing + Customer Group Price Lists** (Silver / Gold / Distributor) + Ex-VAT/Inc-VAT display + lightweight **"Request a Quote"** lead capture form *(handled offline by Sales / assisted order entry)* without building multi-round automated negotiation on Day 1.
- **Pull Full RFQ (`quote` service) into MVP only if**: the launch vertical involves volatile commodity pricing, custom project bids, or >50% of revenue depends on live price negotiation.
- **Defer to Phase 2–3**: Company-specific Contract Price Books, multi-round RFQ with soft stock holds, and period-end Rebates.

---

**Decision Needed from Sponsor (D3)**: Are **Tier Price Lists + Volume Breaks** sufficient for Phase 1 MVP, or is **full multi-round RFQ negotiation** required at launch?
