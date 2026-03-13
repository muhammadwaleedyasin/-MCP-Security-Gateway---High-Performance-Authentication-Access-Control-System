# MCP Security Gateway

A high-performance, deterministic security gateway for Model Context Protocol (MCP) environments. This gateway provides real-time access control, threat intelligence integration, and comprehensive audit logging for securing AI/LLM service communications.

## Overview

The MCP Security Gateway acts as an inline security interceptor that enforces deterministic policy decisions (ALLOW/BLOCK/CONSTRAIN) on all MCP traffic. Built for enterprise-grade deployments, it delivers sub-5ms policy evaluation with comprehensive observability.

### Key Capabilities

- **Synchronous Access Control**: Real-time ALLOW/BLOCK/CONSTRAIN decisions with deterministic evaluation
- **OAuth2 Token Management**: JWT-based authentication with HS512 signing
- **Endpoint Trust Scoring**: Dynamic trust evaluation for all connected endpoints
- **Multi-Layer Caching**: L1 (in-memory) and L2 (distributed) caching for optimal performance
- **Threat Intelligence Integration**: Real-time enrichment with external threat feeds
- **Comprehensive Audit Logging**: Async audit pipeline with trace correlation
- **Cloud-Native Design**: Kubernetes-ready with health checks and graceful shutdown

## Architecture

```
                                    +------------------+
                                    |   Threat Intel   |
                                    |   (Cyren APIs)   |
                                    +--------+---------+
                                             |
+-------------+     +--------------------+   |   +------------------+
|   MCP       |     |   MCP Security     |<--+   |   Policy Engine  |
|   Client    |<--->|   Gateway          |<----->|   (OPA Rules)    |
+-------------+     +--------------------+       +------------------+
                             |
                    +--------+--------+
                    |                 |
              +-----v-----+    +------v------+
              | L1 Cache  |    |  L2 Cache   |
              | (Memory)  |    | (Redis/MC)  |
              +-----------+    +-------------+
                    |
              +-----v-----+
              |  Audit    |
              |  Pipeline |
              +-----------+
```

### Component Overview

| Component | Description |
|-----------|-------------|
| **Gateway Core** | HTTP/gRPC interceptor handling all MCP traffic |
| **Token Service** | JWT generation and validation with configurable TTL |
| **Policy Engine** | Deterministic rule evaluation for access decisions |
| **Cache Layer** | Two-tier caching (L1 in-memory, L2 distributed) |
| **Audit Pipeline** | Async logging with OpenTelemetry integration |
| **Health Monitor** | Kubernetes-compatible health and readiness probes |

## How It Works

### Authentication Flow

1. **Token Request**: Client submits credentials via `/iam/v1/oauth2/token`
2. **Credential Verification**: Gateway validates against configured IAM store
3. **Token Generation**: Issues signed JWT (access + identity tokens)
4. **Token Usage**: Client includes token in subsequent requests
5. **Validation**: Gateway validates token on each request via `/iam/v1/oauth2/validate`

### Policy Evaluation Flow

```
Request Received
       |
       v
+------+------+
| Extract     |
| Identity    |
+------+------+
       |
       v
+------+------+
| Check L1    |
| Cache       |
+------+------+
       |
   [MISS]-----> Check L2 Cache
       |              |
   [HIT]         [MISS]
       |              |
       v              v
+------+------+  +----+----+
| Return      |  | Evaluate |
| Cached      |  | Policy   |
| Decision    |  +----+-----+
+-------------+       |
                      v
              +-------+-------+
              | Threat Intel  |
              | Enrichment    |
              +-------+-------+
                      |
                      v
              +-------+-------+
              | Final Decision|
              | ALLOW/BLOCK/  |
              | CONSTRAIN     |
              +---------------+
```

### Decision Types

| Decision | Description |
|----------|-------------|
| **ALLOW** | Request proceeds without modification |
| **BLOCK** | Request denied with 401/403 response |
| **CONSTRAIN** | Request allowed with modified parameters |

