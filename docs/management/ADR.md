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
- **Decision:** Add a `build_ui` job in `.github/workflows/docker-publish.yml` (running on `push` and `pull_request` to `master`) that runs `npm ci && npm run build` for `ui/` and set `push_to_registry` to `needs: build_ui`. Backend `Test-Suite` (`pytest`) is executed locally via `./test.sh`.
- **Consequences:** Broken UI builds cannot overwrite `:latest`; backend tests remain fast and isolated locally without cross-repo CI tokens.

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

---

## ADR-008: Nightly Data Retention, Hourly Rollups & Selective DuckDB Compaction

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** Scan history (`scans`, `scan_results`) and time-series tables (`device_traffic_history`, `device_status_history`, `wifi_signal_history`) grew unbounded, while `notifications` (30d) and `dns_logs` (7d) had hardcoded pruning and `dns_logs.duckdb` was not checkpointed periodically. On Raspberry Pi SD cards, unbounded DuckDB files and WALs degrade query/checkpoint speed and risk exhausting disk space.
- **Decision:** Introduce a modular `backend/app/services/maintenance/` package (`retention.py`, `compaction.py`, `scheduler.py`, `locks.py`):
  1. **5 configurable retention keys** in `config` (`0` = keep forever): `retention_scans_days` (30d), `retention_status_history_days` (90d), `retention_history_days` (30d), `retention_dns_days` (10d), `retention_notifications_days` (30d).
  2. **Hourly bucketing before raw deletion**: raw `device_traffic_history` and `wifi_signal_history` older than 7d (and `dns_logs` older than `retention_dns_days`) roll into `device_traffic_hourly`, `wifi_signal_hourly`, and `dns_device_hourly` using SQL `date_trunc('hour', ...)` cutoffs; analytics endpoints `UNION ALL` hourly rollups with recent raw rows.
  3. **Midnight sequential maintenance**: at local `00:00`, run rollup/prune + post-prune `CHECKPOINT` (main + DNS DB), then selectively compact only DB(s) with deleted rows via `COPY FROM DATABASE` + atomic `os.replace()` (`DUCKDB_THREADS=1`, draining `NotificationWorker`, skipping on active scans or <1.1× free disk space).
  4. **Concurrency & observability**: serialize maintenance via `maintenance_lock` (`409 Conflict` on overlapping manual triggers), log every step to `system.jsonl` + `log_task_event`, and expose `GET /api/v1/system/storage`, `POST /api/v1/system/prune`, and `POST /api/v1/system/compact` in Settings UI.
- **Consequences:** Bounded SD card footprint, preserved time-of-day analytics over 30–90+ days, zero idle writes on quiet nights, and safe manual/automated compaction on ARM hosts.

---

## ADR-009: Migrate Documentation to MkDocs Material on Read the Docs

- **Date:** 2026-12-19
- **Status:** Accepted
- **Context:** The custom Vue 3 `DocViewer` SPA on `iploom.github.io` lacked search, section hierarchy, TOC navigation, and required manual Vite rebuilds committed to git.
- **Decision:** Rename repo to `IPLoom/docs`, remove the custom Vue SPA and built `assets/`, configure MkDocs Material (`primary: black`) with `.readthedocs.yaml` (`https://iploom.readthedocs.io/`), organize content under `getting-started/`, `features/`, `integrations/`, and `developer/` (excluding `management/**`), and centralize in-app docs links in `ui/src/config/integrationDocs.js`.
- **Consequences:** Automatic webhook builds on push, full-text search, clean URLs, Mermaid + GFM alert support, zero frontend doc-viewer maintenance, and contextual setup guides inside Settings and Integrations pages.

---

## ADR-010: Canonical Lowercase MAC Identity, Device Merge & Nullable `vpn_nodes.device_id` Link

- **Date:** 2026-12-20
- **Status:** Accepted
- **Context:** `devices.id` (UUID) is the primary key referenced by all telemetry/policy tables and `dns_logs.duckdb`, but `devices.mac` had no `UNIQUE` constraint, `format_mac()` stored uppercase while OpenWrt queried lowercase, and IP fallbacks in `devices.py` and `openwrt.py` matched rows that already owned a different MAC (allowing DHCP reuse to hijack existing devices). Meanwhile, Tailscale `vpn_nodes` (L3 overlay without MACs) were completely disconnected from LAN `devices`.
- **Decision:**
  - Keep `devices.id` (UUID) as immutable PK; canonicalize `format_mac()` to lowercase `aa:bb:cc:dd:ee:ff`, add a startup migration to normalize and deduplicate `devices.mac`, and enforce `CREATE UNIQUE INDEX idx_devices_mac_unique ON devices(mac)` (preserving multiple `NULL`s for L3/MAC-less hosts).
  - Restrict IP fallback in `batch_upsert_devices()` and `openwrt.py` to `mac IS NULL` rows only.
  - Add `POST /api/v1/devices/{target_id}/merge` to consolidate duplicate devices (e.g., randomized MACs) across main DB tables, `vpn_nodes`, and `dns_logs.duckdb`.
  - Link `vpn_nodes` to `devices` via nullable `vpn_nodes.device_id` (auto-linked on Tailscale sync via `?fields=all` LAN endpoint IP or unique hostname, plus manual link/unlink via `PATCH /integrations/tailscale/devices/{id}`), attribute linked Tailscale IPs in AdGuard DNS sync, surface Tailscale details in the Device Details Overview sidebar, and navigate Tailscale table clicks directly to `/devices/{device_id}`.
