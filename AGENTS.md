# Drizzle ORM Development Guide

## Cursor Cloud specific instructions

### Overview

This is the **Drizzle ORM** monorepo — a TypeScript ORM for SQL databases. Key packages: `drizzle-orm` (core), `drizzle-kit` (migrations CLI), `drizzle-seed`, `drizzle-zod`, `drizzle-valibot`, `drizzle-typebox`, `drizzle-arktype`, `eslint-plugin-drizzle`, and `integration-tests`.

### Prerequisites

- **Node.js 22** (see `.nvmrc`)
- **pnpm 10.6.3** (see `packageManager` in root `package.json`)
- **Docker** — required for integration tests (databases are spun up programmatically via `dockerode`)

### Key commands

| Task | Command | Notes |
|---|---|---|
| Install deps | `pnpm install` | Run from repo root |
| Build all | `pnpm build` | Builds all packages via Turbo; `drizzle-orm` must build first (Turbo handles ordering) |
| Build ORM only | `pnpm build:orm` | Faster when only ORM changes |
| Lint | `pnpm lint` | Uses `dprint check --list-different` |
| Lint fix | `pnpm lint:fix` | Uses `dprint fmt` |
| Test all | `pnpm test` | Runs all package tests via Turbo (requires Docker for integration tests) |
| Type check | `pnpm test:types` | Runs `tsc` in all packages |

### Running individual package tests

- `cd drizzle-orm && pnpm test` — unit tests (no Docker)
- `cd drizzle-kit && pnpm test` — integration tests (uses Docker for MySQL/PG, PGlite for some PG tests)
- `cd drizzle-zod && pnpm test` — unit tests (no Docker)
- `cd drizzle-valibot && pnpm test` — unit tests (no Docker)
- `cd drizzle-typebox && pnpm test` — unit tests (no Docker)
- `cd drizzle-arktype && pnpm test` — unit tests (no Docker)
- `cd eslint-plugin-drizzle && pnpm test` — unit tests (no Docker)
- `cd integration-tests && pnpm vitest run tests/<path>` — individual integration test files

### Docker setup (Cloud VM)

Docker must be installed and the daemon running for integration tests. The integration tests use `dockerode` to programmatically pull and start database containers (postgres:14, mysql:8, etc.). After setup:

```bash
sudo dockerd &>/tmp/dockerd.log &
sudo chmod 666 /var/run/docker.sock
```

The fuse-overlayfs storage driver is required in the Cloud VM due to kernel limitations. Configuration is at `/etc/docker/daemon.json`.

### Integration test architecture

Tests in `integration-tests/` spin up real database containers via Docker, run test suites against them, and tear down containers after. SQLite tests (`better-sqlite3`, `sql.js`, `libsql`) and PGlite tests run in-memory without Docker.

External cloud DB tests (Neon, PlanetScale, TiDB, Turso remote) are optional and can be skipped with `SKIP_EXTERNAL_DB_TESTS=1`.

### Build dependency chain

`drizzle-orm` must be built before any other package. Turbo handles this automatically when running from root. If you change `drizzle-orm` source, rebuild it before testing downstream packages.
