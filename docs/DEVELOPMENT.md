# Development Guide

This guide covers setting up a local development environment for KubeOrch Core, configuring MongoDB and runtime settings, running tests and linters, and validating the OpenAPI contract.

## Prerequisites

- **Go 1.25.0+**
- **MongoDB** (via Docker, `orchcli`, or a local MongoDB installation)
- **Docker** (optional, for running MongoDB or building the Core container image)
- **golangci-lint** (optional, for running `make lint`)

## Quick Start

### Option 1: Standalone Local Setup (Core Only)

1. **Clone the repository**

```bash
git clone https://github.com/KubeOrch/core.git
cd core
```

2. **Start MongoDB**

```bash
docker run -d --name kubeorch-mongo -p 27017:27017 mongo:8.0
```

3. **Configure Core**

Copy `config.yaml.example` to `config.yaml`:

```bash
cp config.yaml.example config.yaml
```

For a local unauthenticated MongoDB container like the one above, set `MONGO_URI` in `config.yaml` to:

```yaml
MONGO_URI: "mongodb://localhost:27017/kubeorch"
```

Also replace the placeholder values for `JWT_SECRET` and `ENCRYPTION_KEY`. (Never commit `config.yaml`.)

4. **Run the server**

```bash
make run
# or
go run .
```

The server listens on `http://localhost:3000`. Verify that it is up:

```bash
curl http://localhost:3000/v1
curl http://localhost:3000/v1/ready
```

### Option 2: Full Stack with `orchcli`

