# IPLoom Project Backlog

Centralized backlog for all IPLoom repositories (`IPLoom-Home-Network-Management-System`, `iploom.github.io`, `Test-Suite`).

---

## P0 — Security & Hygiene

- [ ] **WebSocket auth parity**: Validate user existence and `is_active` in DB for `/api/v1/ssh/ws/{ip}` and `/api/v1/notifications/ws` (currently JWT-signature-only via query string).
- [ ] **SSH host-key handling**: Replace unconditional `paramiko.AutoAddPolicy()` in `backend/app/routers/ssh.py` with trust-on-first-use or explicit host-key confirmation.
- [x] **Untrack `backend/.env`**: Replaced tracked `backend/.env` with `backend/.env.example` (`backend/.env` kept locally and ignored).

---

## P1 — CI/CD & Test Coverage Gaps

- [ ] **Add CI test & build gates**: Update `.github/workflows/docker-publish.yml` (or add `ci.yml`) to run `Test-Suite` (`pytest`) and `ui` build (`npm run build`) before publishing Docker images.
- [ ] **Add UI test & lint tooling**: Configure Vitest + ESLint in `ui/package.json` (currently zero frontend tests or lint scripts).
- [ ] **Document & pin `Test-Suite`**: Add `README.md` and `requirements.txt` to `Test-Suite`.
- [ ] **API coverage for untested routers**:
  - `classification.py` (CRUD)
  - `discovery.py` (`/scan`, `/scan/stream`)
  - `events.py` (`/`, `/stats`, `/device/{id}`, `/count`, `/fidelity`)
  - `logs.py` (`GET`/`DELETE`) & `task_events.py` (`GET`)
  - `notifications.py` (REST list/unread-count/mark-read + WebSocket)
  - `topology.py` (`GET /`)
  - `assets.py` (valid upload, `GET`, `DELETE`)
  - `system.py` (`GET /constants`)
  - `mqtt.py` (`/status`, `/test`) & `ssh.py` (WebSocket auth rejection)
- [ ] **Fill partial test coverage**:
  - `internet_schedules.py`: API CRUD endpoints (only overnight unit helper is tested).
  - `internet_quotas.py`: `GET /status`, `DELETE`, `POST /reset`.
  - `analytics.py`: `/dns/*` and `/security/*` (`untrusted`, `blocked`, `new-devices`, `risky-ports`).
  - `devices.py`: `PUT`, `POST /onboard` happy path, `POST /{id}/lookup-vendor`, `GET /{id}/access-status`.
  - `integrations/*`: OpenWrt block/unblock/reserve/unreserve/data, Deco sync/signal-history/data, AdGuard protection/sync/data, Tailscale sync/devices CRUD.
  - `services/policy.py`: Priority resolution tests (Manual Override > Schedule > Quota).
  - `auth.py`: `POST /onboarding-complete`.

---

## P2 — Documentation Gaps (`iploom.github.io`)

- [ ] **Fix `DocViewer.vue` sidebar**: Add missing `tailscale_integration` and `mobile_app` entries to `menuItems` (both `.md` files exist in `docs/` but are hidden from navigation).
- [ ] **Fix & expand `docs/api_reference.md`**:
  - Fix incorrect/nonexistent paths: `PATCH /devices/{id}/status` -> OpenWrt block/unblock + `access-status`; `POST /scans/trigger` -> `POST /scans/`; `/classification/rules` -> `/classification/`; `GET /integrations/deco/nodes` -> `GET /integrations/deco/data`.
  - Document missing endpoints: Auth, Config, Events, Security Center analytics, Device export/import/onboard/lookup-vendor/access-status, OpenWrt DHCP reserve/unreserve, AdGuard protection/sync, System constants.
- [ ] **Update `docs/database_schema.md`**: Document remaining tables (`config`, `users`, `device_ports`, `scan_schedules`, `classification_rules`, `device_discovery_sources`, `vpn_nodes`, `integrations`, `wifi_signal_history`, `notifications`, `custom_assets`) plus separate DNS DB (`dns_domains`, `dns_logs`).
- [ ] **Add feature docs**: Security Center, Network Topology Map, Occupancy view, Custom Brand/Device Assets, SSH Terminal, System Backup/Restore, Notifications.
- [ ] **Expand `IPLoom-Home-Network-Management-System/README.md`**: Add quickstart, `docker-compose` snippet, and local dev setup (currently a 3-line stub).
- [ ] **Repo cleanup**:
  - Push pending commit (`11dc445`) in `iploom.github.io`.
  - Delete unused `DOCKER_USERNAME` / `DOCKER_PASSWORD` secrets in GitHub repo settings.

---

## P3 — Tech Debt & Product Roadmap

### Tech Debt
- [ ] **Migrate FastAPI lifespan**: Replace deprecated `@app.on_event("startup")` / `@app.on_event("shutdown")` in `backend/app/main.py` with `lifespan` async context manager.
- [ ] **Migrate Pydantic v2 `ConfigDict`**: Replace deprecated class-based `Config` in `core/config.py`, `models/internet_schedules.py`, `models/internet_quotas.py`, and `models/classification.py`.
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
