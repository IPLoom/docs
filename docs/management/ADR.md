# Architecture Decision Records (ADR)

Tracks key engineering and operational decisions for IPLoom.

---

## ADR-001: Publish Multi-Arch Docker Images to GHCR via GitHub Actions

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** Deployments previously relied on manual SSH tarball scripts (`deploy.sh`) and local ARM64 Docker Hub builds (`publish.sh` -> `wglabz/iploom`).
- **Decision:** Publish multi-arch (`linux/amd64`, `linux/arm64`) images to `ghcr.io/iploom/iploom` from `.github/workflows/docker-publish.yml` using built-in `GITHUB_TOKEN` (`packages: write`) and GHA build cache (`type=gha,mode=max`). Remove `deploy.sh` and `publish.sh`.
- **Consequences:** Target hosts (e.g., Raspberry Pi) deploy via `docker compose pull && docker compose up -d` with no local build step or external registry credentials. Package visibility must be set to Public on GHCR for unauthenticated pulls.

---

## ADR-002: Manage `VERSION` Locally and Inject `VITE_APP_VERSION` at Build Time

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** Auto-bumping `VERSION` in CI created bot commits on `master`, forcing `git pull` before every local push. Meanwhile, `Dockerfile` never passed `VITE_APP_VERSION`, leaving the UI hardcoded to `v1.0.1`.
- **Decision:** Keep `VERSION` strictly locally managed (`contents: read` in CI). CI tags `:latest` and `:<VERSION>` as-is and passes `ARG VITE_APP_VERSION=v<VERSION>` right before `npm run build` in `Dockerfile`.
- **Consequences:** No bot commits on `master`; UI version always matches the container tag; `npm ci` layer cache stays intact across version bumps. Releasing a new version requires manually bumping `VERSION` before pushing.

---

## ADR-003: Gate Docker Publishing on Automated Tests and UI Build

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** Pushing to `master` previously built and published `:latest` without running `Test-Suite` or verifying the frontend build.
- **Decision:** Add a `test` job in `.github/workflows/docker-publish.yml` (running on `push` and `pull_request` to `master`) that checks out `IPLoom/Test-Suite`, runs `pytest`, and runs `npm ci && npm run build` for `ui/`. Set `push_to_registry` to `needs: test`.
- **Consequences:** Broken backend or UI changes cannot overwrite `:latest`.

---

## ADR-004: WebSocket Authentication Parity with REST Endpoints

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** `/api/v1/ssh/ws/{ip}` and `/api/v1/notifications/ws` previously decoded JWT signatures only, without verifying that the user still existed or was active in DuckDB.
- **Decision:** Centralize WebSocket token verification in `verify_ws_token()` in `backend/app/core/auth.py` to validate JWT signature, user existence, and `is_active` in DB, closing unauthorized sockets with `1008` (`WS_1008_POLICY_VIOLATION`).
- **Consequences:** Deactivated or deleted users are immediately blocked from both REST and WebSocket endpoints.

---

## ADR-005: Cap DuckDB Threads & Bound Device Poll Queries for Raspberry Pi Stability

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** Deploying to a 4-core Raspberry Pi showed periodic 350%–380% CPU spikes. Root causes:
  1. Both `db.py` and `dns_db.py` hardcoded `SET threads TO 4`.
  2. `GET /api/v1/devices/` ran an unbounded window sort over all `device_traffic_history` rows plus 7 separate `COUNT(*)` queries on every poll.
  3. `scan_runner.py` executed `commit()` every 2 seconds even when no scan was queued.
- **Decision:**
  - Add `DUCKDB_THREADS` config setting (default `1`) and apply it in both `db.py` and `dns_db.py`.
  - Bound the sparkline query in `devices.py` to `timestamp >= now() - INTERVAL '24 hours'` and collapse `global_stats` into a single `COUNT(*) FILTER (...)` pass.
  - Only `commit()` in `scan_runner.py` when a scan is dequeued or stale-scan cleanup runs.
- **Consequences:** Eliminates 4-core CPU saturation spikes on low-power ARM hosts while keeping `DUCKDB_THREADS` tunable via environment variable for larger servers.

---

## ADR-006: Fail-Fast, Graceful Logging for Unreachable Integration Hosts

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** When a configured TP-Link Deco host was unreachable (`Errno 113 No route to host`), `DecoClient.login()` retried with legacy login (double timeout) and `sync()` logged a full `exc_info=True` traceback on every scheduled interval.
- **Decision:** Fail fast on `httpx.ConnectError` / `httpx.TimeoutException` with `ConnectionError`, log a single-line `WARNING` (no traceback), record a `WARNING` task event, and keep `last_sync` unchanged until a sync succeeds.
- **Consequences:** Clean container logs, faster failure recovery, and accurate sync status visibility in Task Events.

---

## ADR-007: Centralize Project Management Docs in `iploom.github.io/docs/management/`

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** Backlog and management artifacts were previously split or stale inside the app repo (`backlog.md`, empty `management/`).
- **Decision:** Maintain all cross-repo project management documents (`backlog.md`, `ADR.md`) in `iploom.github.io/docs/management/`.
- **Consequences:** Single source of truth covering the app, test suite, and documentation repos without cluttering the runtime repository.