If you are developing Core alongside the UI, you can use `orchcli` from [KubeOrch/cli](https://github.com/KubeOrch/cli) to manage MongoDB and repository setup.

Install `orchcli` (choose one):

```bash
# Native installer (macOS, Linux, WSL)
curl -sfL https://kubeorch.dev/install.sh | sh

# Or via npm
npm install -g @kubeorch/cli

# Or via Go
go install github.com/kubeorch/cli@latest
```

Initialize and start dependencies:

```bash
# Clone UI and Core (or pass --ui-path / --core-path to use existing checkouts)
orchcli init --fork-ui --fork-core

# Start MongoDB in Docker
orchcli start -d

# Check status, view logs, or stop services
orchcli status
orchcli logs -f
orchcli stop
```

Then run Core on the host:

```bash
cd core
cp config.yaml.example config.yaml
make run
```

## Available Make Commands

Run `make help` to see all targets defined in the `Makefile`:

### Development & Testing
- `make run` — Run the server locally (`go run .`)
- `make test` — Run all tests with race detection (`go test -v -race ./...`)
- `make test-coverage` — Run tests and generate `coverage.out` and `coverage.html`

### Code Quality & API Contract
- `make vet` — Run `go vet ./...`
- `make lint` — Run `golangci-lint run --timeout 5m`
- `make lint-fix` — Run `golangci-lint run --fix --timeout 5m`
- `make mod-tidy` — Run `go mod tidy`
- `make openapi-validate` — Validate `docs/openapi.yaml` against KubeOrch API conventions
- `make openapi-compat OPENAPI_BASE=origin/main` — Check for breaking OpenAPI changes against `OPENAPI_BASE`

### Build & Docker
- `make build` — Build the `./kubeorch-core` binary
- `make docker-build` — Build the `kubeorch/core:latest` Docker image
- `make docker-run` — Run the Docker container on port 3000 with `--env-file .env`
- `make clean` — Remove `kubeorch-core`, `coverage.out`, and `coverage.html`

## Project Structure

```text
core/
├── cmd/                # Auxiliary binaries (e.g., agent-test-gateway)
├── database/           # MongoDB connection and index initialization
├── docs/               # Documentation and OpenAPI specification (openapi.yaml)
├── handlers/           # HTTP, SSE, and WebSocket request handlers
├── middleware/         # Auth, CORS, rate limiting, metrics, and workspace guards
├── models/             # Data models and schemas
├── pkg/                # Reusable packages (Kubernetes client, templates, agent transport)
├── repositories/       # MongoDB repositories
├── routes/             # Gin router and route definitions
├── services/           # Business logic, watchers, builds, and integrations
├── templates/          # 12 built-in Kubernetes resource templates (templates/core/)
├── tests/              # Integration and end-to-end test helpers
├── tools/              # Developer tools (OpenAPI validator)
├── utils/              # Configuration loading (utils/config) and helpers
├── config.yaml.example # Example configuration file
├── Makefile            # Build, test, lint, and OpenAPI targets
├── go.mod              # Go module definition (Go 1.25.0)
└── main.go             # Application entry point
```

## Configuration & Environment Variables

Configuration is loaded by `utils/config` via Viper from `config.yaml` in the repository root and/or environment variables prefixed with `KUBEORCH_`. Environment variables override values from `config.yaml`.

See [`config.yaml.example`](../config.yaml.example) for the complete reference, including optional OIDC/OAuth2 provider settings.

| Key (`config.yaml`) | Env Variable | Default | Description |
| --- | --- | --- | --- |
| `PORT` | `KUBEORCH_PORT` | `3000` | HTTP server port |
| `GIN_MODE` | `KUBEORCH_GIN_MODE` | `debug` | Gin mode (`debug`, `release`, `test`) |
| `LOG_LEVEL` | `KUBEORCH_LOG_LEVEL` | `info` | Logrus log level (`debug`, `info`, `warn`, `error`) |
| `MONGO_URI` | `KUBEORCH_MONGO_URI` | `mongodb://localhost:27017/kubeorch` | MongoDB connection URI |
| `JWT_SECRET` | `KUBEORCH_JWT_SECRET` | *(empty)* | Secret used to sign and verify JWTs |
| `ENCRYPTION_KEY` | `KUBEORCH_ENCRYPTION_KEY` | *(empty)* | Key used to encrypt stored credentials |
| `DEPLOYMENT_MODE` | `KUBEORCH_DEPLOYMENT_MODE` | `community` | `community` or `hosted` (requires restart to change) |
| `CORS_ALLOWED_ORIGINS` | `KUBEORCH_CORS_ALLOWED_ORIGINS` | `http://localhost:3001` | Comma-separated allowed CORS origins |
| `BASE_URL` | `KUBEORCH_BASE_URL` | *(empty)* | External backend URL (used for OAuth callbacks) |
| `FRONTEND_URL` | `KUBEORCH_FRONTEND_URL` | *(empty)* | Frontend URL (used for OAuth redirects) |
| `INVITE_CODE` | `KUBEORCH_INVITE_CODE` | *(empty)* | Optional signup invite code |
| `REGENERATE_INVITE_AFTER_SIGNUP` | `KUBEORCH_REGENERATE_INVITE_AFTER_SIGNUP` | `false` (`true` in example) | Rotate invite code after each signup |
| `CLUSTER_LOG_TTL_HOURS` | `KUBEORCH_CLUSTER_LOG_TTL_HOURS` | `24` | Retention window for cluster logs |
| `TOKEN_REFRESH_MAX_AGE_DAYS` | `KUBEORCH_TOKEN_REFRESH_MAX_AGE_DAYS` | `7` | Max age for token refresh |
| `TEMPLATES_DIR` | `KUBEORCH_TEMPLATES_DIR` | `./templates` | Path to built-in Kubernetes templates |

`config.yaml` is watched for changes while running, except `DEPLOYMENT_MODE`, which requires a server restart.

## Database Setup

Core uses **MongoDB** (`database/mongodb.go`). There are no separate SQL migration scripts or migration flags — required collections and indexes are created automatically on startup when the server connects to MongoDB.

The first user registered via `POST /v1/api/auth/register` is automatically granted the admin role.

## Testing

```bash
# Run all unit tests with race detection
make test

# Run tests and generate an HTML coverage report
make test-coverage

# Run tests for a specific package
go test -v ./handlers/...
```

MongoDB-backed acceptance tests are gated on `*_TEST_MONGO_URI` environment variables (see `.github/workflows/go-ci.yaml`) and are skipped automatically when those variables are unset.

## Platform API Contract

[`openapi.yaml`](openapi.yaml) is the source of truth for public Platform API behavior. Read [`API_CONVENTIONS.md`](API_CONVENTIONS.md) before adding or modifying an endpoint. Pull requests run `make openapi-validate` and reject breaking Beta changes relative to the target branch (`make openapi-compat`).

## Docker Development

To build and run Core in a container:

```bash
# Build the image
make docker-build

# Run the container (requires a .env file with KUBEORCH_* variables)
make docker-run
```

## Need Help?

- Run `make help` for available Make targets
- Run `orchcli --help` for CLI commands
- See the [KubeOrch contributing guide](https://github.com/KubeOrch/.github/blob/main/CONTRIBUTING.md)
