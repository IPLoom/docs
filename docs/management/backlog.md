# IPLoom Project Backlog

Centralized backlog for all IPLoom repositories (`IPLoom-Home-Network-Management-System`, `docs`, `Test-Suite`).

---

## P0 — Security & Data Safety

- [x] **WebSocket auth parity**: Shared `verify_ws_token` in `backend/app/core/auth.py` validates user existence and `is_active` in DB for `/api/v1/ssh/ws/{ip}` and `/api/v1/notifications/ws`.
- [x] **Wave 1 — Data Safety & DB Architecture** (`test_p0_data_safety.py`):
  - Cursor-safe drain gate (`_ManagedCursor` + `Condition`) in `core/db.py` & `core/dns_db.py`, fixed `commit(conn)` / `commit_dns(conn)` to commit passed cursors, and drained `NotificationWorker` on shutdown without opening unopened `dns_logs.duckdb`.
  - Hardened DB restore (`routers/system.py`, `services/system.py`): streaming upload (512 MB cap), read-only DuckDB + core-table validation before touching live DB, atomic `os.replace()`, and safe rollback closing `_shared_conn` first.
  - Atomic per-day-batch `BEGIN TRANSACTION`/`COMMIT`/`ROLLBACK` around hourly rollup + delete and NULL-safe weighted averages in `maintenance/retention.py`; disk-space check before connection close + `duckdb_dns_memory_limit` in `maintenance/compaction.py`.
- [x] **SSH host-key handling**: Replaced unconditional `paramiko.AutoAddPolicy()` in `backend/app/routers/ssh.py` with Trust-On-First-Use (`_TOFUHostKeyPolicy` persisting to `<db_dir>/ssh_known_hosts`), SHA-256 fingerprint challenge/confirm over WebSocket, and UI confirmation overlay in `ui/src/components/TerminalModal.vue` (`test_wave4_p2_hardening.py`).
- [x] **Gate `/api/v1/config/discover`**: Restricted public discovery endpoint to pre-onboarding (`count_users() == 0`) or Bearer-authenticated users (`test_wave2_security_and_rpi.py`).
- [x] **Integration SSRF & validation**: Added `validate_integration_url()` (`http(s)` scheme, blocks `169.254.0.0/16` / `fe80::/10` / metadata hosts), URL-encoded Tailscale `tailnet`, and stopped returning raw `e.response.text` in AdGuard errors.
- [x] **Untrack `backend/.env`**: Replaced tracked `backend/.env` with `backend/.env.example` (`backend/.env` kept locally and ignored).

---

## P1 — Backend Stability, RPi/ARM & Test Coverage Gaps

- [x] **Wave 2 — Raspberry Pi / ARM Stability & Core Fixes** (`test_wave2_security_and_rpi.py`):
  - Aligned `docker-compose.yml` DuckDB memory limits (`256MB`/`128MB`) with `512M` container cap and set `supervisord.conf` `stopwaitsecs=30`.
  - Removed unbounded `mqtt_debug.log` file handler and fixed `MQTTManager` singleton lock + Paho `loop_stop` cleanup.
  - Added `Query(ge=1, le=...)` pagination/window bounds (fixing `limit=0` `ZeroDivisionError` 500s), capped `/events/stats`, bounded `GET /devices/{id}` sparkline to 24h, and closed leaked DuckDB cursors (`analytics.py`, `topology.py`, `adguard.py`).
  - Clamped subnet sweeps (`/22` scanners, `/24` discovery), fixed multi-subnet `ARPScanner`, bounded `enrich_device` to new/unenriched devices with a semaphore (4), removed restart `DELETE WHERE mac IS NULL AND status = 'offline'` from `migrate_db()`, and fixed MAC-less IP hijack in `batch_upsert_devices()`.
- [x] **Wave 3 — Policy, Integrations & Maintainability** (`test_wave3_policy_and_integrations.py`):
  - Cleared stale `is_manual_unblock` when setting `is_manual_block=True`; propagated OpenWrt apply status (`bool`) in `policy.py` so schedules/quotas retry; fixed `internet_quotas` NULL crashes & limit-increase un-exceed; fixed `internet_schedules` idle commits & `00:00-00:00` 24h window.
  - Wrapped AdGuard DNS batch in explicit transaction (`BEGIN`/`COMMIT`/`ROLLBACK`) + closed `conn_dns`; applied ADR-006 fail-fast `WARNING` parity to OpenWrt/AdGuard/Tailscale; fixed `*****` vs `******` password mask mismatch breaking `/verify` on Deco/OpenWrt/Tailscale + preserved Tailscale `last_sync`/`interval` on save.
  - Fixed classification multi-criteria `if/elif` (OR -> AND) + regex safety + `403` guard on `PUT /classification/{id}`; added hourly rollups to `get_analytics_summary()`; eliminated idle 60s `commit()` in `scan_runner.py`; removed dead `backend/app/repository/`.
  - Reconciled docs drift in `installation.md`, `adguard.md`, and `ADR.md` (ADR-003).

