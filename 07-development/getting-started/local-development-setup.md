# Local Development Setup

**Purpose**: Complete guide to set up local development environment  
**Audience**: New developers, developers setting up new machines  
**Prerequisites**: Git, Docker Desktop, basic command line knowledge  

---

## 🚀 Quick Start

### System Requirements
- **OS**: macOS 10.15+, Ubuntu 20.04+, or Windows 10+ with WSL2
- **RAM**: 16GB+ recommended (8GB minimum)
- **Storage**: 20GB+ free disk space
- **CPU**: 4+ cores recommended

### One-Command Setup
```bash
# Clone and setup everything
git clone https://gitlab.com/ta-microservices/microservices.git
cd microservices
chmod +x scripts/setup-dev.sh
./scripts/setup-dev.sh
```

---

## 📋 Detailed Setup Steps

### 1. Install Required Tools

#### Go Development Environment
```bash
# Install Go 1.27.4
# macOS
brew install go@1.25

# Ubuntu
wget https://go.dev/dl/go1.25.3.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.25.3.linux-amd64.tar.gz

# Add to ~/.bashrc or ~/.zshrc
export PATH=$PATH:/usr/local/go/bin
export GOPATH=$HOME/go
export GOBIN=$GOPATH/bin
```

#### Docker and Docker Compose
```bash
# macOS
brew install --cask docker

# Ubuntu
sudo apt update
sudo apt install docker.io docker-compose
sudo usermod -aG docker $USER

# Windows
# Install Docker Desktop from https://docker.com/products/docker-desktop
```

#### Development Tools
```bash
# Essential Go tools
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
go install github.com/air-verse/air@latest
go install github.com/swaggo/swag/cmd/swag@latest

# Node.js (for frontend)
# macOS
brew install node

# Ubuntu
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 2. Clone and Configure Repository

```bash
# Clone the repository
git clone https://gitlab.com/ta-microservices/microservices.git
cd microservices

# Configure Git (if not already configured)
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"

# Create development environment file
cp .env.example .env.local
```

### 3. Start Development Infrastructure

```bash
# Start shared services (databases, Redis, etc.)
docker-compose up -d

# Wait for services to be ready (2-3 minutes)
docker-compose ps

# Initialize databases
./scripts/init-databases.sh
```

### 4. Start Development Services

```bash
# Using Tilt for hot reload (recommended)
cd k8s-local
tilt up

# Or start services manually
./scripts/start-dev-services.sh
```

---

## 🔧 Development Environment Configuration

### Environment Variables (.env.local)
```bash
# Database Configuration
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=ecommerce_user
POSTGRES_PASSWORD=ecommerce_pass
POSTGRES_DB=ecommerce_db

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# Service Ports
AUTH_SERVICE_PORT=8001
USER_SERVICE_PORT=8002
GATEWAY_PORT=8000

# Development Settings
LOG_LEVEL=debug
ENVIRONMENT=development
ENABLE_HOT_RELOAD=true
```

### IDE Configuration

#### VS Code Setup
1. Install extensions:
   - Go (golang.go)
   - Docker (ms-azuretools.vscode-docker)
   - YAML (redhat.vscode-yaml)
   - GitLens (eamodio.gitlens)

2. Configure settings (`.vscode/settings.json`):
```json
{
  "go.useLanguageServer": true,
  "go.formatTool": "goimports",
  "go.lintTool": "golangci-lint",
  "go.testFlags": ["-v"],
  "files.exclude": {
    "**/vendor": true,
    "**/bin": true
  }
}
```

#### GoLand Setup
1. Configure Go SDK to point to Go 1.27.4
2. Enable Go Modules integration
3. Configure file watchers for hot reload
4. Set up Docker integration

---

## 🏃‍♂️ Running Services

### Option 1: Using Tilt (Recommended)
```bash
cd k8s-local
tilt up
# Open http://localhost:10350 to see Tilt UI
```

### Option 2: Manual Service Startup
```bash
# Start core services
./scripts/start-core-services.sh

# Start individual services
cd auth
go run cmd/auth/main.go -conf configs/config.yaml

# Or use Air for hot reload
cd auth
air -c .air.toml
```

### Option 3: Docker Compose Development
```bash
# Start all services with Docker Compose
docker-compose -f docker-compose.dev.yml up

# Start specific service
docker-compose -f docker-compose.dev.yml up auth
```

---

## 🧪 Testing Your Setup

### Health Check
```bash
# Check all services are running
curl http://localhost:8000/healthz

# Check individual services
curl http://localhost:8001/healthz  # Auth Service
curl http://localhost:8002/healthz  # User Service
```

### Run Basic Tests
```bash
# Run tests for a specific service
cd auth
go test ./...

# Run all tests
./scripts/run-tests.sh
```

### Verify Database Connections
```bash
# Connect to PostgreSQL
docker exec -it source_postgres psql -U ecommerce_user -d ecommerce_db

# Connect to Redis
docker exec -it source_redis redis-cli
```

---

## 🔍 Common Issues & Solutions

### 1. Port Conflicts (Common with `make up-infra`)
When running `docker-compose up -d` or `make up-infra`, you might hit port conflicts for Postgres (`5432`) or Redis (`6379`).
```bash
# Check what process is using the port
lsof -i :5432
lsof -i :8000

# Kill processes using ports (if safe to do so)
kill -9 <PID>
```

### 2. Dapr Sidecar Issues
If services cannot communicate, the Dapr sidecar might have crashed or failed to init.
```bash
# Check Dapr logs locally
dapr logs --app-id {service_name}

