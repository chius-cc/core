# KubeOrch Core

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![CNCF Aspiring](https://img.shields.io/badge/CNCF-Aspiring-blue.svg)](https://www.cncf.io/projects/)

Backend API server for KubeOrch — a canvas-first workspace for designing, validating, and operating applications on Kubernetes.

## What is KubeOrch Core?

KubeOrch Core is the Go backend that powers the KubeOrch platform:

- **Workspaces & Delivery Model** — Workspace-scoped tenancy, roles, environments, applications, artifacts, releases, plans/approvals, and audit events
- **Built-in Template Library** — 12 Kubernetes resource templates (`configmap`, `cronjob`, `daemonset`, `deployment`, `hpa`, `ingress`, `job`, `networkpolicy`, `persistentvolumeclaim`, `secret`, `service`, `statefulset`)
- **Kubernetes Integration** — Cluster management, resource syncing, direct cluster connections, and agent-based cluster observation
- **CRD Extension Plugins** — Enable optional Kubernetes extension plugins (such as Istio and KubeVirt)
- **Imports & Container Builds** — Docker Compose / repository import analysis and container image builds
- **Real-time Updates** — Server-Sent Events (SSE) for workflow status, pod logs, alerts, and builds; WebSocket for interactive pod terminal sessions
- **Authentication** — Built-in email/password auth with JWT, optional OIDC/OAuth2 providers, and scoped API tokens
- **Deployment Modes** — Supports `community` (default) and `hosted` modes via `DEPLOYMENT_MODE`

## Tech Stack

- **Language**: Go 1.25.0+
- **Web Framework**: Gin
- **Database**: MongoDB
- **Kubernetes**: `k8s.io/client-go`
- **Container Build**: BuildKit / Docker
- **Real-time**: SSE + WebSocket
- **Metrics**: Prometheus (`/metrics`)

## Quick Start

### Prerequisites

- Go **1.25.0+**
- MongoDB (running locally or via Docker)

### Run Locally

1. **Clone the repository**

```bash
git clone https://github.com/KubeOrch/core.git
cd core
```

2. **Start MongoDB** (for example, with Docker):

```bash
docker run -d --name kubeorch-mongo -p 27017:27017 mongo:8.0
```

3. **Create a configuration file**

```bash
cp config.yaml.example config.yaml
```

Update `config.yaml` for your local environment:
- Set `MONGO_URI` to `mongodb://localhost:27017/kubeorch` if your local MongoDB does not require authentication (or omit `MONGO_URI` to use that default).
- Set `JWT_SECRET` and `ENCRYPTION_KEY` to non-empty local values.

4. **Start the server**

```bash
make run
# or
go run .
```

The server starts on `http://localhost:3000`. You can verify it is running with:

```bash
curl http://localhost:3000/v1
curl http://localhost:3000/v1/ready
```

For full local development setup (including `orchcli`, Make targets, environment variables, and testing), see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Project Structure

```text
core/
├── cmd/                # Auxiliary binaries (e.g., agent-test-gateway)
├── database/           # MongoDB connection and index setup
├── docs/               # Development guide, architecture docs, and openapi.yaml
├── handlers/           # HTTP, SSE, and WebSocket handlers
├── middleware/         # Auth, CORS, rate limiting, metrics, and workspace guards
├── models/             # Domain and request/response models
├── pkg/                # Reusable packages (Kubernetes, templates, agent transport)
├── repositories/       # MongoDB data access layer
├── routes/             # Gin router and route registration
├── services/           # Business logic, watchers, builds, and integrations
├── templates/          # 12 built-in Kubernetes resource templates (templates/core/)
├── tests/              # Integration and end-to-end test helpers
├── tools/              # Developer tooling (OpenAPI contract validator)
├── utils/              # Configuration (Viper) and shared utilities
├── config.yaml.example # Example configuration file
├── Makefile            # Build, test, lint, and OpenAPI targets
└── main.go             # Server entry point
```

## API Overview

The complete Platform API specification is defined in [docs/openapi.yaml](docs/openapi.yaml) and served by a running instance at `GET /v1/api-docs`.

### Health, Docs & Metrics
- `GET /v1` — Health / hello endpoint
- `GET /v1/ready` — Readiness probe (MongoDB and store readiness)
- `GET /v1/api-docs` — OpenAPI 3.0 specification (`docs/openapi.yaml`)
- `GET /metrics` — Prometheus metrics

### Authentication
- `POST /v1/api/auth/register` — Register a user (first registered user becomes admin)
- `POST /v1/api/auth/login` — Authenticate and receive a JWT
- `POST /v1/api/auth/refresh` — Refresh an access token
- `GET /v1/api/auth/methods` — Discover enabled authentication methods

### Workspaces & Platform API
- `GET /v1/api/workspaces` / `POST /v1/api/workspaces` — List or create workspaces
- `GET /v1/api/workspaces/:workspaceId/environments` — List workspace environments
- `GET /v1/api/workspaces/:workspaceId/applications` — List workspace applications
- `GET /v1/api/workspaces/:workspaceId/templates` — List available templates in a workspace
- `GET /v1/api/workspaces/:workspaceId/extensions` — List CRD extensions in a workspace
- `GET /v1/api/workspaces/:workspaceId/workflow-definitions` — List workspace workflow definitions

### Community Workflows, Clusters & Resources
- `GET /v1/api/templates` — List built-in Kubernetes resource templates
- `POST /v1/api/workflows` / `POST /v1/api/workflows/:id/run` — Create and execute workflows
- `GET /v1/api/clusters` / `POST /v1/api/clusters` — Manage Kubernetes clusters
- `GET /v1/api/resources/:id/logs/stream` — Stream pod logs over SSE
- `GET /v1/api/resources/:id/exec/terminal` — Interactive pod terminal over WebSocket
- `GET /v1/api/plugins` — List CRD extension plugins

## Contributing

We welcome contributions! See the [contributing guide](https://github.com/KubeOrch/.github/blob/main/CONTRIBUTING.md) and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

Core container release platforms, immutable digest verification, and attestation checks are documented in [docs/RELEASE.md](docs/RELEASE.md).

## License

Apache License 2.0 — see the [LICENSE](LICENSE) file for details.
