# 📦 Service Index

> **Last Updated**: 2027-01-02 (aligned with workspace repos, `common` v1.41.0 rollout, and live cluster state) | **Total**: 21 Go services + 2 frontends  
> **Stack**: Go 1.27.4 (21/21 Go services) · Kratos v2.9.2 · `common` v1.41.0 (21/21 Go services aligned) · Next.js 16 · React 19 · PostgreSQL · Redis · Dapr · Kubernetes

---

## Service Catalog

This file is the canonical source of truth for per-service maturity, versions, and ports. If a service README or workflow landing page disagrees with this table, update the landing page or README to match this index.

| # | Service | Domain | HTTP | gRPC | Version | Maturity | Worker | Outbox | Idempotency | DLQ |
|---|---------|--------|------|------|---------|----------|--------|--------|-------------|-----|
| 1 | **Auth** | Identity & Access | 8000 | 9000 | `v1.5.0` (+3) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 2 | **User** | Identity & Access | 8001 | 9001 | `v1.2.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 3 | **Customer** | CRM & Analytics | 8003 | 9003 | `v1.5.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | — |
| 4 | **Catalog** | Product & Content | 8015 | 9015 | `v1.6.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 5 | **Pricing** | Product & Content | 8002 | 9002 | `v1.4.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 6 | **Promotion** | Product & Content | 8011 | 9011 | `v1.5.0` (+2) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 7 | **Checkout** | Commerce Flow | 8010 | 9010 | `v1.7.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 8 | **Order** | Commerce Flow | 8004 | 9004 | `v1.5.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | `failed_events` |
| 9 | **Payment** | Commerce Flow | 8005 | 9005 | `v1.4.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 10 | **Warehouse** | Inventory | 8006 | 9006 | `v1.4.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | — |
| 11 | **Fulfillment** | Order Fulfillment | 8008 | 9008 | `v1.4.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | — |
| 12 | **Shipping** | Logistics | 8012 | 9012 | `v1.4.1` | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | — |
| 13 | **Return** | Post-Purchase | 8013 | 9013 | `v1.3.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| 14 | **Loyalty** | Post-Purchase | 8014 | 9014 | `v1.4.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | — |
| 15 | **Gateway** | Platform | 80 | — | `v1.4.0` | 🟡 Feature-Complete (Dev) | ✅ | — | — | — |
| 16 | **Search** | Platform | 8017 | 9017 | `v1.2.0` (+2) | 🟡 Feature-Complete (Dev) | ✅ | — | ✅ | `failed_events` |
| 17 | **Analytics** | Platform | 8019 | 9019 | `v1.5.0` (+3) | 🟡 Feature-Complete (Dev) | ✅ | — | ✅ | ✅ |
| 18 | **Review** | Platform | 8016 | 9016 | `v1.5.0` (+2) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | ✅ |
| 19 | **Common Ops** | Platform | 8018 | 9018 | `v1.4.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | — | — | — |
| 20 | **Notification** | Operations | 8009 | 9009 | `v1.3.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | ✅ | ✅ |
| 21 | **Location** | Operations | 8007 | 9007 | `v1.2.0` (+1) | 🟡 Feature-Complete (Dev) | ✅ | ✅ | — | — |
| — | **Frontend** | UI (Next.js 16) | 3000 | — | `v1.1.0` (+9) | 🟡 Feature-Complete (Dev) | — | — | — | — |
| — | **Admin** | UI (React 19 + Vite) | 3001 | — | `v1.0.0` (+10) | 🟡 Feature-Complete (Dev) | — | — | — | — |

**Maturity Tiers**: ⚪ `Scaffold` (initial skeleton) · 🟡 `Feature-Complete (Dev)` (code builds, deployed in `dev` scope only; no staging env yet, no QSA/security audit) · 🔵 `Staging-Verified` (≥60% critical-path test coverage, secret hygiene clean, staging smoke passed) · 🟢 `Production-Live` (live production cluster, SLO alerts, runbooks verified)  
**Feature Flags**: ✅ SQL table present in `migrations/` · `failed_events` Separate failed-event table · — Not applicable / no SQL table  
**SQL Table Coverage (21 Go services)**: Worker 21/21 · Outbox 17/21 · Idempotency (`event_idempotency` / `processed_events`) 10/21 · DLQ 3/21 (`analytics`, `review`, `notification`; plus `failed_events` in `order`, `search`) · **Gateway is HTTP-only** (`0` SQL tables, no gRPC server)  
**Stack Notes**: All 21/21 Go services and `common` are unified on Go `1.27.4`, Kratos `v2.9.2`, `common@v1.41.0` (`0` `replace` directives), `.golangci.yml` v2, `go-redis/v9`, and OpenTelemetry tracing (`0` legacy Gin). Upcoming `common` working-tree additions include HTTPS `geoip` (with RFC 6598 CGNAT `100.64.0.0/10` and explicit `Lookup` errors), `HS256` `jwt.WithValidMethods`, and `sanitizeColumnName` on `searchFields`. Current active GitOps deployment scope is `dev` only (no `staging` environment); see [GitOps review checklist](10-appendix/checklists/gitops/review_checklist.md) for runtime remediation items.

**Local Cluster (`local-k8s` on `docker-desktop`)**: Running **`68/68` pods Ready** (`21` Go microservices + `MinIO` + `Elasticsearch 8.17.2` `-Xms512m -Xmx512m`, `redis-state`/`redis-pubsub` `1Gi` `hostpath` PVCs, `PgBouncer` `default_pool_size=4, reserve_pool_size=1, max_db_connections=160`, PostgreSQL `max_connections=200`, `81` Dapr subscriptions with `dlq.<svc>.<topic>`), **`~9.4 GiB` (`9,417 Mi`, `59%`) RAM**, `0` restarts, `0` OOMKills, and Option C fallback via `ENABLE_ELASTICSEARCH=false` in `local-k8s/apps/search.yaml`.

**Target Engineering Standardization Backlog**:
- **Event Topic Grammar**: Target standard is **3-segment `<domain>.<entity>.<action>`** (currently mixed 2-seg and 3-seg; `return` emits `orders.return.requested`).
- **Discount Ownership**: `pricing` Discount CRUD endpoints are retired (`410 Gone`); `promotion` owns coupons, BOGO, and campaign discounts (non-stackable best-discount + hard `80%` cap).
- **Trust Boundary & Auth JWT**: Wave 1 adds lightweight HMAC `X-Gateway-Signature` + `X-Gateway-Timestamp` (`common/middleware/gateway_signature.go`, gated by `GATEWAY_HMAC_SECRET`) and `gateway/base/networkpolicy.yaml`. Service-mesh mTLS and RS256 JWKS migration remain deferred to Wave 3 (JWT currently uses **HS256** in `auth/internal/biz/token/token.go`).

---

## Service Details by Domain

### 🛒 Commerce Flow
| Service | Purpose | Key Dependencies |
|---------|---------|-----------------|
| **Checkout** | Cart management, price revalidation, checkout orchestration | Order, Payment, Pricing, Promotion, Shipping |
| **Order** | Order lifecycle (14 states in `internal/constants`), cancellation, capture retry, cleanup jobs | Payment, Warehouse, Fulfillment, Shipping, Customer |
| **Payment** | Payment processing (Stripe, PayPal, VNPay, MoMo), fraud detection (GeoIP + VPN), refunds | External payment gateways, ip-api.com |

### 📦 Product & Content
| Service | Purpose | Key Dependencies |
|---------|---------|-----------------|
| **Catalog** | Product CRUD, EAV attributes, categories, brands, CMS pages | Elasticsearch (via Search) |
| **Pricing** | Dynamic pricing, tax calculation, multi-currency, price rules | Catalog |
| **Promotion** | Campaigns, coupons, BOGO, tiered discounts, order cancellation reversal | Order (event consumer) |

### 🚚 Logistics
| Service | Purpose | Key Dependencies |
|---------|---------|-----------------|
| **Warehouse** | Multi-warehouse inventory, reservations, stock movements, idempotent consumers | Order, Fulfillment (events) |
| **Fulfillment** | Picking → packing → shipping workflow | Warehouse, Catalog, Shipping |
| **Shipping** | Multi-carrier integration (GHN, Grab), webhook processing, JWT auth | External carrier APIs |

### 🔄 Post-Purchase
| Service | Purpose | Key Dependencies |
|---------|---------|-----------------|
| **Return** | Returns, exchanges, refund processing, restock coordination, outbox | Payment, Warehouse, Order, Shipping |
| **Loyalty** | Points, tiers, rewards, referrals, transactional outbox | Order, Customer |

### 🔐 Identity & Access
| Service | Purpose | Key Dependencies |
|---------|---------|-----------------|
| **Auth** | JWT (HS256), Session Management, Token Rotation, OAuth2 (Google/GitHub/Facebook), TOTP MFA & recovery codes | PostgreSQL, Redis |
| **User** | User profiles, RBAC, service access control | Auth |
| **Customer** | Customer profiles, addresses, segmentation, audit logging, LTV analytics | Order (events), Auth |

### ⚙️ Platform & Operations
| Service | Purpose | Key Dependencies |
|---------|---------|-----------------|
| **Gateway** | API routing, auth, rate limiting, circuit breaker, BFF | All services |
| **Search** | Full-text search, visual search, index/history RPCs, synonyms & boost merchandising, DLQ reprocessing | Elasticsearch, Catalog (events), PostgreSQL |
| **Analytics** | Revenue, order, customer, fulfillment, shipping metrics (real event-based) | All services (events) |
| **Review** | Product reviews, ratings, content moderation | Catalog, Customer |
| **Common Ops** | Task orchestration, file operations, MinIO integration | MinIO |
| **Notification** | Email (SendGrid/SES), SMS (Twilio), push, in-app notifications | All services (events) |
| **Location** | Hierarchical location tree (Country → Ward), address validation | — |

---

## Infrastructure Dependencies

| Service | PostgreSQL | Redis | Elasticsearch | Dapr PubSub | External APIs |
|---------|-----------|-------|---------------|-------------|---------------|
| Auth | ✅ | ✅ | — | ✅ | — |
| User | ✅ | ✅ | — | ✅ | — |
| Customer | ✅ | ✅ | — | ✅ | — |
| Catalog | ✅ | ✅ | ✅ | ✅ | — |
| Pricing | ✅ | ✅ | — | ✅ | — |
| Promotion | ✅ | ✅ | — | ✅ | — |
| Checkout | ✅ | ✅ | — | ✅ | — |
| Order | ✅ | ✅ | — | ✅ | — |
| Payment | ✅ | ✅ | — | ✅ | Stripe, PayPal, VNPay, MoMo, ip-api |
| Warehouse | ✅ | ✅ | — | ✅ | — |
| Fulfillment | ✅ | ✅ | — | ✅ | — |
| Shipping | ✅ | ✅ | — | ✅ | GHN, Grab |
| Return | ✅ | ✅ | — | ✅ | — |
| Loyalty | ✅ | ✅ | — | ✅ | — |
| Gateway | — | ✅ | — | ✅ | — |
| Search | ✅ | ✅ | ✅ | ✅ | — |
| Analytics | ✅ | ✅ | — | ✅ | — |
| Review | ✅ | ✅ | — | ✅ | — |
| Common Ops | ✅ | ✅ | — | ✅ | MinIO |
| Notification | ✅ | ✅ | — | ✅ | SendGrid, Twilio |
| Location | ✅ | ✅ | — | ✅ | — |
| Frontend | — | — | — | — | Gateway |
| Admin | — | — | — | — | Gateway |

---

## Common Library (`common` v1.41.0)

Shared packages used across services (`gitlab.com/ta-microservices/common`):

> **Recent Highlights**: All `21/21` Go services are aligned on `common@v1.41.0` (`middleware/gateway_signature.go`, S3 `UploadPresigner`/`PublicObjectURL`, and single-canary circuit breaker `MaxRequests: 1`). Upcoming `common` working-tree additions enforce HTTPS `geoip` (with RFC 6598 CGNAT `100.64.0.0/10` and explicit errors from `Lookup`), `HS256` `jwt.WithValidMethods([]string{"HS256"})`, and `sanitizeColumnName` on `searchFields`. Earlier highlights: `v1.39.0` added Redis 7 ACL (`Username`), TLS 1.2+, `utils/rediskey`, prefix-aware rate limiting, and PgBouncer `PreferSimpleProtocol`; `v1.37.0` upgraded to Go `1.27.4` and removed legacy Gin middleware.

| Package | Purpose | Status |
|---------|---------|--------|
| `common/api/errors` | Shared protobuf/API error definitions | ✅ All services |
| `common/outbox` | `Event`, `GormRepository`, `Worker` for transactional outbox | ✅ Adopted |
| `common/idempotency` | `GormIdempotencyHelper` for event deduplication | ✅ Adopted |
| `common/events` | Dapr publisher/consumer, entity event helpers, validator | ✅ All services |
| `common/client` | gRPC client factory, circuit breaker, service discovery | ✅ All services |
| `common/config` | Config loading (YAML + env vars), Viper integration | ✅ All services |
| `common/errors` | Error classifier, constructors, response types | ✅ All services |
| `common/middleware` | Auth, logging, recovery, tracing middleware | ✅ All services |
| `common/observability` | Health checks, Prometheus, OpenTelemetry | ✅ All services |
| `common/security` | JWT, RBAC, permission helpers | ✅ All services |
| `common/validation` | Request validation utilities | ✅ All services |
| `common/worker` | Base worker infrastructure for background tasks | ✅ All workers |
| `common/data` | Transaction context helpers | ✅ All services |
| `common/repository` | Base repository patterns | ✅ All services |
| `common/utils` | Common utilities (`rediskey` namespace/audit hook, Postgres/Redis helpers, pagination, slugify, etc.) | ✅ All services |
| `common/models` | Shared domain models and DTOs | ✅ All services |
| `common/geoip` | GeoIP lookup utilities | Payment |
| `common/migrate` | Database migration runner | ✅ All services |
| `common/registry` | Service registry helpers | ✅ All services |
| `common/constants` | Shared event topic constants | ✅ All services |
| `common/grpc` | gRPC interceptors and helpers | ✅ All services |
| `common/proto` | Shared proto definitions | ✅ All services |

---

## Quick Reference

```bash
# Build any service
cd <service> && make build

# Run with hot reload
cd <service> && make run

# Run tests
cd <service> && make test

# Generate proto code
cd <service> && make api

# Health check
curl http://localhost:<HTTP_PORT>/health
```

---

*Maintainer: Platform Team · Source: [PORT_ALLOCATION_STANDARD.md](../gitops/docs/PORT_ALLOCATION_STANDARD.md)*