# Restart Dapr locally
make run-dapr

# Ensure Dapr placement service is running via Docker
docker ps | grep dapr
```

### 3. Database Initialization Errors
If services panic on startup with "connection refused" or "relation does not exist":
```bash
# Ensure infrastructure is fully up
docker-compose ps

# Run the initialization scripts
./scripts/init-databases.sh

# Run Goose migrations manually for the failing service
cd {service}
go run cmd/migrate/main.go up
```

### 4. Docker / k3d Issues
```bash
# Reset Docker environment
docker system prune -a
docker-compose down -v
docker-compose up -d

# Re-create k3d cluster
k3d cluster delete dev-cluster
k3d cluster create dev-cluster --port "8080:80@loadbalancer"
```

### 5. Go Module & Permission Issues
```bash
# Clean module cache if packages fail to download
go clean -modcache
go mod download
go mod tidy

# Fix file permissions (Linux)
sudo chown -R $USER:$USER .
chmod +x scripts/*.sh
```

---

## 📚 Development Workflow

### Making Changes
1. **Edit Code**: Make changes to service files
2. **Hot Reload**: Tilt/Air automatically restarts services
3. **Test**: Run tests to verify changes
4. **Commit**: Commit changes with proper messages
5. **Push**: Push to feature branch for review

### Debugging
```bash
# Use Go debugger
dlv debug ./cmd/auth/main.go

# Or add debug flags
go run -tags=debug ./cmd/auth/main.go -conf configs/config.yaml

# Check logs
docker-compose logs -f auth
tilt logs auth
```

### Database Development
```bash
# Run migrations
cd auth
go run cmd/migrate/main.go up

# Create new migration
go run cmd/migrate/main.go create add_user_field

# Rollback migration
go run cmd/migrate/main.go down
```

---

## ☸️ Local Kubernetes Stack (`docker-desktop`)

The workspace provides a self-contained **Slice 3** stack under `local-k8s/` targeting Docker Desktop Kubernetes (`--context docker-desktop`), strictly isolated from `homelab-k3s`, `k3d-microservices`, and `gitops/` manifests. It deploys PostgreSQL 16 (12 service DBs), PgBouncer (`default_pool_size=8`, `min_pool_size=2`, `max_db_connections=120`), 3-tier Redis 7.4.1 (`redis-cache`, `redis-state`, `redis-pubsub`, DB `0` only, ACL per service), Consul, **3× HA Dapr scheduler** (all 5 `dapr-system` workloads bounded), **`metrics-server`**, **14 apps** (`user`, `auth`, `customer`, `catalog`, `pricing`, `warehouse`, `promotion`, `shipping`, `payment`, `order`, `checkout`, `gateway`, `frontend`, `admin`), and **11 workers** (`auth`, `catalog`, `checkout`, `customer`, `order`, `payment`, `pricing`, `promotion`, `shipping`, `user`, `warehouse`). Memory limits are right-sized to **`13,140 Mi` (`82.7%` of `15,894 Mi`)**. See `docs/01-architecture/data-architecture.md` for the Redis topology and key prefix rules.

```bash
# 1. Generate local secrets from .env.local.example (no static creds committed)
bash ./local-k8s/scripts/generate-secrets.sh

# 2. Build all 14 local images
bash ./local-k8s/scripts/build-images.sh

# 3. Deploy infrastructure, run Goose migrations, and start all services
bash ./local-k8s/scripts/up.sh

# 4. Sync gateway-configmap.yaml from gateway/configs/gateway.yaml when routes change
bash ./local-k8s/scripts/sync-gateway-configmap.sh

# 5. Inspect pod/node status; verify health, Redis tiers, and Dapr DLQ (--read-only skips mutating probes)
bash ./local-k8s/scripts/status.sh
bash ./local-k8s/scripts/verify.sh --read-only

# 6. Run idempotent end-to-end seed, Gateway write/read, async outbox and Redis audit
bash ./local-k8s/scripts/e2e-seed-test.sh

# 7. Tear down local namespaces cleanly
bash ./local-k8s/scripts/down.sh
```

**Local Endpoints:**
- **API Gateway**: `http://localhost:8080` (`/health`, `/api/services/health`)
- **Frontend Storefront**: `http://localhost:3000` (`/health`)
- **Admin Panel**: `http://localhost:3001` (`/health`)

---

## 🎯 Next Steps

1. **Explore Services**: Browse through different service directories
2. **Read Architecture**: Review `docs/01-architecture/`
3. **Study Standards**: Read `docs/07-development/standards/`
4. **Make First Change**: Try making a small change and testing
5. **Join Team**: Set up code review and collaboration tools

---

## 📞 Getting Help

### Documentation
- **Architecture**: `docs/01-architecture/README.md`
- **Services**: `docs/03-services/README.md`
- **Standards**: `docs/07-development/standards/`

### Team Support
- **Slack**: #development-help
- **Issues**: Create GitLab issue for bugs
- **Code Review**: Request review in GitLab MR

### Troubleshooting Resources
- **Common Issues**: `docs/10-appendix/troubleshooting/`
- **FAQ**: `docs/10-appendix/faq/`
- **Logs**: Check service logs for errors

---

**Last Updated**: 2027-01-02  
**Review Cycle**: Monthly or when tools change  
**Maintained By**: Platform Engineering Team
