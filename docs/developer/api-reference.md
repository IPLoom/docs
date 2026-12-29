# API Reference

The IPLoom Backend provides a standard REST API (v1) for management and monitoring. By default, the API is accessible at `http://{host}:8000/api/v1`.

## Documentation (Swagger)

A live, interactive Swagger UI is available at:
`http://{host}:8000/docs`

![Interactive Swagger API Documentation](../img/api-swagger.png)

## Core Endpoints

### Auth
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/auth/setup-status` | Check if initial admin registration and onboarding are complete (public). |
| `POST` | `/auth/register` | Register the first admin account (locked once a user exists). |
| `POST` | `/auth/login` | Authenticate with OAuth2 password form and receive a Bearer JWT. |
| `GET` | `/auth/me` | Return current authenticated user profile. |
| `POST` | `/auth/onboarding-complete` | Mark first-run onboarding as completed. |

### Config
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/config/discover` | Return cached network subnet discovery results (public pre-onboarding; requires Bearer auth after onboarding is completed). |
| `GET` | `/config/` | List all system config keys (sensitive values masked as `******`). |
| `GET` | `/config/{key}` | Get a specific config key. |
| `PUT` | `/config/{key}` | Update a single config key. |
| `POST` | `/config/` | Bulk-update multiple config keys. |

### Devices
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/devices/` | List discovered devices (paginated, filterable by `status`, `device_type`, `tag`, `group_id`, `search`; `global_stats` includes `stale_count` and `stale_days`). |
| `GET` | `/devices/lifecycle` | Return new (7d / 24h) and stale (`offline >= stale_device_days`) devices plus fleet age distribution, randomized MAC counts, and highlights. |
| `GET` | `/devices/merge-suggestions` | Detect likely duplicate device pairs caused by rotated/randomized MAC addresses. |
| `GET` | `/devices/ipam` | Return IPAM overlay: static/reserved IPs, IP conflicts (multiple MACs on one IP), and DHCP pool hints. |
| `GET` | `/devices/{id}` | Get detailed metadata for a specific device, including notes, tags, group, ports, traffic history, and linked `vpn_nodes`. |
| `PATCH` | `/devices/{id}` | Partially update device settings (display name, trust status, type, etc.). |
| `PUT` | `/devices/{id}` | Update device fields. |
| `POST` | `/devices/{id}/merge` | Merge a duplicate `source_id` device into `{id}` (re-points history, ports, quotas, schedules, `vpn_nodes`, and DNS logs, then deletes source). |
| `DELETE` | `/devices/{id}` | Remove a device from the inventory. |
| `DELETE` | `/devices/` | Factory reset — remove all devices from the inventory. |
| `GET` | `/devices/{id}/access-status` | Get resolved internet access/policy status (manual, schedule, quota). |
| `GET` | `/devices/{id}/upstream-history` | List chronological upstream/roaming transitions for a device (`limit` 1–200, default 50) with resolved parent names. |
| `POST` | `/devices/onboard` | Manually onboard a device by IP/MAC. |
| `POST` | `/devices/{id}/lookup-vendor` | Run on-demand OUI vendor lookup for a device. |
| `GET` | `/devices/export/json` | Export device inventory as JSON. |
| `POST` | `/devices/import/json` | Import device inventory from JSON. |

### Discovery & Scans
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/scans/` | List historical scan logs (paginated). |
| `POST` | `/scans/` | Manually initiate a new network scan. |
| `GET` | `/scans/gist` | Get latest scan summary gist. |
| `POST` | `/scans/discovery` | Trigger a discovery scan job. |
| `GET` | `/scans/{id}` | Get results of a specific scan. |
| `POST` | `/discovery/scan` | Trigger a high-speed subnet discovery scan (returns list). |
| `GET`/`POST` | `/discovery/scan/stream` | Stream subnet discovery scans in real-time as devices are found. |

### Classification Rules
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/classification/` | List all classification rules. |
| `POST` | `/classification/` | Create a new custom rule. |
| `PUT` | `/classification/{id}` | Update an existing rule. |
| `DELETE` | `/classification/{id}` | Delete a custom rule. |

### Events
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/events/` | List recent device online/offline status events. |
| `GET` | `/events/stats` | Aggregated event statistics. |
| `GET` | `/events/count` | Total event count. |
| `GET` | `/events/device/{id}` | Event history for a specific device. |
| `GET` | `/events/device/{id}/count` | Event count for a specific device. |
| `GET` | `/events/device/{id}/fidelity` | Presence/uptime fidelity metrics for a device. |

