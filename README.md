# Property Management System

Rust backend API for managing property repayments for NHF in Zambia: estates, plots, ownership contracts, payments with an audit trail, and encrypted proof-of-payment uploads.

[![Rust](https://github.com/richy1623/property_management_system/actions/workflows/rust.yaml/badge.svg)](https://github.com/richy1623/property_management_system/actions/workflows/rust.yaml)
[![License: Source-Available](https://img.shields.io/badge/license-source--available-lightgrey)](LICENSE)

## Overview

NHF (Zambia) sells plots and houses to customers who repay over time. Staff previously tracked repayments and proof-of-payment documents manually. This backend replaces that workflow with a single API serving both an internal staff management UI and a customer-facing mobile app.

**Status:** Core backend features implemented. Not deployed due to company legal issues.

## Features

- **Authentication & Authorization:** Argon2 password hashing, JWT login, user management, and permission-based access control (with resource-ownership checks for customers).
- **Estates & Plots:** Estate and plot management with filtered listing and latest ownership state lookup.
- **Ownership Contracts:** Lifecycle tracking (`PendingContract`, `ActivePayment`, `Paid`, `Defaulted`) with single-active-ownership validation per plot.
- **Payments & Audit Trail:** Repayment submission, approval/rejection workflow, and a PostgreSQL trigger that automatically logs every payment state change to `payment_state_audit`.
- **Encrypted Artifact Storage:** Proof-of-payment and document upload/download encrypted at rest with AES-256-GCM.
- **API Documentation:** Auto-generated OpenAPI spec and interactive Swagger UI via `utoipa`.

## Screenshots (Customer Mobile App)

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/user-app-login.jpg" width="200" alt="Login" /><br /><sub>Login</sub></td>
    <td align="center"><img src="docs/screenshots/user-app-dashboard.jpg" width="200" alt="Dashboard Overview" /><br /><sub>Dashboard Overview</sub></td>
    <td align="center"><img src="docs/screenshots/user-app-properties.jpg" width="200" alt="My Properties" /><br /><sub>My Properties</sub></td>
    <td align="center"><img src="docs/screenshots/user-app-property-details.jpg" width="200" alt="Property Details" /><br /><sub>Property Details</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/user-app-payments.jpg" width="200" alt="Payment History" /><br /><sub>Payment History</sub></td>
    <td align="center"><img src="docs/screenshots/user-app-payment-details.jpg" width="200" alt="Payment Details" /><br /><sub>Payment Details</sub></td>
    <td align="center"><img src="docs/screenshots/user-app-account.jpg" width="200" alt="Account" /><br /><sub>Account</sub></td>
    <td></td>
  </tr>
</table>

## Architecture

Modular monolith: an Actix-web HTTPS API server exposes domain handlers backed by service/domain logic, Diesel models, PostgreSQL, and an encrypted file storage layer.

```mermaid
flowchart LR
  subgraph Clients
    UI[Management UI<br/>Flutter web/desktop]
    APP[User App<br/>Flutter mobile]
  end

  subgraph API["management_api_server (Actix-web + rustls)"]
    AUTH[JWT auth +<br/>permission checks]
    H[HTTP handlers]
    SVC[Domain services<br/>estates, plots, ownership,<br/>payments, audit trail]
    ST[Secure storage<br/>AES-GCM]
  end

  UI & APP -->|HTTPS + JWT| AUTH --> H --> SVC
  SVC -->|Diesel| DB[(PostgreSQL)]
  SVC --> ST --> FS[(Encrypted files<br/>on disk)]
  H -.->|Utoipa| DOCS[OpenAPI / Swagger UI]
  DOCS -.->|generates| DART[Dart API client]
```

## Tech Stack

| Choice                        | Reason                                                                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Rust (edition 2024)           | Memory safety and explicit error handling for a backend service.                                                                     |
| Actix-web + rustls            | Async HTTP/HTTPS API server with TLS.                                                                                                |
| Diesel + PostgreSQL           | Typed queries, schema migrations, relational data model, and DB-level audit triggers.                                                |
| JWT (`jsonwebtoken`) + Argon2 | Stateless token auth with permission claims and strong password hashing.                                                             |
| AES-256-GCM (`aes-gcm`)       | Encrypt proof-of-payment and other uploaded artifacts at rest.                                                                       |
| Utoipa + Swagger UI           | OpenAPI schema generation, interactive docs, and typed Dart client generation.                                                       |
| Tonic / Prost + `.proto`      | Early microservice/gRPC definitions kept in-tree as internal modules behind a translation layer (not deployed as separate services). |

## Getting Started

### Prerequisites

- Rust toolchain
- PostgreSQL
- OpenSSL (for generating local TLS certificates)

### Run Locally

```powershell
# 1) Configure environment
$env:DATABASE_URL="postgres://username:password@localhost:5432/db"
$env:JWT_SECRET_KEY="replace-with-a-strong-secret"
$env:FILE_STORAGE_PATH="."
$env:SECURE_STORAGE_ENCRYPTION_KEY="replace-with-32-byte-key-material"

# 2) Generate local TLS certs expected by the server
mkdir certs -ErrorAction SilentlyContinue
openssl ecparam -name prime256v1 -genkey -noout -out certs/key.pem
openssl req -new -x509 -key certs/key.pem -out certs/cert.pem -days 365 -subj "/CN=localhost"

# 3) Test and run
cargo test
cargo run --bin management_api_server
```

The server listens on HTTPS (`:8443`) and HTTP (`:8080`) (see [`src/bin/management_api_server.rs`](src/bin/management_api_server.rs)). Swagger UI is available at `/api/docs/ui/` and the OpenAPI spec at `/api/docs/openapi.json`.

Verify the server is running:

```bash
curl -k https://localhost:8443/api/health
```

### Run Full Stack (Docker Compose)

A compose setup is provided in [`compose.yaml`](compose.yaml) to run PostgreSQL, the backend, and the management UI together. Provide `./certs/cert.pem` and `./certs/key.pem`, and build/tag images to match the compose file (or uncomment the GHCR images):

```bash
cd it
docker compose up -d
```

## Design Decisions

- **Modular monolith over microservices:** Initially prototyped with gRPC/Tonic services ([`docs/MicroserviceArchitecture.md`](docs/MicroserviceArchitecture.md)), then consolidated into a single Actix-web binary to avoid unnecessary network and operational overhead for the project's scale.
- **PostgreSQL + Diesel:** Estates, plots, ownerships, payments, and audit logs map cleanly to a relational schema; Diesel provides compile-time checked queries and migrations, while a PostgreSQL trigger enforces payment state auditing across all write paths.
- **Encrypted artifact storage:** Proof-of-payment uploads contain sensitive financial data and are encrypted at rest with AES-256-GCM using a per-file random nonce and an environment-configured 32-byte key.
- **JWT + permissions + ownership checks:** Endpoints validate JWTs and check either staff permissions or record ownership so the same API safely serves both admin and customer clients.

## Related Clients

Separate repositories consuming this backend:

- **Dart API Client** (`property_management_system_dart_api`): Typed client generated from this backend's OpenAPI/Swagger spec.
- **Management UI** (`property_management_system_management_ui`): Flutter web/desktop app for internal staff and admin workflows.
- **User App** (`property_management_system_user_app`): Flutter mobile app for customer-facing property and payment tracking.
