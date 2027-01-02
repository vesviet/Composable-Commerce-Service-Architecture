# SRE Runbooks Index

> **Quick reference guide for service-specific SRE runbooks.** For canonical service maturity, versions, and ports, always defer to [SERVICE_INDEX.md](../../../SERVICE_INDEX.md) and [PORT_ALLOCATION_STANDARD.md](../../../../gitops/docs/PORT_ALLOCATION_STANDARD.md).

**Last Updated**: 2027-01-02  
**Owner**: Platform & SRE Team  
**Total Runbook Files**: 17 (`16` service runbooks + `1` search event-processing runbook)

---

## Runbooks by Service

### Core Infrastructure & Platform

| Service | HTTP / gRPC | Health Check | Runbook |
|---|---|---|---|
| **Gateway** | `80` / `—` (HTTP-only) | `GET /health` | [gateway-runbook.md](./gateway-runbook.md) — routing, JWT validation, upstream circuit breakers |
| **Search** | `8017` / `9017` | `GET /health` | [search-service-runbook.md](./search-service-runbook.md) — Elasticsearch cluster, indexing, queries |
| **Search (Events)** | `8017` / `9017` | `GET /health` | [search-event-processing-runbook.md](./search-event-processing-runbook.md) — sync & DLQ reprocessing |

### Commerce Flow

| Service | HTTP / gRPC | Health Check | Runbook |
|---|---|---|---|
| **Order** | `8004` / `9004` | `GET /health` | [order-service-runbook.md](./order-service-runbook.md) — 14-state lifecycle, cancel, capture retry |
| **Payment** | `8005` / `9005` | `GET /api/v1/payments/health` | [payment-service-runbook.md](./payment-service-runbook.md) — gateways, webhooks, refunds, tokenization |

### Product & Pricing

| Service | HTTP / gRPC | Health Check | Runbook |
|---|---|---|---|
| **Catalog** | `8015` / `9015` | `GET /api/v1/catalog/health` | [catalog-service-runbook.md](./catalog-service-runbook.md) — products, EAV, stock/price sync |
| **Pricing** | `8002` / `9002` | `GET /health` | [pricing-service-runbook.md](./pricing-service-runbook.md) — price rules, tax, cache hit rate |
| **Promotion** | `8011` / `9011` | `GET /health` | [promotion-service-runbook.md](./promotion-service-runbook.md) — campaigns, coupons, order reversals |

### Inventory, Fulfillment & Logistics

| Service | HTTP / gRPC | Health Check | Runbook |
|---|---|---|---|
| **Warehouse** | `8006` / `9006` | `GET /health` | [warehouse-service-runbook.md](./warehouse-service-runbook.md) — stock, reservations, WMS |
| **Fulfillment** | `8008` / `9008` | `GET /health` | [fulfillment-service-runbook.md](./fulfillment-service-runbook.md) — picklist, packing, SLA checks |
| **Shipping** | `8012` / `9012` | `GET /health` | [shipping-service-runbook.md](./shipping-service-runbook.md) — GHN, Grab, tracking webhooks |

### Identity & Customer

| Service | HTTP / gRPC | Health Check | Runbook |
|---|---|---|---|
| **Auth** | `8000` / `9000` | `GET /health` | [auth-service-runbook.md](./auth-service-runbook.md) — JWT (HS256), sessions, OAuth2, MFA |
| **User** | `8001` / `9001` | `GET /health` | [user-service-runbook.md](./user-service-runbook.md) — admin users, RBAC, permissions |
| **Customer** | `8003` / `9003` | `GET /health` | [customer-service-runbook.md](./customer-service-runbook.md) — profiles, addresses, segments |

### Engagement & Operations

| Service | HTTP / gRPC | Health Check | Runbook |
|---|---|---|---|
| **Notification** | `8009` / `9009` | `GET /health` | [notification-service-runbook.md](./notification-service-runbook.md) — email, SMS, push, in-app |
| **Review** | `8016` / `9016` | `GET /health` | [review-service-runbook.md](./review-service-runbook.md) — reviews, ratings, rule-based moderation |
| **Loyalty Rewards** | `8014` / `9014` | `GET /health` | [loyalty-rewards-service-runbook.md](./loyalty-rewards-service-runbook.md) — points, tiers, referrals |

### Go Services Pending Dedicated SRE Runbooks (5)

| Service | HTTP / gRPC | Notes |
|---|---|---|
| **Checkout** | `8010` / `9010` | Cart & checkout orchestration |
| **Return** | `8013` / `9013` | Returns, exchanges, refunds, restock |
| **Location** | `8007` / `9007` | VN location tree & address validation |
| **Common Ops** | `8018` / `9018` | Task orchestration, MinIO file ops |
| **Analytics** | `8019` / `9019` | Event-based BI & cohort metrics |

---

## Quick Troubleshooting Guide

### Service Won't Start
1. Check pod status: `kubectl get pods -n <service>-dev`
2. Check events/describe: `kubectl describe pod <pod> -n <service>-dev`
3. Check logs: `kubectl logs -f <pod> -n <service>-dev -c <service>`
4. Verify Dapr sidecar readiness and database/Redis connectivity
5. Verify Consul registration and port alignment against [SERVICE_INDEX.md](../../../SERVICE_INDEX.md)

### High Error Rate
1. Check recent errors: `kubectl logs deployment/<service> -n <service>-dev --since=5m | grep -i error`
2. Inspect PostgreSQL pool exhaustion and downstream gRPC timeouts
3. Check external provider health (payment gateways, carriers, email/SMS)
4. Inspect CPU/memory limits and restart counts

### Event Processing Issues
1. Check worker pod: `kubectl get pods -n <service>-dev -l app=<service>-worker`
2. Check Dapr sidecar logs (`-c daprd`) for subscription or port errors (`app-port: 5005`, `grpc`)
3. Check DLQ topic (`dlq.<service>.<topic>`) and `outbox_events` retry queue
4. Follow [DLQ Replay Runbook](../../../10-appendix/runbooks/dlq-replay-runbook.md)

---

## Common Kubernetes & ArgoCD Recovery Commands

```bash
# Rolling restart (replace <ns> with <service>-dev or production namespace)
kubectl rollout restart deployment/<service> -n <ns>
kubectl rollout status deployment/<service> -n <ns>

# Inspect ArgoCD sync state
argocd app list
argocd app get <service>-dev

# Verify Consul service health (port-forward Consul if running in-cluster)
kubectl port-forward -n infrastructure svc/consul-agent 8500:8500
curl http://localhost:8500/v1/catalog/services
```

---

## Escalation & Support

- **Primary Channel**: `#ops-critical-alerts` / `#platform-engineering`
- **Owner**: Platform & SRE Team
- **Database Issues**: Database Engineering (`#ops-general`)
- **Security Incidents**: Security Team (`#security-incidents`)

---

## Related Documentation

- [SERVICE_INDEX.md](../../../SERVICE_INDEX.md) — canonical ports, versions, and maturity tiers
- [API Contracts](../../../04-apis/openapi/) — OpenAPI specifications
- [Event Schemas](../../../04-apis/event-schemas/) — JSON Schema event definitions
- [GitOps Repository](../../../../gitops/README.md) — Kustomize overlays & ArgoCD bootstrap
- [Local Kubernetes Stack](../../../../local-k8s/README.md) — Docker Desktop dev stack