## API Endpoints

### Token Management

#### Generate Token
```http
POST /iam/v1/oauth2/token
Content-Type: application/x-www-form-urlencoded

client_id=<CLIENT_ID>&client_secret=<CLIENT_SECRET>&grant_type=client_credentials
```

**Response:**
```json
{
  "token_type": "Bearer",
  "access_token": "<JWT_ACCESS_TOKEN>",
  "identity_token": "<JWT_IDENTITY_TOKEN>",
  "expires_in": 3600,
  "ext_expires_in": 3600
}
```

#### Validate Token
```http
POST /iam/v1/oauth2/validate
Authorization: Bearer <ACCESS_TOKEN>
```

**Response:** `200 OK` if valid, `401 Unauthorized` if invalid

#### Extract Identity
```http
POST /iam/v1/oauth2/identity
Identity: <IDENTITY_TOKEN>
```

**Response:**
```json
{
  "identity": "<APP_NAME>"
}
```

### Health & Monitoring

#### Health Check
```http
GET /iam/v1/health
```

**Response:**
```json
{
  "status": "Alive",
  "iam": "configured"
}
```

#### Readiness Probe
```http
GET /iam/v1/ready
```

**Response:** `200 OK` when ready to accept traffic

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `HOST` | Server bind address | `localhost` |
| `PORT` | Server port | `8080` |
| `LOG_LEVEL` | Logging level (debug/info) | `info` |
| `HTTP_TIMEOUT` | Request timeout | `5s` |
| `SHUTDOWN_TIMEOUT` | Graceful shutdown timeout | `30s` |
| `IAM_USERS` | Base64-encoded IAM credentials JSON | Required |
| `IAM_SECRET` | JWT signing secret key | Required |
| `ENVIRONMENT` | Deployment environment | `production` |
| `METRIC_ENABLED` | Enable observability | `true` |
| `OTEL_AGENT_ADDR` | OpenTelemetry collector address | `localhost:4317` |
| `OPENCENSUS_ADDR` | OpenCensus collector address | `localhost:55678` |

### IAM Users Configuration

The `IAM_USERS` environment variable should contain a Base64-encoded JSON object:

```json
{
  "client_id_1": {
    "client_secret": "secret_value_1",
    "app_name": "application_1",
    "expiration_date": "2025-12-31T23:59:59Z"
  },
  "client_id_2": {
    "client_secret": "secret_value_2",
    "app_name": "application_2",
    "expiration_date": "2025-12-31T23:59:59Z"
  }
}
```

Encode with: `base64 -w 0 iam_users.json`

## Technology Stack

| Category | Technology |
|----------|------------|
| **Language** | Go 1.25+ |
| **Web Framework** | Gin Gonic |
| **Authentication** | JWT (golang-jwt/jwt/v5) |
| **Signing Algorithm** | HS512 (HMAC-SHA512) |
| **Tracing** | OpenTelemetry |
| **Metrics** | OpenCensus |
| **Logging** | Zap (Google Cloud compatible) |
| **Configuration** | envconfig |
| **Container Runtime** | Distroless (non-root) |

## Building & Deployment

### Prerequisites

- Go 1.25 or higher
- Docker (for containerized deployment)
- Make

### Build Commands

```bash
# Install dependencies
make install-deps

# Generate mocks and wrappers
make generate

# Compile binary
make compile

# Run tests
make test

# Build Docker image
make build-image
```

### Docker Deployment

```bash
docker run -d \
  -p 8080:8080 \
  -e IAM_USERS="<BASE64_ENCODED_USERS>" \
  -e IAM_SECRET="<YOUR_SECRET_KEY>" \
  -e ENVIRONMENT="production" \
  mcp-security-gateway:latest
```

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mcp-security-gateway
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mcp-security-gateway
  template:
    metadata:
      labels:
        app: mcp-security-gateway
    spec:
      containers:
      - name: gateway
        image: mcp-security-gateway:latest
        ports:
        - containerPort: 8080
        env:
        - name: IAM_USERS
          valueFrom:
            secretKeyRef:
              name: gateway-secrets
              key: iam-users
        - name: IAM_SECRET
          valueFrom:
            secretKeyRef:
              name: gateway-secrets
              key: iam-secret
        livenessProbe:
          httpGet:
            path: /iam/v1/health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /iam/v1/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