### Custom Brand & Device Assets
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/assets` | List uploaded custom assets (brand logos or device icons). |
| `POST` | `/assets/upload` | Upload new raster logo or icon asset (multipart Form-data; PNG/JPG/WEBP/GIF/ICO only, SVG blocked, 2MB max). |
| `DELETE` | `/assets/{id}` | Remove custom asset from server storage and database. |

### Integrations
*(Manual sync endpoints `POST /integrations/*/sync` return `409 Conflict` if a sync for that integration is already running.)*

- **OpenWrt**:
  - `/integrations/openwrt/config` (`GET`/`POST`): Read or save OpenWrt credentials
  - `/integrations/openwrt/verify` (`POST`): Test OpenWrt ubus/SSH connectivity
  - `/integrations/openwrt/sync` (`POST`): Trigger DHCP/ARP/Wi-Fi sync
  - `/integrations/openwrt/data` (`GET`): Fetch live router/client integration data
  - `/integrations/openwrt/devices/{mac}/block` & `/unblock` (`POST`): Block or unblock a device
  - `/integrations/openwrt/devices/{mac}/reserve` & `/unreserve` (`POST`): Add or remove static DHCP lease reservation
- **AdGuard**:
  - `/integrations/adguard/config` (`GET`/`POST`): Config operations
  - `/integrations/adguard/verify` (`POST`) & `/sync` (`POST`): Verify connection and sync DNS logs
  - `/integrations/adguard/protection` (`POST`): Toggle global DNS protection
  - `/integrations/adguard/data` (`GET`): Fetch AdGuard status and stats
  - `/integrations/adguard/rules` (`POST`): Add, block, or remove AdGuard custom filtering rules dynamically
- **TP-Link Deco**:
  - `/integrations/deco/config` (`GET`/`POST`): Read or save Deco gateway connection credentials
  - `/integrations/deco/verify` (`POST`): Validate administrator login handshake with Deco primary node
  - `/integrations/deco/sync` (`POST`): Trigger background satellite and client topology synchronization
  - `/integrations/deco/data` (`GET`): Fetch discovered mesh nodes and client topology
  - `/integrations/deco/signal-history/{device_id}` (`GET`): Fetch Wi-Fi RSSI signal strength history for a device
- **Tailscale**:
  - `/integrations/tailscale/config` (`GET`/`POST`): Read or save API key configuration and sync intervals
  - `/integrations/tailscale/verify` (`POST`): Verify Tailscale API key permissions
  - `/integrations/tailscale/sync` (`POST`): Run immediate background synchronization of vpn nodes
  - `/integrations/tailscale/devices` (`GET`): List all imported Tailscale VPN overlay nodes with linked LAN device info
  - `/integrations/tailscale/devices/{id}` (`PATCH`/`DELETE`): Update VPN node trust status, link/unlink `device_id`, or remove the node
- **MQTT**:
  - `/mqtt/status` (`GET`): Broker configuration status
  - `/mqtt/test` (`POST`): Test MQTT broker connectivity

### Analytics & Monitoring
- **Overview & Traffic**: `GET /analytics/summary`, `/analytics/traffic`, `/analytics/top-devices`, `/analytics/usage-details`, `/analytics/distribution`, `/analytics/category-usage`, `/analytics/heatmap`
- **Security Center**: `GET /analytics/security/untrusted`, `/analytics/security/blocked`, `/analytics/security/new-devices`, `/analytics/security/risky-ports`
- **DNS Analytics**: `GET /analytics/dns/stats`, `/analytics/dns/traffic`, `/analytics/dns/top-domains`, `/analytics/dns/top-clients`, `/analytics/dns/query-types`, `/analytics/dns/risky-devices`, `/analytics/dns/logs`, `/analytics/dns/logs/{device_id}`
- **Topology**: `GET /topology/` (Retrieve physical node-link graph data representing gateways, mesh APs, and endpoints)
- **System Logs**: `GET`/`DELETE` `/logs/` (Retrieve paginated/filtered system activity logs or clear log history)
- **Task Events**: `GET /task-events/` (Poll chronological progress reports and status levels of running background workers)

### SSH Workspace & Terminal
- **WebSocket Shell**: `/ssh/ws/{ip}` (`WebSocket`): Interactive terminal proxy supporting password auth, PEM/OpenSSH private keys (+ optional passphrase and OpenSSH certificate), or server-side decrypted `profile_id` / `key_id`, with TOFU host-key verification.
- **SSH Candidates**: `GET /ssh/candidates` (List devices with SSH port open or saved SSH profiles)
- **SSH Keys Vault**: `GET` / `POST` `/ssh/keys`, `DELETE /ssh/keys/{key_id}` (Store Fernet-encrypted private keys & certificates; responses return metadata and SHA-256 fingerprints only — never raw secrets)
- **Saved Host Profiles**: `GET` / `PUT` `/ssh/profiles`, `DELETE /ssh/profiles/{profile_id}` (Opt-in per-host saved username, auth type, key reference, or Fernet-encrypted password)
- **Quick Command Snippets**: `GET` / `POST` `/ssh/snippets`, `DELETE /ssh/snippets/{snippet_id}` (Manage reusable one-click shell commands)
- **Session-Scoped SFTP**: `GET /ssh/sftp/{session_id}/list`, `GET /ssh/sftp/{session_id}/download`, `POST /ssh/sftp/{session_id}/upload`, `POST /ssh/sftp/{session_id}/mkdir`, `POST /ssh/sftp/{session_id}/rename`, `POST /ssh/sftp/{session_id}/chmod`, `DELETE /ssh/sftp/{session_id}` (Reuses the active authenticated SSH session; enforces user ownership and 64 KB streamed transfers)

### VNC & RDP Remote Access (`/remote`)
- **Remote Candidates**: `GET /remote/candidates?protocol=vnc|rdp` (List devices with VNC `5900–5909`/`vnc`/`rfb` or RDP `3389`/`ms-wbt-server`/`rdp` open, plus saved `remote_profiles` and matching `ssh_profiles` metadata for VNC tunneling)
- **Saved Remote Profiles**: `GET` / `PUT` `/remote/profiles`, `DELETE /remote/profiles/{profile_id}` (Workspace-shared VNC/RDP credentials; passwords Fernet-encrypted and never returned in list responses)
- **Reveal Saved Password**: `POST /remote/profiles/{profile_id}/reveal-password` (Explicit authenticated decrypt for VNC auth or RDP Copy Password) and `POST /remote/ssh-profiles/{ssh_profile_id}/reveal-password` (Optional helper for OS/PAM-auth VNC servers when the matching SSH profile uses password auth)
- **WebSocket VNC Proxy**: `/remote/ws/vnc?ip=&port=&token=&ssh_profile_id=` (`WebSocket`): Authenticated binary WS↔TCP relay (`verify_ws_token()`, close `1008` on invalid token/IP) supporting direct TCP or optional Paramiko `direct-tcpip` SSH tunneling.

### Network Diagnostics Tools
- **Wake-on-LAN**: `POST /tools/wol` (`{ mac, broadcast?, port? }`): Broadcasts a 102-byte UDP Wake-on-LAN magic packet.
- **ICMP Ping**: `POST /tools/ping` (`{ ip, count? }`): Runs a bounded (`1–5` packet) ICMP ping and returns `reachable`, `packet_loss_pct`, and `min/avg/max_ms`.

### Notifications
- **List Notifications**: `GET /notifications` (Fetch recent notifications log with limit and read filters)
- **Unread Count**: `GET /notifications/unread-count` (Get count of unread alert notifications)
- **Mark Read**: `POST /notifications/mark-read` (Mark specific alerts or all alerts as read)
- **Real-time Notifications**: `/notifications/ws` (`WebSocket`): Stream notification events to clients in real-time.

### Internet Quotas
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/internet-quotas/devices/{id}` | Get quota configuration for a device. |
| `POST` | `/internet-quotas/devices/{id}` | Set or update a data quota policy. |
| `DELETE` | `/internet-quotas/devices/{id}` | Remove a quota policy. |
| `POST` | `/internet-quotas/devices/{id}/reset` | Manually reset current usage to zero. |

### Internet Schedules
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/internet-schedules/devices/{id}/schedules` | List all schedules for a device. |
| `POST` | `/internet-schedules/devices/{id}/schedules` | Create a new recurring block window. |
| `PATCH` | `/internet-schedules/schedules/{id}` | Update or toggle an existing schedule. |
| `DELETE` | `/internet-schedules/schedules/{id}` | Delete a schedule. |

### System Backup, Restore, Maintenance & Constants
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/system/backup` | Download a DuckDB database backup file. |
| `POST` | `/system/restore` | Upload and restore a DuckDB database backup file (streamed to temp file with 512 MB cap and read-only DuckDB validation before atomic swap). |
| `GET` / `PUT` | `/system/offsite-backup` | Read or configure nightly off-site backup target (Google Drive OAuth2, SFTP, or WebDAV; secrets Fernet-encrypted and masked). |
| `POST` | `/system/offsite-backup/run` | Trigger an immediate off-site DuckDB snapshot upload. |
| `GET` | `/system/storage` | Return current main DB, DNS DB, and free disk sizes in bytes. |
| `POST` | `/system/prune` | Trigger background hourly rollups, batched retention pruning, and WAL checkpoints (`202 Accepted`, `409` if maintenance is already running). |
| `GET` | `/system/prune/status` | Poll progress and deleted row counts of the background prune job. |
| `POST` | `/system/compact` | Trigger background DuckDB compaction via `COPY FROM DATABASE` + atomic swap to reclaim disk space (`202 Accepted`, `409` if busy, `507` if disk space is too low). |
| `GET` | `/system/compact/status` | Poll progress and reclaimed bytes of the background compaction job. |
| `GET` | `/system/constants` | Return device types, icon mappings, and brand/device asset registries. |

### Groups, Service Monitors, Diagnostics, Alerts & Telemetry
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` / `POST` / `PUT` / `DELETE` | `/groups/`, `/groups/{id}` | Manage device groups / household owners, assign devices (`/groups/{id}/devices`), group schedules (`/groups/{id}/schedules`), and shared quotas (`/groups/{id}/quota`). |
| `GET` / `POST` / `PUT` / `DELETE` | `/monitors/`, `/monitors/{id}` | Manage HTTP(S), TCP, and TLS certificate uptime monitors; trigger on-demand check via `POST /monitors/{id}/probe`. |
| `POST` / `GET` | `/wan/speedtest`, `/wan/speedtests` | Run lightweight `httpx` WAN speedtest (download/upload Mbps, idle/loaded latency, jitter) and list history. |
| `POST` | `/tools/dns-lookup` | Compare local vs. upstream (`1.1.1.1`) DNS resolution to detect blocks or rewrites. |
| `POST` | `/tools/port-check` | Fast async TCP connect check for up to 10 ports on a target IP. |
| `GET` / `POST` / `DELETE` | `/tools/wol-schedules` | Manage recurring scheduled Wake-on-LAN jobs. |
| `GET` | `/analytics/security/score` | Compute 0–100 Network Health Score (`A`–`D` grade) with weighted remediation deductions. |
| `POST` | `/analytics/dns/threat-feed/refresh` | Refresh cached Abuse.ch URLhaus threat domains in `dns_logs.duckdb`. |
| `GET` / `PUT` / `POST` | `/alerts/digest`, `/alerts/digest/send` | Configure and trigger Daily/Weekly Network Digest reports to Webhook, Discord, or Telegram channels. |
| `POST` | `/ssh/telemetry/{device_id}` | Collect read-only Linux/RPi/NAS host telemetry (CPU load, RAM, disk, uptime, Docker containers) via saved SSH profile. |

## Authentication

All protected API endpoints require a **Bearer JWT Token** in the `Authorization` header. You can obtain a token by authenticating via the `/auth/login` endpoint. Login attempts are rate-limited (`429 Too Many Requests`), and deactivated accounts are rejected (`403 Forbidden`). Sensitive config values returned by `/config/` and `/integrations/tailscale/config` are masked as `******`.

```bash
Authorization: Bearer <your_jwt_token>
```

## Data Formats

All API requests and responses use **JSON**. Timestamps are returned in **ISO 8601** format (UTC). Paginated and history endpoints enforce explicit `Query(ge=1, le=...)` validation bounds on `page`, `limit`, and window parameters (`422 Unprocessable Entity` when out of range).
