# 🚀 Enterprise E-Commerce Microservices Platform

> **Composable commerce platform** built on 21 Go microservices + 2 frontends (23 deployable services) with event-driven architecture.  
> Handles the complete customer journey: **Browse → Search → Cart → Checkout → Pay → Fulfill → Ship → Return**.

[![Go 1.27.4](https://img.shields.io/badge/Go-1.27.4-00ADD8?logo=go)](https://go.dev/)
[![Kratos v2](https://img.shields.io/badge/Framework-Kratos_v2-blue)](https://go-kratos.dev/)
[![Services](https://img.shields.io/badge/Services-23-green)]()
[![GitOps](https://img.shields.io/badge/Deploy-GitOps_+_ArgoCD-orange)](https://argo-cd.readthedocs.io/)

---

## Product Positioning (What This Platform Is / Is Not)

- **Target Model (1P Hybrid)**: First-party **Hybrid B2C + B2B Wholesale** composable commerce platform designed for the **Vietnam market** (VND, VNPay, MoMo, Bank Transfer, COD, GHN, Grab).
- **Current Maturity**: All 21 Go services and 2 frontends are **`Feature-Complete (Dev)`** — active GitOps scope is `dev` only (no `staging` environment; formal production hardening and security audits are pending).
- **Out of Current Scope**: Multi-seller **3P Marketplace** (Seller KYC, Split-Order, dynamic commission matrix, M-to-N credit) is explicitly **deferred to Phase 3+**; formal regulatory certifications (PCI DSS, ISO, SOC 2) have **not** been audited.

## Current Status And Sources Of Truth

- **Service maturity, ports, versions**: [SERVICE_INDEX.md](SERVICE_INDEX.md)
- **Codebase and repository map**: [CODEBASE_INDEX.md](CODEBASE_INDEX.md)
- **GitOps deployment model**: [../gitops/README.md](../gitops/README.md)
- **Current GitOps/runtime issues**: [GitOps review checklist](10-appendix/checklists/gitops/review_checklist.md)

This README is the platform overview. When maturity or deployment status in other docs conflicts with the files above, defer to those source-of-truth documents.

---

## 💎 Business Value

| Capability | What It Delivers |
|-----------|-----------------|
| **Full Commerce Flow** | Cart → checkout → payment → fulfillment → shipping → delivery with real-time status |
| **Multi-Gateway Payments** | Stripe, PayPal, VNPay, MoMo with fraud detection (GeoIP + VPN/proxy) |
| **Inventory Management** | Multi-warehouse stock tracking, reservations, low-stock alerts |
| **Multi-Carrier Shipping** | GHN, Grab with webhook tracking and automated label generation |
| **Returns & Exchanges** | Automated refund, restock, exchange order creation, shipping labels |
| **Loyalty & Rewards** | Points system, tier management, referrals, bonus campaigns |
| **Dynamic Pricing** | Rule-based pricing, promotions, coupons, BOGO, tiered discounts |
| **Real-Time Analytics** | Revenue, orders, fulfillment, shipping, customer cohort metrics (event-based) |
| **Intelligent Search** | Full-text + faceted search with Elasticsearch, autocomplete, analytics |
| **Enterprise Security** | JWT (HS256) + OAuth2 + TOTP MFA, rate limiting, audit logging, PCI DSS-oriented gateway tokenization (no PAN stored; formal QSA audit pending) |

### Design Principles
- **Independent scaling** — each service scales separately (e.g., 10× Order during peak, 1× Analytics)
- **Fault isolation** — if Review crashes, customers still shop and pay
- **GitOps-managed deploys** — ArgoCD + Kustomize with environment-specific controls
- **Event-driven** — services communicate via Dapr PubSub, transactional outbox guarantees delivery

---

## 🤔 Why Build This?

Off-the-shelf platforms (Shopify, WooCommerce, Magento) get you started fast — but hit walls at scale:

| Challenge | Off-the-Shelf | This Platform |
|-----------|--------------|---------------|
| **Vietnam payment gateways** (VNPay, MoMo) | Third-party plugins, unreliable | Native integration, circuit breaker, failover |
| **Multi-warehouse + WMS** | Basic or enterprise-only (licensing varies) | Built-in: bin location, batch picking, stock reservation |
| **Peak traffic** (e.g., flash sale) | Scale entire monolith 10× | Scale only Order + Payment 10×, rest unchanged |
| **Transaction fees** | SaaS plans may add platform fees | No platform license fee *(gateway MDR & infra costs still apply)* |
| **Data ownership** | SaaS provider holds your data | Self-hosted, full control |
| **Event reliability** | Webhooks can miss, hooks are synchronous | Transactional outbox + async PubSub + DLQ |

> **TCO Note**: Self-hosted ownership eliminates SaaS/enterprise licensing fees, but **does not mean zero cost** — budget for Kubernetes infrastructure, payment gateway transaction fees (VNPay/MoMo/Stripe), observability, and dedicated Go/DevOps engineering maintenance.

📄 [Full comparison: Composable Commerce Platform vs Shopify vs WooCommerce vs Magento](01-architecture/platform-comparison-wc-shopify-magento.md)

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph "🌐 Clients"
        FE["Customer Website (Next.js)"]
        ADMIN["Admin Dashboard (React)"]
    end

    subgraph "🚪 API Gateway"
        GW["Gateway — Auth · Rate Limit · Routing"]
    end

    subgraph "🔐 Identity"
        AUTH["Auth"]
        USR["User"]
        CUST["Customer"]
    end

    subgraph "📦 Product"
        CAT["Catalog"]
        PRC["Pricing"]
        PROMO["Promotion"]
        SEARCH["Search (ES)"]
    end

    subgraph "🛒 Commerce"
        CK["Checkout"]
        ORD["Order"]
        PAY["Payment"]
    end

    subgraph "🚚 Logistics"
        WH["Warehouse"]
        FF["Fulfillment"]
        SH["Shipping"]
        LOC["Location"]
    end

    subgraph "🎁 Post-Purchase"
        RET["Return"]
        LR["Loyalty"]
        REV["Review"]
    end

    subgraph "📡 Platform"
        AN["Analytics"]
        NOTIF["Notification"]
        OPS["Common-Operations"]
    end

    FE & ADMIN --> GW
    GW --> AUTH & CUST & CAT & SEARCH & CK & ORD

    CK -->|"CreateOrder"| ORD
    CK -->|"Authorize"| PAY
    ORD -->|"order.confirmed"| WH
    ORD -->|"order.paid"| FF
    FF -->|"fulfillment.completed"| SH
    SH -->|"shipping.delivered"| ORD
    ORD -->|"order.cancelled"| LR & PROMO
    RET -->|"refund gRPC"| PAY
    RET -->|"restock gRPC"| WH
    CAT -->|"product events"| SEARCH & AN
    ORD -->|"order events"| AN & CUST & NOTIF
```

### Technology Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Go 1.27.4 (21/21 Go services) · Kratos v2.9.2 (Google's microservice framework) |
| **Frontend** | Next.js 16 + React 19 + Ant Design (customer) · React 19 + Vite + Ant Design (admin) |
| **Database** | PostgreSQL 15+ (per-service isolation) |
| **Cache** | Redis 7+ (caching, sessions, distributed locks) |
| **Search** | Elasticsearch 8.11+ |
| **Messaging** | Dapr PubSub (Redis Streams) |
| **API** | gRPC (internal) + REST via gRPC-Gateway (external) |
| **Deploy** | Docker · Kubernetes (`local-k8s` on `docker-desktop`; `gitops` on `dev`/`production`) · ArgoCD (GitOps) |
| **Observability** | Prometheus · Grafana · OpenTelemetry (OTLP / Jaeger) |
| **Shared Library** | `common` v1.40.0 baseline (`12/21` on `v1.40.0`, `9/21` on `v1.39.0`; Wave 0/1 queued for `v1.40.1`) — outbox, idempotency, health, config, Redis ACL/TLS/`utils/rediskey`, PgBouncer `PreferSimpleProtocol`, JWT key rotation, circuit breaker, `gateway_signature.go` |

---

## 🚀 Getting Started

See [local-k8s/README.md](../local-k8s/README.md) for the Docker Desktop Kubernetes local stack setup (PostgreSQL 16, PgBouncer, 3-Tier Redis 7.4.1 with ACLs, Consul, Dapr, and core services).

```bash
# Prerequisites (WSL2 Ubuntu): Go 1.27.4+, Docker Desktop with Kubernetes enabled, kubectl

# 1. Switch kubectl context to local cluster
kubectl config use-context docker-desktop

# 2. Build local images & start the stack
bash /mnt/d/microservices/local-k8s/scripts/build-images.sh
bash /mnt/d/microservices/local-k8s/scripts/up.sh

# 3. Check cluster status & endpoints
bash /mnt/d/microservices/local-k8s/scripts/status.sh
#   Customer site:   http://localhost:3000
#   Admin dashboard: http://localhost:3001
#   API Gateway:     http://localhost:8080 (local-k8s) / http://localhost:80 (ingress)
```

```bash
# Per-service development
cd <service-name>
make build          # Build service
make run            # Run with hot reload
make test           # Run tests
make api            # Generate proto code
```

---

## 📚 Documentation

| Section | Contents |
|---------|----------|
| [**Service Index**](SERVICE_INDEX.md) | All 23 services (21 Go + 2 frontends) — ports, domains, versions, architecture patterns |
| [**Codebase Index**](CODEBASE_INDEX.md) | All workspace repositories, entrypoints, and architectural patterns |
| [**Agent Skills Index**](MICROSERVICES_AGENT_SKILLS_INDEX.md) | Vendored pack (`v5.11.0`, 193 skills) / Global pack (`v5.11.1`, 195 skills) + `.agent/` workspace skills |
| [**Architecture**](01-architecture/) | System design, event flows, data architecture |
| [**Business Domains**](02-business-domains/) | DDD bounded contexts and domain models |
| [**Service Docs**](03-services/) | Per-service implementation details |
| [**API Specs**](04-apis/) | OpenAPI specs, gRPC protos, event schemas |
| [**Workflows**](05-workflows/) | Order flow, payment flow, fulfillment flow |
| [**Operations**](06-operations/) | Deployment, monitoring, incident response |
| [**Dev Standards**](07-development/) | Coding standards, review process, commit conventions |
| [**ADRs**](08-architecture-decisions/) | Architecture Decision Records (24 ADRs) |
| [**Migration Guides**](09-migration-guides/) | Magento migration, consolidation guide |
| [**Appendix**](10-appendix/) | Checklists, service reviews, reference flows |

---

## 🏗️ Key Architecture Patterns

| Pattern | Purpose | Used By |
|---------|---------|---------|
| **Transactional Outbox** | Reliable event publishing (DB + event in single transaction) | 17/21 Go services (SQL table) |
| **Event Idempotency** | Deduplicate events with `event_idempotency` / `processed_events` table | 10/21 Go services (SQL table) |
| **Dead Letter Queue** | Failed event processing → DLQ for manual review | 3/21 SQL DLQ tables (`analytics`, `review`, `notification`) + 2 `failed_events` (`order`, `search`) |
| **Circuit Breaker** | Prevent cascade failures on downstream service outages | Analytics (PG writes), Gateway |
| **Saga / Compensation** | Distributed transactions with rollback on failure | Checkout → Order → Payment → Warehouse |
| **CQRS** | Separate read/write paths for performance | Search (read-optimized Elasticsearch) |

---

*Last Updated: 2027-01-02 · Platform Team*
