# 🗂️ Microservices Codebase Index

> **Last Updated**: 2027-01-02 (synchronized with live repos, `common` versions, and `local-k8s` state)  
> **Standard:** Shopify / Shopee / Lazada Architecture Patterns  
> **Stack**: Go 1.27.4 (21/21 Go services + `common`) · Kratos v2.9.2 · `common` v1.41.0 (21/21 Go services aligned) · OpenTelemetry · Next.js 16 · React 19 · PostgreSQL · Redis · Elasticsearch · Dapr · Kubernetes  
> **Maturity**: 21/21 Go services & 2 frontends 🟡 `Feature-Complete (Dev)` (no staging env yet; no QSA/security audit — see [SERVICE_INDEX.md](SERVICE_INDEX.md))

This file is the canonical repository and codebase map. For per-service maturity, versions, and ports, use [SERVICE_INDEX.md](SERVICE_INDEX.md). For deployment state and GitOps health, use [`gitops/README.md`](../gitops/README.md) and the [GitOps review checklist](10-appendix/checklists/gitops/review_checklist.md). Note: all 20 DB-backed Go services (all except `gateway`) also include a `cmd/migrate/` Goose migration CLI.

> **Branch & Tag Note**: `docs/` tracks `master` while service/infra repos track `main` (`local-k8s/` has `git init` locally, uncommitted). Several repos sit ahead of their latest Git tag (`admin` +10, `frontend` +9, `analytics` +3, `auth` +3, `microservices-agent-skills` +3, `promotion` +2, `review` +2, `search` +2, and `common-operations`/`fulfillment`/`location`/`loyalty-rewards`/`notification`/`pricing`/`return`/`user` +1).

## 📊 Workspace Snapshot (29 Repositories)

- **21 Go Services** (`100%` on Go `1.27.4`, Kratos `v2.9.2`, `common v1.41.0`, OpenTelemetry, `go-redis/v9`, `0` legacy Gin)
- **568 Proto RPCs** across 21 Go services · **347 forward Goose SQL migrations** (`367` total `.sql` files including `20` archived in `order/migrations/archived/`) across 20 DB-backed services
- **1 Shared Go Library**: `common v1.41.0` (`63` Go packages; upcoming working-tree additions: HTTPS `geoip` + CGNAT `100.64.0.0/10`, `HS256` `WithValidMethods`, `sanitizeColumnName` on `searchFields`)
- **2 Frontend Apps**: `frontend` (`v1.1.0` +9, Next.js 16 + React 19) · `admin` (`v1.0.0` +10, React 19 + Vite)
- **5 Supporting Repos**: `gitops`, `gitlab-ci-templates`, `docs`, `microservices-agent-skills` (`v6.3.3` +3), `vesviet` (plus local `local-k8s/` deployment repo, uncommitted)