- [x] **Add CI build gate**: Added `build_ui` job in `.github/workflows/docker-publish.yml` running `ui` (`npm ci && npm run build`) on push/PR before publishing to GHCR (`Test-Suite` runs locally via `./test.sh`).
- [x] **Add UI test & lint tooling**: Configured Vitest (`npm run test`, 5 passing smoke tests) and ESLint 9 flat config (`ui/eslint.config.js` + `npm run lint`) in `ui/package.json`.
- [x] **Document & pin `Test-Suite`**: Added `README.md` and `requirements.txt` to `Test-Suite`.
- [x] **API coverage for untested routers** (`test_coverage_gaps.py`, `test_wave5_polish_and_coverage.py`):
  - `classification.py` (CRUD), `events.py`, `logs.py`, `task_events.py`, `notifications.py` (REST + WS), `topology.py`, `assets.py` (upload/list/delete), `system.py` (`/constants`), `mqtt.py` (`/status`, `/test`), `ssh.py` (WS auth + TOFU), `discovery.py` (`/scan`).
- [x] **Fill remaining partial test coverage** (`test_coverage_gaps.py`, `test_wave5_polish_and_coverage.py`):
  - `internet_schedules.py` CRUD, `internet_quotas.py` (`/status`, `/reset`, `DELETE`), `analytics.py` (`/security/*`, `/dns/*`, `/summary`), `devices.py` (`PUT`, `/onboard`, `/access-status`, `/lookup-vendor`, `/merge`), `auth.py` (`/onboarding-complete`), `integrations/*` data, `/verify`, `/sync` overlap guard, OpenWrt `/reserve`, `services/policy.py` priority resolution.
- [ ] **OpenWrt stale DHCP lease precedence**: In `backend/app/services/integrations/openwrt.py`, `sync()` populates `dhcp_map` from `get_dhcp_leases()` before `arp_map` and prefers `lease["ip"]` over `static_leases[mac]["ip"]` — so a device switched to a new static IP keeps showing/reverting to its old dynamic IP until the old DHCP lease expires (or is released via **Release DHCP** on Device Details). Also consider preferring the newest/non-lease IP when `getHostHints` returns multiple IPv4s.

---

## P2 — Documentation Gaps (`IPLoom/docs` / Read the Docs)

- [x] **Migrate docs to Read the Docs (MkDocs Material)**: Replaced custom Vue `DocViewer.vue` / GitHub Pages with `.readthedocs.yaml` + `mkdocs.yml`, organized docs into `getting-started/`, `features/`, `integrations/`, `developer/`, and wired integration setup guides + RTD links into IPLoom UI (`Settings.vue`, `Integrations.vue`).
- [x] **Fix & expand `docs/developer/api-reference.md`**: Fixed drifted paths and documented Auth, Config, Events, Security Center, Device actions, OpenWrt/AdGuard/Deco/MQTT endpoints, and System constants.
- [x] **Update `docs/developer/database-schema.md`**: Documented remaining 11 tables + separate `dns_db` (`dns_domains`, `dns_logs`).
- [x] **Add feature docs**: Documented in `docs/guide/` (Analytics/Security Center, Topology & Occupancy, Settings/Assets/Backup, Logs & Activity, Dashboard & Devices/SSH).
- [x] **Expand `IPLoom-Home-Network-Management-System/README.md`**: Added Docker GHCR quickstart, local dev setup, release workflow, and Read the Docs links.
- [ ] **Repo cleanup**:
  - Delete unused `DOCKER_USERNAME` / `DOCKER_PASSWORD` secrets in GitHub repo settings.
  - Disable legacy GitHub Pages in `IPLoom/docs` repo settings.

---

## P3 — Tech Debt & Product Roadmap

