# IPLoom Project Backlog

Centralized backlog for all IPLoom repositories (`IPLoom-Home-Network-Management-System`, `docs`, `Test-Suite`).

---

## P0 — Security & Hygiene

- [x] **WebSocket auth parity**: Shared `verify_ws_token` in `backend/app/core/auth.py` validates user existence and `is_active` in DB for `/api/v1/ssh/ws/{ip}` and `/api/v1/notifications/ws`.
- [ ] **SSH host-key handling**: Replace unconditional `paramiko.AutoAddPolicy()` in `backend/app/routers/ssh.py` with trust-on-first-use or explicit host-key confirmation.
- [x] **Untrack `backend/.env`**: Replaced tracked `backend/.env` with `backend/.env.example` (`backend/.env` kept locally and ignored).

---

## P1 — CI/CD & Test Coverage Gaps

- [x] **Add CI test & build gates**: Added `test` job in `.github/workflows/docker-publish.yml` running `Test-Suite` (`pytest`) + `ui` (`npm ci && npm run build`) on push/PR before publishing to GHCR.
- [ ] **Add UI test & lint tooling**: Configure Vitest + ESLint in `ui/package.json` (currently zero frontend tests or lint scripts).
- [x] **Document & pin `Test-Suite`**: Added `README.md` and `requirements.txt` to `Test-Suite`.
- [x] **API coverage for untested routers** (`test_coverage_gaps.py`):
  - `classification.py` (CRUD), `events.py`, `logs.py`, `task_events.py`, `notifications.py` (REST + WS), `topology.py`, `assets.py` (upload/list/delete), `system.py` (`/constants`), `mqtt.py` (`/status`), `ssh.py` (WS auth).
  - Remaining: `discovery.py` (`/scan`, `/scan/stream`), `mqtt.py` (`/test`).
- [ ] **Fill remaining partial test coverage**:
  - Completed in `test_coverage_gaps.py`: `internet_schedules.py` CRUD, `internet_quotas.py` (`/status`, `/reset`, `DELETE`), `analytics.py` (`/security/*`, `/dns/*`), `devices.py` (`PUT`, `/onboard`, `/access-status`), `auth.py` (`/onboarding-complete`), `integrations/*` data endpoints, `services/policy.py` priority resolution.
  - Remaining: `devices.py` (`/lookup-vendor`), `integrations/*` mutating action endpoints (OpenWrt block/reserve, Deco/AdGuard/Tailscale sync).

---

## P2 — Documentation Gaps (`IPLoom/docs` / Read the Docs)

- [x] **Migrate docs to Read the Docs (MkDocs Material)**: Replaced custom Vue `DocViewer.vue` / GitHub Pages with `.readthedocs.yaml` + `mkdocs.yml`, organized docs into `getting-started/`, `features/`, `integrations/`, `developer/`, and wired integration setup guides + RTD links into IPLoom UI (`Settings.vue`, `Integrations.vue`).
- [x] **Fix & expand `docs/developer/api-reference.md`**: Fixed drifted paths and documented Auth, Config, Events, Security Center, Device actions, OpenWrt/AdGuard/Deco/MQTT endpoints, and System constants.
- [x] **Update `docs/developer/database-schema.md`**: Documented remaining 11 tables + separate `dns_db` (`dns_domains`, `dns_logs`).
- [ ] **Add feature docs**: Security Center, Network Topology Map, Occupancy view, Custom Brand/Device Assets, SSH Terminal, System Backup/Restore, Notifications.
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
- [ ] **Reconcile UI framework direction**: `ui/package.json` uses PrimeVue 4 + Tailwind, while legacy backlog listed Vuetify 3 migration — decide and standardize on one component library.

### Mobile Application (Flutter)
- [ ] **Data Quota Parity**: Consumption progress bars and "Manual Unblock" override on mobile dashboard.
- [ ] **Schedule Management**: Touch-optimized heatmap for access windows.
- [ ] **Functional Quick Actions**: "Scan Now" and "Security Audit" triggers from mobile UI.
- [ ] **Dynamic Integration Status**: Sync AdGuard, OpenWrt, and MQTT status badges with live backend state.

### Future Enhancements
- [ ] **Dynamic DNS (DDNS) Status**: Monitor and update public-facing IP status for remote access.
- [ ] **Theme Engine**: User-selectable accent themes (Indigo, Emerald, Rose).
- [ ] **Enrich MQTT Home Assistant Sensors**: Publish `deco_node`, Wi-Fi band, RSSI, OpenWrt speed rates, quota limits, and active block schedules alongside `online`/`offline` status.

---

## Completed (Verified in Codebase)

- [x] **OpenWrt Block/Unblock & Policy Engine** (`policy.py`, OpenWrt firewall rules + conntrack flush, Admin Override)
- [x] **New Device Alert** (WebSocket push + TopBar badge + `new_only` filter)
- [x] **Security Center** (`Analytics.vue` Security tab + `/analytics/security/{untrusted,blocked,new-devices,risky-ports}`)
- [x] **WLAN Association Details from OpenWrt** (band classification, `wifi_signal_history`)
- [x] **Network Topology Map** (`routers/topology.py` + `views/Topology.vue`)
- [x] **P0–P2 Security, Feature & Stability Hardening** (CORS, SVG XSS block, MAC/nmap validation, secret masking, login rate limit, backup/restore, Docker hardening)
- [x] **Configurable Data Retention, Hourly Rollups, Checkpointing & Compaction** (`services/maintenance/{retention,compaction,scheduler}.py`, `POST /api/v1/system/{prune,compact}`, midnight maintenance sequence, 5 per-category retention settings + Compact DB UI in `Settings.vue`, `test_retention.py`)