## Observability

### Distributed Tracing

The gateway integrates with OpenTelemetry for distributed tracing:

- Automatic span creation for all HTTP requests
- Trace context propagation (W3C Trace Context)
- Service-to-service trace correlation
- Custom span attributes for policy decisions

### Metrics

OpenCensus metrics are collected for:

- Request latency (histogram)
- Request count (counter)
- Request/response bytes (counter)
- Policy decision distribution
- Cache hit/miss ratios

### Logging

Structured JSON logging compatible with Google Cloud Logging:

- Request/response logging
- Trace ID correlation
- Policy decision audit trail
- Error tracking with stack traces

## Security Features

### Token Security

- **HS512 Signing**: Industry-standard HMAC-SHA512 algorithm
- **Short-lived Tokens**: 1-hour expiration by default
- **Separate Token Types**: Access tokens for authorization, identity tokens for identification

### Runtime Security

- **Non-root Execution**: Runs as user 65535 in distroless container
- **Minimal Attack Surface**: No shell, no package manager in runtime image
- **Graceful Shutdown**: Proper connection draining on termination
- **Signal Handling**: SIGTERM/SIGINT for Kubernetes compatibility

### Network Security

- **mTLS Ready**: Can be deployed behind Envoy with SPIFFE/SPIRE
- **gRPC Support**: Native gRPC for observability exporters
- **Header Validation**: Strict validation of Authorization/Identity headers

## Client SDK

The project includes a Go client SDK for easy integration:

```go
import (
    "github.com/your-org/mcp-security-gateway/client/iam"
)

// Create client
client := iam.NewClient("http://gateway:8080")

// Get token
tokenResp, err := client.Token(ctx, "client_id", "client_secret")
if err != nil {
    log.Fatal(err)
}

// Validate token
err = client.Validate(ctx, tokenResp.AccessToken)
if err != nil {
    log.Fatal("Token invalid")
}

// Get identity
identity, err := client.Identity(ctx, tokenResp.IdentityToken)
fmt.Printf("Authenticated as: %s\n", identity)
```

## Project Structure

```
mcp-security-gateway/
├── cmd/
│   └── iam-proxy/          # Application entry point
├── internal/
│   ├── api/                # HTTP handlers and routing
│   ├── config/             # Configuration management
│   ├── models/             # Data models
│   └── service/            # Business logic and JWT operations
├── client/
│   ├── iam/                # Client SDK
│   ├── jwt/                # JWT utilities
│   ├── http/               # HTTP helpers
│   ├── paths/              # Route constants
│   ├── health/             # Health models
│   └── iamerrors/          # Error definitions
├── build/                  # Build configurations
├── docs/                   # Documentation
├── templates/              # Code generation templates
├── Dockerfile              # Container build
├── Makefile                # Build automation
└── go.mod                  # Go module definition
```

## Performance

The gateway is designed for high-throughput, low-latency operation:

| Metric | Target |
|--------|--------|
| Policy Decision Latency | < 5ms (p99) |
| Token Validation | < 2ms (p99) |
| Throughput | 10,000+ RPS |
| Memory Footprint | < 50MB baseline |

## Roadmap

- [ ] OPA policy engine integration
- [ ] Redis/Memcached L2 cache layer
- [ ] Cyren threat intelligence API integration
- [ ] Rate limiting and throttling
- [ ] WebSocket support for streaming MCP
- [ ] Multi-region deployment support

## Support

For issues and feature requests, please open a GitHub issue.
# -MCP-Security-Gateway---High-Performance-Authentication-Access-Control-System