### Tech Debt
- [x] **Migrate FastAPI lifespan**: Replaced deprecated `@app.on_event("startup")` / `@app.on_event("shutdown")` in `backend/app/main.py` with `lifespan` async context manager.
- [x] **Migrate Pydantic v2 `ConfigDict` & `model_dump`**: Replaced deprecated class-based `Config` and `.dict()` in `core/config.py`, `models/internet_schedules.py`, `models/internet_quotas.py`, `models/classification.py`, and `routers/classification.py`.
- [x] **Local dev script & compose cleanup**: Added `dev.sh` and removed obsolete `version: "3.9"` from `docker-compose.yml`.
- [x] **Reconcile UI framework direction**: Standardized on PrimeVue 4 + Tailwind (`ui/package.json`, `architecture.md`, `AGENTS.md`).
- [x] **Monochrome theme parity & UX pass** (ADR-012): PrimeVue preset/focus rings/indigo purge, `ErrorBanner` (Occupancy, Dashboard, Topology) + skeletons (Occupancy), aria-labels on icon buttons, Settings unsaved-changes modal, URL-synced Device filters, clickable Dashboard KPIs, keyboard nav in global search, `DeviceTable` badge decluttering, bulk device actions (Trust/Delete).
- [x] **Dedicated SSH workspace** (`/ssh`): multi-tab terminals, SSH key + OpenSSH cert auth, encrypted saved credentials, Device Details deep-link, `test_ssh_workspace.py`, recursive confirmed folder upload, and per-host remote (`localStorage`) + local (`IndexedDB`) folder persistence.
- [x] **VNC & RDP in SSH workspace** (`ADR-015`, `test_remote_profiles.py`, `rdpLauncher.test.js`): additive `SSH | VNC | RDP` filter pills on `/ssh`, `remote_profiles` encrypted shared credential store, in-browser `@novnc/novnc` VNC viewer with optional Paramiko `direct-tcpip` SSH tunneling + saved SSH password helper, and native RDP launcher (`.rdp` download + `rdp://` URI + Copy Password).
- [x] **Device Lifecycle & Stale Cleanup** (`/devices/lifecycle`, `test_device_lifecycle.py`): configurable `stale_device_days` threshold (default `20`, `0` = off) in Settings → General, `GET /api/v1/devices/lifecycle`, direct-link TopBar `X New · Y Stale` pill, fleet facts & age distribution, and bulk stale removal.
- [x] **UI Polish**: sleek global thin scrollbars (`ui/src/style.css`) and Settings pinned above the sidebar Collapse/Expand toggle (`Layout.vue`).
- [x] **Roadmap Features #1–#13** (`test_alerts_and_digest.py`, `test_roadmap_features.py`):
  - Outbound alert parity (`new_device`, `device_offline`/`device_recovered`, `dns_anomaly`) + Webhook upgrades (HMAC-SHA256 `X-IPLoom-Signature`, custom headers, transient retry, removed `ntfy`) + Daily/Weekly Network Digest (`services/digest.py`, `AlertsTab.vue`).
  - Device Notes/Tags/Groups (`routers/groups.py`, `EditDeviceModal.vue`), group-level schedules & shared quotas (`internet_schedules.py`, `internet_quotas.py`), and smart randomized-MAC merge suggestions (`GET /devices/merge-suggestions`, `DeviceLifecycle.vue`).
  - Homelab Service Uptime & TLS Cert Monitor (`routers/monitors.py`, `service_monitor.py`, `ServiceMonitorsPanel.vue`) + pure-`httpx` WAN Speedtest (`POST /wan/speedtest`, `WanHealthPanel.vue`).
  - IPAM overlay & IP conflict banner (`GET /devices/ipam`, `Occupancy.vue`), expanded diagnostics (`POST /tools/dns-lookup`, `POST /tools/port-check`, `wol_schedules`), Network Health Score (`GET /analytics/security/score`), DNS threat-feed cross-check (`services/dns_threat_feed.py`), nightly off-site backup for Google Drive/SFTP/WebDAV (`services/maintenance/offsite_backup.py`, `OffsiteBackupCard.vue`), and agentless SSH host telemetry (`POST /ssh/telemetry/{device_id}`).
- [ ] **UX follow-ups**: error/retry banners on remaining views (DeviceList, DeviceDetails, Logs), centralize PrimeVue `:pt` overrides, split `DeviceDetails`/`Settings`/`Analytics` into tab components.

### Mobile Application (Flutter)
- [ ] **Data Quota Parity**: Consumption progress bars and "Manual Unblock" override on mobile dashboard.
- [ ] **Schedule Management**: Touch-optimized heatmap for access windows.
- [ ] **Functional Quick Actions**: "Scan Now" and "Security Audit" triggers from mobile UI.
- [ ] **Dynamic Integration Status**: Sync AdGuard, OpenWrt, and MQTT status badges with live backend state.
- [ ] **Remote Connections (SSH / VNC / RDP)**: Reuse `/api/v1/ssh/*` and `/api/v1/remote/*` endpoints on mobile — launch `rdp://` (Windows App) and `vnc://` natively via `url_launcher` (plus optional in-app VNC via WS proxy/tunnel), copy saved encrypted passwords via `reveal-password`, and SSH via `dartssh2` + `xterm`.

