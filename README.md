# Momken Platform

**The open-source foundation for Momken identity, access, integrations, and agent services.**

Momken Platform is an independently maintained Momken-branded distribution derived from [Wacht Platform](https://github.com/wacht-platform/platform). This repository preserves the upstream Rust backend architecture and Git history while the Momken adaptation is developed.

> **Project status:** Adaptation in progress. The upstream Wacht components are being evaluated and rebranded; this repository is not yet a production-ready Momken release.

## Scope

The first phase focuses on delivering the existing Wacht platform capabilities under the Momken identity, without adding future Momken services prematurely:

- Multi-tenant authentication, sessions, MFA, and deployment-scoped policies.
- Organizations, workspaces, roles, permissions, and machine authorization.
- API keys, OAuth provider and relay flows, and external integrations.
- Webhooks, asynchronous workers, retries, notifications, and usage operations.
- Agent definitions, tools, scheduling, approvals, run history, and sandbox orchestration.
- Operator console and customer-facing identity/runtime surfaces.

## Momken component repositories

The upstream project separates its backend, operator console, customer API, and client libraries. Momken is preserving those boundaries rather than forcing unrelated runtimes into one codebase.

| Component | Momken repository | Upstream |
| --- | --- | --- |
| Rust control plane, gateway, agent engine, worker, OAuth relay | [Momken-Platform](https://github.com/dawoodalbarakani/Momken-Platform) | [wacht-platform/platform](https://github.com/wacht-platform/platform) |
| Operator console (React + Vite) | [Momken-Console](https://github.com/dawoodalbarakani/Momken-Console) | [wacht-platform/console](https://github.com/wacht-platform/console) |
| Customer-facing runtime API (Go + Fiber) | [Momken-Frontend-API](https://github.com/dawoodalbarakani/Momken-Frontend-API) | [wacht-platform/frontend-api](https://github.com/wacht-platform/frontend-api) |
| Account portal | [Momken-Account-Portal](https://github.com/dawoodalbarakani/Momken-Account-Portal) | [wacht-platform/account-portal](https://github.com/wacht-platform/account-portal) |
| React client SDK | [Momken-React-SDK](https://github.com/dawoodalbarakani/Momken-React-SDK) | [wacht-platform/react-sdk](https://github.com/wacht-platform/react-sdk) |
| Sandbox NATS client and protocol | [Momken-Sandbox-Client](https://github.com/dawoodalbarakani/Momken-Sandbox-Client) | [wacht-platform/sandbox-client](https://github.com/wacht-platform/sandbox-client) |

The sandbox daemon source is not included in these repositories and must be assessed separately before sandbox execution is enabled.

## Technology and architecture

This repository retains the upstream Rust Cargo workspace and service boundaries. The associated Momken components retain their own upstream technologies:

- **Core platform:** Rust workspace, PostgreSQL, and NATS.
- **Operator console:** React + Vite.
- **Customer runtime API:** Go, Fiber, PostgreSQL, and Redis.
- **Client SDK:** TypeScript/React packages.
- **Sandbox protocol:** Rust crate and NATS request/reply.

The platform remains organized around control-plane, runtime, integration, and operations responsibilities. New Momken services can be added later as separate modules or components without expanding this initial scope.

## Repository layout

```
agent-engine/    Agent execution runtime, planner, tool dispatch
commands/        Write-side handlers
common/          Shared utilities, telemetry, errors, and configuration
dto/             Shared wire types
models/          Domain models and persistence types
oauth-relay/     OAuth relay service
platform/        HTTP APIs: backend, console, machine, OAuth, and gateway
queries/         Read-side projections and query handlers
templatekit/     Agent prompts and templates
worker/          Background jobs, retries, and scheduled work
```

## Development

Requirements: a recent stable Rust toolchain, PostgreSQL, and NATS.

```bash
cargo check --workspace
CONSOLE_API_PORT=3001 cargo run -p platform --bin console-api
cargo run -p platform-worker --bin worker
```

See the source code and upstream documentation for service-specific configuration and migrations. Deployment configuration for Momken Development will be documented as it is validated.

## Upstream attribution and license

This project is derived from **Wacht Platform**. The upstream copyright, license, attribution, and warranty notices are retained. Modifications made for Momken will be identified in the relevant files and releases.

Licensed under the **GNU Affero General Public License v3.0 only (AGPL-3.0-only)**. See [LICENSE.md](./LICENSE.md).

Because this is a network application, deployments of modified versions must provide users interacting with the service remotely an opportunity to obtain the Corresponding Source as required by AGPL-3.0 section 13. This repository is the public source location for this Momken-derived backend.
