# 02. Industry & Selling Units Comparison (Catalog, UOM, MOQ, Lot/Expiry)

**Navigation**: [← 01. Operating Models](01-operating-models-comparison.md) | [B2B Hub](README.md) | [03. Pricing & Negotiation →](03-pricing-and-negotiation-mvp.md)

---

## 1. Comparison of 5 Common B2B Verticals in Vietnam

The target industry directly drives product modeling (`catalog`), ordering validations (`checkout`), warehouse tracking (`warehouse`), and reverse logistics (`return`).

| Criterion | FMCG & Distribution | Construction Materials / Furniture / Projects | Industrial Equipment / MRO / Spare Parts | Wholesale Apparel / Fashion | Pharma / Food / Chemicals (Regulated) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Selling Units (UOM) & Conversion** | Piece / Pack / **Case** / **Pallet** (fixed integer conversion). | Piece / Meter / m² / **Ton** / **Bag** / **Bundle** (may require decimal quantities). | Piece / Set / Box / Roll / Meter (rich technical specs). | Piece / **Size Run (Pack)** / **Color–Size Lot** (matrix variants). | Box / Pack / **Case** / Kg / Liter (strict conversion ratios). |
| **MOQ / MOV / Step Qty Rules** | Very common: case-level MOQ or minimum order value (MOV) for free delivery. | High: full-truckload, pallet, or project minimums. | Flexible: single-unit MRO spares (`MOQ = 1`) alongside boxed consumables. | Strict: buyers typically must order **complete size runs** or style minimums. | Fixed by packaging tier; maximum caps for controlled substances. |
| **Lot / Expiry / Serial Tracking** | **Mandatory Lot + Expiry (FEFO)** to prevent short-dated shipments. | **Batch/Lot by shade/production run** (tile/paint color consistency across deliveries). | **Serial Number / Warranty** tracking per unit. | Seasonal production lot (less strict expiry requirements). | **Strictly mandatory**: Lot, Expiry, CO/CQ certificates, and batch Recall traceability. |
| **License Gating (`license_required`)** | Low–Medium (alcohol, tobacco, supplements require permits). | Low (hazardous coatings/materials need safety docs). | Medium (regulated measuring/safety gear). | Low. | **Very High**: GPP/GDP/GSP permits verified before unlocking pricing or checkout. |
| **Packaging & Logistics** | Scheduled route delivery, light trucks, high weekly reorder cadence. | **Heavy/bulky freight**: crane/dump trucks, staged deliveries matching site schedule. | Inter-province freight, courier for urgent spares, warehouse self-pickup. | Sacks/bales via regional freight carriers or express parcel. | **Cold Chain** where required, strict receiving verification (POD). |
| **Price Volatility & SKU Lifecycle** | Monthly/quarterly promos; frequent free-of-charge (FOC) bonus stock. | High commodity volatility (steel, cement) → heavy **RFQ** usage. | Large catalog (tens of thousands of SKUs), cross-reference/equivalent parts. | Rapid seasonal turnover; strong end-of-season clearance. | Contract/tender pricing (hospitals, pharmacy chains) and regulated caps. |

---

## 2. Selling Units & Inventory Behavior Across the 3 Operating Models

| Dimension | Hybrid B2C + B2B (1P) | B2B Direct (1P) | Multi-Seller B2B Marketplace (3P) |
| :--- | :--- | :--- | :--- |
| **SKU & UOM Modeling** | Shares master SKUs with B2C; adds B2B packaging definitions (e.g., 1 Case = 24 Base Units). | Can hide single-unit retail options and expose only wholesale UOMs (Case/Pallet/Size Run). | **Most complex**: different sellers define incompatible pack sizes (6-pack vs 12-pack) → requires standardized platform UOM schemas or seller-level Offers. |
| **Stock Isolation & Allocation** | **Requires stock protection rules**: prevents one 500-unit wholesale order from wiping out B2C stock (use *dedicated B2B warehouse* or *B2C safety-stock buffer*). | Entire multi-warehouse pool serves B2B; simpler priority allocation by tier or contract commitments. | Each seller updates inventory independently; high risk of overselling without ERP/WMS API sync. |
| **Catalog Visibility (ACL)** | Uses `product_visibility_rules` to hide B2B-exclusive SKUs (e.g., 50 kg bags, master cartons) from retail storefront and public search. | Filters catalog by **Assigned Catalog / Contract** per company and active `license_required` permits. | Filters simultaneously by **Buyer eligibility** and **Seller status** (auto-hide listings if seller is `SUSPENDED`). |
| **FOC Bonus Stock & Kits** | B2C promos and B2B FOC rules (e.g., buy 10 cases, get 1 free) must be accounted separately for COGS and VAT compliance. | Clean support for contract **Bundles/Kits** and **FOC** goods. | Must clarify who funds FOC goods (platform vs seller) and how bonus lines appear on tax invoices. |