### Future Enhancements
- [ ] **Native IPLoom MCP Server & Scoped API Tokens**: Expose read-only & opt-in action tools (device status, presence, WAN health, WoL, block/unblock, scan trigger) over MCP for Alberto Home Butler and AI assistants, backed by SHA-256 hashed scoped API tokens (`read` | `admin`) in `api_tokens`.
- [ ] **Theme Engine**: User-selectable accent themes (Indigo, Emerald, Rose).
- [ ] **Optional `guacd` sidecar for in-browser RDP**: Add opt-in `GUACD_HOST` integration for full in-browser RDP sessions when users enable the sidecar container (keeping core image slim).

---

## Completed (Verified in Codebase)

- [x] **Wave 0 — Core Runtime, Correctness & Data-Integrity Hardening**: Offloaded sync DuckDB queries in `scheduler.py` / `internet_schedules.py` / `internet_quotas.py`, targeted-drift 60s policy convergence, timezone-aware schedule evaluation (`zoneinfo`), N+1 upsert fix in `devices.py`, port-drift diff events in `scans.py`, rollup parity in `analytics.py`, parallel `integrations.js` status boot + Tailscale verified fix, removed hardcoded personal hostnames in `openwrt.py`.
- [x] **Wave 1 — Deep DNS Analysis & AdGuard Ingestion Upgrade** (`test_dns_deep_analytics.py`): AdGuard `older_than` pagination, `dns_logs.duckdb` schema expansion (`first_seen`, `etld1`, `subdomain_depth`, `domain_len`, `rcode`, `cached`, `upstream`, `client_proto`, `filter_rule`, hourly `nxdomain_queries`/`cached_queries`), stdlib `dns_analysis.py`, `/api/v1/analytics/dns/{health,new-domains,root-domains,anomalies}` endpoints, and `DnsHealthPanel`/`DnsAnomaliesPanel`/`DnsRootDomainsTable` UI panels in `Analytics.vue`.
- [x] **Wave 2 — Outbound Alerting & Drift Detection** (`test_waves_2_to_5.py`): `alert_channels` table, `services/alerting.py` (Webhook, Ntfy, Discord, Telegram + per-rule cooldowns + SSRF checks), `/api/v1/alerts/*`, wired into port-drift/quota/WAN/Tailscale events, and `AlertsTab.vue` in `Settings.vue`.
- [x] **Wave 3 — WAN & Gateway Health Monitor** (`test_waves_2_to_5.py`): `wan_health_history` table, async `wan_monitor.py` (TCP gateway+WAN probe, public IPv4 change & outage alerts), `/api/v1/wan/*`, and `WanHealthPanel.vue` in `Analytics.vue`.
- [x] **Wave 4 — Integration Depth** (`test_waves_2_to_5.py`): OpenWrt `/router-health` (CPU/RAM/uptime, WAN status, firewall port forwards), AdGuard `/rewrites` CRUD, Tailscale key expiry / routes / exit-node / update metadata, and MQTT `publish_device_telemetry` Home Assistant Discovery sensors.
- [x] **Wave 5 — Provider Abstractions & New Integrations** (`test_waves_2_to_5.py`): `BaseDNSProvider` & `BaseRouterProvider` ABCs, Pi-hole v6 client/router (`PiholeTab.vue`), and pure-stdlib SNMPv2c scanner (`POST /api/v1/tools/snmp-probe`).
- [x] **OpenWrt Block/Unblock & Policy Engine** (`policy.py`, OpenWrt firewall rules + conntrack flush, Admin Override)
- [x] **New Device Alert** (WebSocket push + TopBar badge + `new_only` filter)
- [x] **Security Center** (`Analytics.vue` Security tab + `/analytics/security/{untrusted,blocked,new-devices,risky-ports}`)
- [x] **WLAN Association Details from OpenWrt** (band classification, `wifi_signal_history`)
- [x] **Network Topology Map** (`routers/topology.py` + `views/Topology.vue`)
- [x] **P0–P2 Security, Feature & Stability Hardening** (CORS, SVG XSS block, MAC/nmap validation, secret masking, login rate limit, backup/restore, Docker hardening)
- [x] **Configurable Data Retention, Hourly Rollups, Checkpointing & Compaction** (`services/maintenance/{retention,compaction,scheduler}.py`, `POST /api/v1/system/{prune,compact}`, midnight maintenance sequence, 5 per-category retention settings + Compact DB UI in `Settings.vue`, `test_retention.py`)
