# ADR-018: Local Development Environment

**Date:** 2026-02-03 (Updated: 2027-01-02)  
**Status:** Accepted (Supersedes Docker Compose + Tilt baseline)  
**Deciders:** Development Team, Platform Team, DevOps Team

## Context

With 21+ microservices, developers need an efficient local development setup that:
- Provides production-like environment
- Supports hot reload and fast iteration
- Works across different developer machines
- Integrates with existing tooling and workflows
- Minimizes resource usage and setup complexity
- Enables debugging and troubleshooting

We evaluated several local development approaches:
- **Docker Compose + Tilt**: Containerized with hot reload
- **Local Binaries**: Native Go execution with local databases
- **K3d + Skaffold**: Local Kubernetes cluster
- **VM-based Development**: Full virtualized environment

## Decision

We use a self-contained **Docker Desktop Kubernetes (`local-k8s/`)** deployment for local development of the full platform stack (replacing the earlier Docker Compose + Tilt workflow), strictly isolated from `gitops/`, `homelab-k3s`, and `k3d-microservices`.

### Development Architecture:
1. **Docker Desktop Kubernetes (`--context docker-desktop`)**: Local cluster running **`68/68` pods Ready** (`21` Go microservices + `MinIO` + `Elasticsearch 8.17.2` + infrastructure + `3× HA` Dapr scheduler + `metrics-server`), steady node RSS **`9,417 Mi` (`~9.4 GiB`, `59%` of `~15.9 GiB`)**, `0` restarts, `0` `OOMKilling` events, and `8/8` `hostpath` PVCs `Bound`.
2. **Database & Pooling**: PostgreSQL 16 (`max_connections=200`, 21 service DBs including `return_db`, `fulfillment_db`, `location_db`, `notification_db`, `review_db`, `loyalty_db`, `operations_db`, `analytics_db`, `search_db`) + PgBouncer (`default_pool_size=4`, `reserve_pool_size=1`, `min_pool_size=1`, `max_db_connections=160`).
3. **3-Tier Redis 7.4.1**: `redis-cache` (ephemeral), `redis-state` (`1Gi` `hostpath` PVC, `strategy: Recreate`), `redis-pubsub` (`1Gi` `hostpath` PVC, `strategy: Recreate`) — DB `0` only, per-service ACLs.
4. **Object Storage & Search**: `MinIO` (`cgr.dev/chainguard/minio:latest`, `1Gi` `hostpath` PVC, `operations-exports` bucket auto-created, `minio-credentials` `secretKeyRef`); single-node `Elasticsearch 8.17.2` (`ES_JAVA_OPTS="-Xms512m -Xmx512m"`, `xpack.security.enabled=false`, `2Gi` `hostpath` PVC, `6/6` primary shards). Option C fallback sets `ENABLE_ELASTICSEARCH=false` in `local-k8s/apps/search.yaml`.
5. **Service Discovery & PubSub**: Consul dev agent + Dapr control plane (**3× HA scheduler**, bounded CPU/memory limits, 34 Dapr components across 21 namespaces, **81 Dapr subscriptions** using canonical `dlq.<svc>.<topic>` naming).
6. **Local Scripts**: `up.sh`, `down.sh`, `status.sh`, `verify.sh --read-only`, `sync-gateway-configmap.sh`, `generate-secrets.sh`, `deploy-infra.sh`, `build-images.sh`, `check-fitness.sh`, `e2e-seed-test.sh`, and `port-forward.sh`.
7. **Version Control**: `local-k8s/` uses local `git init` (uncommitted); static credentials are externalized via `.env.local.example` and `generate-secrets.sh`.