---

## 3. Platform Readiness vs Gaps

- **`catalog`**: Already features a flexible **EAV attribute engine** (strong for high-spec MRO/construction catalogs) and `product_visibility_rules` (`catalog/migrations/024_create_product_visibility_rules.sql`) supporting `customer_group`, `geographic`, `license_required`, and `prescription_required`.
- **`warehouse`**: Already provides **multi-warehouse WMS** (bin/aisle locations, batch picking, inter-warehouse transfers, TTL reservations, `BackorderQueue`).
- **Gaps to Close for B2B**:
  1. No structured **UOM conversion table** mapping wholesale units (`Case`, `Pallet`, `Pack`) to `Base UOM`.
  2. No **MOQ / MOV / Step Qty** constraints on SKU, catalog, or customer-group levels.
  3. No end-to-end **Lot/Batch, Expiry (FEFO), or Serial tracking** from receiving → picking → RMA (if targeting FMCG/Pharma/Construction/Equipment).
  4. **Visibility ACL synchronization into `search` (Elasticsearch)** so search queries and facets never expose restricted SKUs or counts.

---

## 4. Core Business Rules & Invariants

- **`BR-UOM-01` (Base UOM Inventory Conservation)**: All stock reservations, deductions, transfers, and returns in `warehouse` convert to **Base UOM**:
  - `base_units_reserved = ordered_uom_qty × uom_conversion_factor`
  - Changing `uom_conversion_factor` is prohibited while active orders exist for that UOM (create a new packaging version or SKU instead).
- **`BR-MOQ-01` (MOQ & Order Multiple Enforcement)**: Validated on cart add, Quick Order/CSV import, and Quote → Order conversion:
  - `ordered_qty >= min_order_qty` (MOQ)
  - `(ordered_qty − min_order_qty) mod step_qty == 0`
  - *(RFQ-approved exceptions require an explicit override flag and audit trail).*
- **`BR-VIS-01` (License Validity Gating)**: For `license_required` products, the system must verify both **valid permit present** AND **permit expiry date > order date** during catalog browse, search, and checkout confirmation.
- **`BR-INV-01` (Hybrid Channel Stock Protection)**: In Hybrid B2C+B2B, available-to-promise stock obeys `ATP_B2C + ATP_B2B + Safety_Stock <= Physical_On_Hand − Reserved`, preventing wholesale orders from exhausting committed retail allocation.

---

## 5. Recommended Phased Scope

| Capability | Phase 1 — MVP | Phase 2 | Phase 3 |
| :--- | :--- | :--- | :--- |
| **UOM Conversion** | Single-level integer conversion (`Base UOM` ↔ `Case/Pack/Box`). | Multi-level hierarchy (`Unit` → `Inner Box` → `Case` → `Pallet`) & decimal UOMs (kg/m/m²). | Specialized `Size–Color Run` matrix ordering for wholesale apparel. |
| **MOQ / MOV / Step Qty** | SKU-level MOQ & Step Qty + customer-group MOV. | Company-specific contract MOQ overrides (`company_id`). | Allocation quotas per period or customer tier. |
| **Catalog Visibility** | Hide/show by `customer_group` + basic Elasticsearch ACL filter. | Assigned private catalogs per `company_id` + automated license expiry checks. | Multi-seller Offer normalization (if Marketplace is pursued). |
| **Lot / Expiry / Serial** | Include in MVP **only if mandated by vertical** (Pharma/Food/Chemicals). | FEFO picking, near-expiry alerts, lot/serial warranty traceability. | Automated batch Recall workflows & attached digital CO/CQ certificates. |

---

**Decision Needed from Sponsor (D2)**: What is the primary launch vertical? Are **Lot/Expiry (FEFO)**, **decimal quantities**, or **regulated license gating** mandatory in Phase 1?