- **Consequences:** Prevents DHCP IP-reuse hijacking and duplicate MAC rows, enables clean device deduplication, and gives Tailscale-enabled LAN devices a unified view without polluting `devices` with remote VPN peers.

---

## ADR-011: Cursor-Safe DuckDB Lifecycle, Atomic Rollups, Validated Restore & SSH Host-Key TOFU

- **Date:** 2026-12-20
- **Status:** Accepted
- **Context:** Hardening audits across Waves 1–5 identified five reliability and security gaps:
  1. `close_shared_connection()` could close the shared DuckDB handle while background workers or HTTP threads still held live cursors.
  2. Retention rollups inserted hourly buckets and deleted raw rows in separate statements, risking duplicate/lost data if interrupted mid-batch.
  3. `POST /api/v1/system/restore` buffered uploads in memory and replaced the live DB file before validating that the upload was a readable DuckDB database.
  4. The WebSocket SSH proxy used `paramiko.AutoAddPolicy()`, silently accepting any host key without MITM visibility.
  5. Integration URLs (`OpenWrt`, `AdGuard`, `Deco`) had no scheme/link-local SSRF guard, overlapping integration syncs could race, and `/config/discover` remained unauthenticated post-onboarding.
- **Decision:**
  - Wrap cursors in `_ManagedCursor` with a condition-variable drain gate (`close_shared_connection(drain_timeout=10.0)`) so maintenance/restore/shutdown drains active cursors before closing.
  - Wrap each 1-day retention rollup + delete chunk in an explicit `BEGIN TRANSACTION` / `COMMIT` / `ROLLBACK`.
  - Stream `POST /api/v1/system/restore` uploads to a temp file capped at 512 MB, validate with a read-only `duckdb.connect(..., read_only=True)` probe, then drain and atomically swap.
  - Replace `AutoAddPolicy()` with Trust-On-First-Use (TOFU) persisted in `/data/ssh_known_hosts`, prompting the user with the SHA-256 fingerprint on first connect and rejecting changed keys unless explicitly trusted.
  - Add `validate_integration_url()` SSRF guard, per-integration sync overlap locks (`409 Conflict`), post-onboarding Bearer auth on `GET /config/discover`, and explicit `Query(ge=1, le=...)` bounds on paginated endpoints.
- **Consequences:** Safe DuckDB shutdown/restore/compaction under load, crash-resilient rollups, MITM visibility on web SSH sessions, and bounded API/integration surfaces.

---

## ADR-012: Dedicated SSH Workspace with Encrypted Credential Vault; Monochrome Primary Theme

- **Date:** 2026-12-20
- **Status:** Accepted
- **Context:** SSH lived in a fixed-size modal (`TerminalModal.vue`) with password-only, per-session credentials. UI primary color was black/white but PrimeVue preset, focus rings and several icon accents still used blue/indigo.
- **Decision:** (1) Replace the modal with `/ssh` (`SshWorkspace.vue` + `SshTerminal.vue`): candidate host list, multi-tab sessions, key drawer. (2) Add `ssh_keys` / `ssh_profiles` tables; secrets (passwords, private keys, passphrases) are Fernet-encrypted (`core/vault.py`, key derived from `secret_key`) and never returned by REST; the WebSocket accepts `profile_id`/`key_id` and decrypts server-side. Key + OpenSSH certificate auth via paramiko (`Ed25519/RSA/ECDSA`). Saving credentials is opt-in. (3) PrimeVue preset, Tailwind `primary`, CSS tokens and focus rings switched to slate/white; color remains only for semantic status and chart categories.
- **Consequences:** Rotating `.secret_key` invalidates saved SSH secrets (must be re-entered). Device Details "SSH" deep-links to `/ssh?ip=&port=&name=`. TOFU host-key flow unchanged.

---

## ADR-013: Strict Scan-Only Presence & In-Memory Offline Grace Queue