### Infrastructure Components:
```text
infrastructure & dapr-system namespaces:
- postgresql (PostgreSQL 16, max_connections=200, hostpath PVC)
- pgbouncer (default_pool_size=4, reserve_pool_size=1, min_pool_size=1, max_db_connections=160)
- redis-cache / redis-state (1Gi PVC) / redis-pubsub (1Gi PVC) (Redis 7.4.1, DB 0 + ACLs)
- minio (cgr.dev/chainguard/minio:latest, 1Gi PVC, operations-exports bucket)
- elasticsearch (8.17.2, -Xms512m -Xmx512m, xpack.security.enabled=false, 2Gi PVC)
- consul-agent (service discovery :8500)
- dapr-system (3× HA dapr-scheduler-server, 81 dlq.<svc>.<topic> subscriptions)
- metrics-server (--kubelet-insecure-tls)
```

### Local Workflow:
1. Generate local secrets via `bash local-k8s/scripts/generate-secrets.sh`
2. Build local images via `bash local-k8s/scripts/build-images.sh`
3. Start infra, run migrations, and deploy Slice 3 via `bash local-k8s/scripts/up.sh`
4. Keep gateway routes synced from `gateway/configs/gateway.yaml` via `bash local-k8s/scripts/sync-gateway-configmap.sh`
5. Verify health with `bash local-k8s/scripts/verify.sh --read-only` (or full mutating mode + `e2e-seed-test.sh`)

### Developer Experience:
- **Fast Startup**: Services start in seconds, not minutes
- **Live Updates**: See changes immediately without manual restarts
- **Consistent Environment**: Same as production infrastructure
- **Easy Debugging**: Native Go debugging with breakpoints
- **Resource Efficiency**: Only run needed services
- **IDE Integration**: Works with VS Code, GoLand, etc.

### Configuration Management:
- **Environment Variables**: Local development configuration
- **Volume Mounts**: Live code mounting for hot reload
- **Port Mapping**: Consistent port assignments
- **Network Configuration**: Service communication setup

## Consequences

### Positive:
- ✅ **Productivity**: Fast iteration with hot reload
- ✅ **Consistency**: Production-like environment locally
- ✅ **Resource Efficiency**: Only run necessary services
- ✅ **Easy Setup**: Simple `tilt up` to start development
- ✅ **Debugging**: Native Go debugging capabilities
- ✅ **Team Consistency**: Same setup across all developers

### Negative:
- ⚠️ **Resource Usage**: Docker containers consume memory/CPU
- ⚠️ **Complexity**: Tilt learning curve and configuration
- ⚠️ **Performance**: Slower than native binary execution
- ⚠️ **Dependencies**: Docker and Tilt required

### Risks:
- **Resource Constraints**: Developer machines may lack resources
- **Tilt Configuration**: Complex Tiltfile maintenance
- **Environment Drift**: Local environment diverging from production
- **Performance Issues**: Slow hot reload affecting productivity

## Alternatives Considered

### 1. Local Binaries Only
- **Rejected**: Complex setup, inconsistent environments
- **Pros**: Fastest execution, no container overhead
- **Cons**: Complex setup, environment inconsistency

### 2. Full Kubernetes (k3d)
- **Rejected**: Too heavy for local development
- **Pros**: Production-like environment
- **Cons**: Resource intensive, slow startup

### 3. Docker Compose Only
- **Rejected**: No hot reload, manual service management
- **Pros**: Simple, containerized environment
- **Cons**: No hot reload, manual service restarts

### 4. VM-based Development
- **Rejected**: Heavy, slow, resource intensive
- **Pros**: Isolated environment
- **Cons**: Very heavy, slow, poor developer experience

## Implementation Guidelines

- Provide comprehensive setup documentation
- Use consistent port assignments across services
- Implement proper health checks in Tilt configuration
- Optimize Docker images for fast builds
- Provide debugging configurations for popular IDEs
- Monitor resource usage and provide optimization guidelines
- Regularly update Tilt configuration and dependencies
- Provide troubleshooting guides for common issues

## References

- [Tilt Documentation](https://tilt.dev/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Local Development Best Practices](https://microservices.io/patterns/local-development/)
- [Go Hot Reload Techniques](https://github.com/cosmtrek/air)