## 🏗️ Core Business Services
These form the backbone of the e-commerce transaction and user domains:
- **`auth`** — Identity & Authentication, OAuth2, TOTP MFA (`v1.5.0` · 16 RPCs · 9 migrations)
  - API: HTTP/gRPC main server (`cmd/auth/`)
  - Worker: Async Outbox/Event processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`user`** — Admin User Management & RBAC (`v1.2.0` · 23 RPCs · 12 migrations)
  - API: HTTP/gRPC main server (`cmd/user/`)
  - Worker: Async Outbox processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`customer`** — Customer Profiles, Segments, Wishlist Alerts, GDPR (`v1.5.1` · 42 RPCs · 27 migrations)
  - API: HTTP/gRPC main server (`cmd/customer/`)
  - Worker: Async Outbox/Event processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`catalog`** — Product Catalog (EAV, 25k+ SKUs, per-category `return_window_days`) (`v1.6.1` · 72 RPCs · 38 migrations)
  - API: HTTP/gRPC main server (`cmd/catalog/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`order`** — Order Lifecycle (`v1.5.1` · 16 RPCs · 22 forward + 20 archived `.sql` migrations, 42 total)
  - API: HTTP/gRPC main server (`cmd/order/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`payment`** — Multi-Gateway Payment Processing (`v1.4.1` · 24 RPCs · 20 migrations)
  - API: HTTP/gRPC main server (`cmd/payment/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`checkout`** — Cart Management & Checkout Orchestration (`v1.7.1` · 18 RPCs · 9 migrations)
  - API: HTTP/gRPC main server (`cmd/server/`)
  - Worker: Async Outbox/Event processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)

## 📦 Operations & Logistics
- **`warehouse`** — Multi-Warehouse Inventory & Stock Reservations (`v1.4.1` · 67 RPCs · 43 migrations)
  - API: HTTP/gRPC main server (`cmd/warehouse/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`fulfillment`** — Pick/Pack/Ship Workflow (`v1.4.0` · 39 RPCs · 24 migrations)
  - API: HTTP/gRPC main server (`cmd/fulfillment/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`shipping`** — Multi-Carrier Integration (GHN, Grab) (`v1.4.1` · 33 RPCs · 18 migrations)
  - API: HTTP/gRPC main server (`cmd/shipping/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`location`** — Geographic Data & Delivery Zones (`v1.2.0` · 11 RPCs · 9 migrations)
  - API: HTTP/gRPC main server (`cmd/location/`)
  - Worker: Async Outbox processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`return`** — Returns, Exchanges, Refund Processing, Evidence Upload, Category Return Windows (`v1.3.0` · 10 RPCs · 8 migrations)
  - API: HTTP/gRPC main server (`cmd/return/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)

## 📈 Growth & Intelligence
- **`pricing`** — Dynamic Pricing Engine & Tax (`v1.4.0` · 38 RPCs · 11 migrations)
  - API: HTTP/gRPC main server (`cmd/pricing/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`promotion`** — Campaigns, Coupons, Tiered Discounts, TTL Reservations (`v1.5.0` · 28 RPCs · 19 migrations)
  - API: HTTP/gRPC main server (`cmd/promotion/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`loyalty-rewards`** — Points, Tiers, Rewards, Referrals (`v1.4.0` · 22 RPCs · 14 migrations)
  - API: HTTP/gRPC main server (`cmd/loyalty-rewards/`)
  - Worker: Async Outbox/Event processing (`cmd/worker/`)
  - Migrate & Tools: Goose migration CLI (`cmd/migrate/`), config test tool (`cmd/test_config/`)
- **`review`** — Product Reviews, Ratings, Moderation (`v1.5.0` · 18 RPCs · 9 migrations)
  - API: HTTP/gRPC main server (`cmd/review/`)
  - Worker: Async Outbox/DLQ processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`search`** — AI-Powered Product Search, Visual Search & Merchandising (`v1.2.0` · 19 RPCs · 15 migrations)
  - API: HTTP/gRPC main server (`cmd/search/`)
  - Worker: Async Event Consumers/Cron processing (`cmd/worker/`)
  - DLQ Worker: Dead-letter reprocessing (`cmd/dlq-worker/`)
  - Migrate & Sync: Goose DB migration CLI (`cmd/migrate/`), index sync tool (`cmd/sync/`)
- **`analytics`** — Business Intelligence & Metrics (`v1.5.0` · 25 RPCs · 15 migrations)
  - API: HTTP/gRPC main server (`cmd/server/`)
  - Worker: Async event/cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`notification`** — Multi-Channel Notifications (Email, SMS, Push) (`v1.3.0` · 32 RPCs · 14 migrations)
  - API: HTTP/gRPC main server (`cmd/notification/`)
  - Worker: Async Outbox/Cron processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)

## 🌉 Infrastructure & Platform
- **`gateway`** — API Gateway (HTTP-only; Routing, Auth, Rate Limiting, Circuit Breaker, HMAC signing, OpenTelemetry tracing) (`v1.4.0` · 0 gRPC RPCs · 0 SQL tables)
  - API: HTTP main server (`cmd/gateway/`)
  - Worker: Background processing (`cmd/worker/`)
- **`common`** — Shared Go Library `v1.41.0` (`gitlab.com/ta-microservices/common`; Go 1.27.4, 21/21 Go services aligned, Redis ACL/TLS & `utils/rediskey`, PgBouncer `PreferSimpleProtocol`, gRPC health probe & Dapr retry, `middleware/gateway_signature.go`, S3 `UploadPresigner`, `.golangci.yml` v2 standardized; upcoming working-tree additions: HTTPS `geoip` + CGNAT `100.64.0.0/10`, `HS256` `WithValidMethods`, `sanitizeColumnName` on `searchFields`)
- **`common-operations`** — Admin/Support Aggregation API (`v1.4.0` · 11 RPCs · 11 migrations)
  - API: HTTP/gRPC main server (`cmd/common-operations/`)
  - Worker: Background processing (`cmd/worker/`)
  - Migrate: Goose DB migration CLI (`cmd/migrate/`)
- **`gitops`** — Kustomize, ArgoCD manifests, cluster config (`708f8601`: 3-tier Redis ACL manifests, NetworkPolicies, standardized DLQs, Go 1.27.4 overlays)
- **`frontend`** — Customer Next.js 16 + Tailwind CSS Web Application (`v1.1.0`, MFA/OAuth2, notification preferences, wishlist alerts, checkout loyalty redemption, design system: [DESIGN.md](DESIGN.md) & [design-tokens-spec.json](design-tokens-spec.json))
- **`admin`** — Backoffice React 19 + Vite + Ant Design Application (`v1.0.0`, MFA/OAuth2 & profile security, Search Merchandising console, aligned with [DESIGN.md](DESIGN.md))
- **`local-k8s`** — Self-contained Docker Desktop Kubernetes stack (`68/68` pods Ready: `21` Go services + `MinIO` + `Elasticsearch 8.17.2` `-Xms512m -Xmx512m`, `81` Dapr subscriptions with `dlq.<svc>.<topic>`, `~9.4 GiB / 59%` RAM, `0` OOMKills, Option C fallback `ENABLE_ELASTICSEARCH=false`; local `git init`, uncommitted)
- **`docs`** — Platform documentation, ADRs, Design System ([DESIGN.md](DESIGN.md)), OpenAPI/event specs, workflows, and runbooks (`master` branch)
- **`gitlab-ci-templates`** — Shared GitLab CI/CD pipeline templates (`lint-test` on `golang:1.27.4` with `go mod verify`, `golangci-lint`, `go test -race`, and `gitleaks`; `lint-test-frontend` on `node:22-alpine`; `build-image` with BuildKit secrets; `update-gitops-image-tag` with pinned kustomize and manual production gate)
- **`microservices-agent-skills`** — Global Engineering Pack `v6.3.3` (+3) (40 roles, 200 skills: 186 core + 14 overlay, 29 workflows, 63 contracts; paired with workspace [`.agent/`](../.agent/) — see [MICROSERVICES_AGENT_SKILLS_INDEX.md](MICROSERVICES_AGENT_SKILLS_INDEX.md))
- **`vesviet`** — Content / marketing website repository (Hugo/Astro knowledge base & radar)

## 🧬 Common Architectural Patterns
1. **Clean Architecture:** `internal/biz` (Domain), `internal/data` (Repo), `internal/service` (API)
2. **CQRS & Events:** Dapr PubSub for async choreography
3. **Dual Binary:** Separate `cmd/<service>` and `cmd/worker` for independent scaling
4. **Transactional Outbox:** Event publishing via outbox SQL table (`17/21` Go services) for guaranteed delivery
5. **Idempotency:** Event deduplication SQL table (`10/21` Go services) and helpers to prevent duplicate processing
6. **DLQ (Dead-Letter Queue):** Failed event reprocessing via DLQ consumers (SQL DLQ tables in `3/21` Go services + `failed_events` in `2/21`: `order`, `search`)
7. **Resiliency:** Circuit Breakers, Retries, Idempotence Keys
8. **Observability:** OpenTelemetry (Traces/Metrics) integrated via Kratos
