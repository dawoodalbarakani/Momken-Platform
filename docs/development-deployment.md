# Momken Platform — Development Deployment

## Coolify target

The Momken Platform Development project has been created in the existing Coolify account.

- Project: **Momken Platform**
- Environment: **development**
- Target server: **Development server, localhost**
- Deployment state: **not deployed**
- Production: **untouched**

Applications and databases must be created only in the `development` environment for this phase. Do not deploy from this repository until the runtime configuration and service health checks are ready.

## Component topology

The upstream project is a multi-repository, multi-runtime platform. Keep these deployment units independently scalable:

| Unit | Source | Runtime |
| --- | --- | --- |
| Backend API | Momken-Platform | Rust binary `backend-api` |
| Console API | Momken-Platform | Rust binary `console-api` |
| Machine API | Momken-Platform | Rust binary `machine-api` |
| OAuth API | Momken-Platform | Rust binary `oauth-api` |
| Gateway API | Momken-Platform | Rust binary `gateway-api` |
| Worker | Momken-Platform | Rust binary `worker` |
| Operator UI | Momken-Console | React + Vite |
| Customer API | Momken-Frontend-API | Go + Fiber |
| Account portal | Momken-Account-Portal | Verify build/runtime before deployment |

The Rust binaries share the same application state and infrastructure dependencies. They may use separate Coolify applications/containers while sharing the same Development database and private service network.

## Infrastructure dependencies

The Rust `AppState::new_from_env` startup path currently requires:

- PostgreSQL writer connection; optional read replicas.
- Redis connection.
- NATS connection.
- ClickHouse endpoint and password.
- S3-compatible R2 endpoint and access credentials.
- Cloudflare API key and zone ID.
- Postmark account and server tokens.
- Application encryption key.

Gemini API key and embedding model are optional in the inspected initialization path. The optional Wacht client is enabled when its configuration is present.

The Go customer API has its own configuration and initializes PostgreSQL and NATS; its README also documents Redis and JWT settings. Its runtime configuration must be validated separately.

## Rust environment variables observed in source

| Variable | Purpose |
| --- | --- |
| `DATABASE_WRITER_URL` | Preferred PostgreSQL writer URL |
| `DATABASE_PRIMARY_PRIVATE` / `DATABASE_PRIMARY_PUBLIC` | Fallback PostgreSQL writer URLs |
| `DATABASE_READER_URLS` | Optional comma-separated read replica URLs |
| `REDIS_URL` | Redis connection URL |
| `NATS_HOST` | NATS connection URL |
| `CLICKHOUSE_HOST` / `CLICKHOUSE_PASSWORD` | ClickHouse connection |
| `R2_ENDPOINT` | S3-compatible object storage endpoint |
| `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` | Object storage credentials |
| `CLOUDFLARE_API_KEY` / `CLOUDFLARE_ZONE_ID` | DNS and domain operations |
| `POSTMARK_ACCOUNT_TOKEN` / `POSTMARK_SERVER_TOKEN` | Email delivery |
| `ENCRYPTION_KEY` | Application encryption |
| `GEMINI_API_KEY` | Optional embedding provider key |
| `GEMINI_EMBEDDING_MODEL` | Optional embedding model override |

The PostgreSQL fallback depends on `USE_PUBLIC_NETWORK`. Prefer an explicit `DATABASE_WRITER_URL` for predictable Coolify networking.

## Build and deployment blockers to resolve

1. The upstream Rust Dockerfile installs and invokes Doppler via `ENTRYPOINT ["doppler", "run", "--"]`. Coolify deployment must either provide a valid Doppler runtime configuration or use a reviewed Coolify-specific Dockerfile that reads secrets from the container environment directly.
2. The Rust application state initializes several integrations at startup. Missing required credentials will prevent services from becoming healthy even if the image builds successfully.
3. The sandbox client expects a NATS JetStream-compatible daemon. The upstream sandbox daemon repository was not available in the inspected public organization source, so sandbox execution must remain disabled until its source, image provenance, and isolation configuration are verified.
4. The console's API base URLs and build-time environment variables must be checked before publishing a domain.
5. The Go module currently uses the upstream `github.com/wacht-platform/frontend-api` module path. A Momken namespace migration must update imports and module references consistently before release.

## Security and operations

- Store credentials only in Coolify secret environment variables or an approved secret manager. Never commit live values.
- Keep PostgreSQL, Redis, NATS, and ClickHouse private to the Development network.
- Do not expose NATS monitoring or database ports publicly.
- Use distinct Development credentials and data; do not reuse the Momken Max Mode PostgreSQL database.
- Configure health checks, resource limits, backups, and recovery before the first persistent deployment.
- Keep the upstream attribution and AGPL-3.0-only notices. Provide the Corresponding Source to remote users as required by AGPL-3.0 section 13.

This document records the initial source inspection. It is not a claim that the application has been built, tested, or deployed.