- **Date:** 2026-12-22
- **Status:** Accepted
- **Context:** `recalculate_device_status()` previously used OR logic across `ping_scan` (15m TTL) and enrichment integrations (`openwrt`, `deco`, `adguard` at 45m TTL), plus direct `UPDATE devices SET status = 'online'` in `deco.py`. Sleeping or departed devices stayed "online" for up to 45m, then flapped offline/online when integration syncs fired.
- **Decision:**
  - Make `source == 'ping_scan'` (Scapy `ARPScanner` + `PingScanner`) the sole authority for `devices.status`; integrations strictly enrich metadata/`last_seen` (`deco.py` no longer forces `status = 'online'`).
  - Add a thread-safe, single-process in-memory grace queue (`_pending_offline: dict[str, datetime]`) in `backend/app/services/devices.py` controlled by `offline_grace_minutes` (default `5`, clamped `0–60`, `0` = instant offline).
  - Run `offline_monitor_loop()` every `30s` (no-op when queue is empty), probing current DB IPs with `ARPScanner` + `PingScanner`, dropping deleted/merged IDs, recovering silently inside grace, and confirming `offline` under `get_db_lock()` with `device_status_history.changed_at = first_ts` (keeping `devices.last_seen = max_last_seen`).
  - Expose `GET /api/v1/devices/pending-offline` and surface it as a live card inside **Logs → Connectivity**.
- **Consequences:** Zero DB schema changes and zero DB write churn during transient flaps; accurate outage start timestamps. Single-worker ceiling documented (restart resets in-flight 5m grace timers).

---

## ADR-014: Native Read-Only MCP Server (`mcp` v2 Streamable HTTP)

- **Date:** 2026-12-22
- **Status:** Accepted
- **Context:** Users want AI assistants (Antigravity, Cursor, Claude Desktop) to query IPLoom telemetry safely without handing over login passwords, short-lived JWTs, or running a separate container competing for DuckDB file locks.
- **Decision:**
  - Use the official **`mcp` v2 Python SDK (`MCPServer`)** mounted in-process at `/mcp` (`stateless_http=True`, `json_response=True`, DNS rebinding disabled for LAN/Docker hosts).
  - Add `api_keys` table storing **SHA-256 hashes** of `iplm_...` tokens (plaintext shown once at creation, revocable, optional expiry, `last_used_at` throttled to 60s).
  - Ship **12 read-only tools** reusing existing routers/services; exclude write actions, SSH/SFTP, raw SQL, and secrets.
  - Manage global enable flag, keys, tool list, and copy-paste client configs in **Settings → MCP & API Keys** (`McpTab.vue`).
- **Consequences:** Zero extra containers or DuckDB lock conflicts; safe read-only LAN AI integration. Scopes column stays ready (`["read"]`) for future opt-in write tools with zero schema migration.

---

## ADR-015: Additive VNC (WS↔TCP + Optional SSH Tunnel) & Native RDP Launch

- **Date:** 2026-12-29
- **Status:** Accepted
- **Context:** Adding remote desktop access (VNC and RDP) to `/ssh` risked bloating the multi-arch monolithic Docker image (`linux/amd64`, `linux/arm64`) and saturating Raspberry Pi CPU/RAM if `guacd` were bundled unconditionally.
- **Decision:**
  - Keep existing SSH tables (`ssh_profiles`, `ssh_keys`, `ssh_snippets`), endpoints, `/ssh` route, and sidebar label untouched.
  - Add a separate `remote_profiles` table (workspace-shared, Fernet-encrypted `password_enc`, optional `ssh_tunnel` / `ssh_profile_id`) and `/api/v1/remote` router (`backend/app/routers/remote.py`).
  - **VNC**: pure-JS `@novnc/novnc` canvas (`VncViewer.vue`) connecting to `/api/v1/remote/ws/vnc` (`verify_ws_token()`, close `1008` on invalid token/IP) with direct TCP relay (`asyncio.open_connection`) or optional Paramiko `direct-tcpip` SSH tunnel reusing existing `_resolve_credentials()` and `ssh_known_hosts`. Set Vite `build.target: 'es2022'` for `@novnc/novnc@1.7.0` top-level `await`.
  - **RDP**: client-side `.rdp` file download + `rdp://` URI launcher (`rdpLauncher.js`, `RdpConnectModal.vue`) — never embeds plaintext passwords; provides explicit Copy Password via authenticated `POST /api/v1/remote/profiles/{id}/reveal-password`.
- **Consequences:** Zero `Dockerfile` or `backend/requirements.txt` bloat and near-zero Pi overhead for VNC proxying. In-browser RDP requires an optional future `guacd` sidecar (`GUACD_HOST`).
