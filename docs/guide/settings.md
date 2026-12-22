# Settings & Maintenance

The **Settings** page (`/settings`) controls scanning behavior, integration credentials, device classification rules, custom brand assets, and DuckDB storage maintenance across five vertical tabs.

---

## 1. General Settings

Configure core system preferences (`/settings?tab=general`):
- **Device Lifecycle**: Configure **Stale Device Threshold (Days Offline)** (`stale_device_days`, default `20`, `0` = disable) to highlight long-offline devices in the Top Bar pill and **Device Lifecycle** (`/devices/lifecycle`) page.
- **System Timezone**: Searchable IANA timezone selector (e.g., `Asia/Kolkata`, `America/New_York`, `UTC`) with a one-click **Use Browser** button. Controls internet access schedules, nightly maintenance (`00:00` local time), and calendar analytics windows (`Yesterday`, `MTD`, `Last Month`, `YTD`). Takes effect immediately without restarting the container; leave blank to fall back to the `TZ` environment variable.
- **UI Appearance**: System-wide defaults such as hiding offline devices.

![Settings — General Configuration](../img/settings.png)

---

## 2. Discovery & Monitoring

Configure background LAN scanning, internet uplink checks, and homelab service monitors (`/settings?tab=monitoring`):
- **Automated Discovery**: Target CIDR subnet(s), scheduled scan interval, **Offline Grace Period (min)** (`0–60`, default `5`, `0` = instant offline), and live scan metrics (`Total Scans`, `Completed`, `Active Jobs`, `Last Discovery Run`).
- **WAN Monitoring & Auto Speedtest**: Single unified config card (`wan_monitor_config` via `GET/PUT /api/v1/wan/config`):
  - **Enable Background Probing** (default `on`), **Track Public IP** (every 30m via ipify), and **Probe Interval** (`15s`–`1h`, default `60s`).
  - **WAN Target Host / IP** (`1.1.1.1`), **WAN Target Port** (`443`), and optional **Gateway IP** (auto-detected if blank).
  - **Enable Automatic Speedtest** (default `on`) and **Speedtest Interval** (default **every 1 hour**).
  - On-demand **Probe Now** and **Run Speedtest** action buttons (kept out of Analytics for a clean read-only UI).
- **Homelab Service & TLS Monitors**: Create, manually probe, and delete HTTP(S), TCP port, and TLS certificate expiry monitors shown on **Analytics → Services**.
- **Public Status Page (`/status`)**: Optional toggle (`status_page_public`, default `off`) enabling unauthenticated access to `/status` for LAN/Tailscale viewing. Internal target URLs and IPs are omitted whenever accessed signed out.

![Settings — Discovery & Monitoring](../img/settings-monitoring.png)

---

## 2. Integrations Configuration

Configure, test, and toggle all five external integrations from `/settings?tab=integrations`. Each provider tab includes:
- Live connection status badge (`Connected` / `Disconnected`) and enable toggle.
- Masked credential inputs (`••••••`) so saved passwords and API keys are never exposed in plaintext.
- **Test** button to validate connectivity before saving, **Sync** for an immediate pull, and an expandable **Quick Setup** card with direct links to full documentation.

### OpenWrt Router
Configure LuCI JSON-RPC URL, credentials, polling interval, and optional wireless AP mode. See [OpenWrt Integration](../integrations/openwrt.md).

![Settings — OpenWrt Configuration](../img/settings-integrations.png)

### MQTT Broker
Configure broker host, port, credentials, and base topic for real-time presence publishing and Home Assistant auto-discovery. See [MQTT Broker](../integrations/mqtt.md).

![Settings — MQTT Configuration](../img/settings-mqtt.png)

### AdGuard Home
Configure AdGuard Home base URL, credentials, and DNS log sync interval. See [AdGuard Home](../integrations/adguard.md).

![Settings — AdGuard Home Configuration](../img/settings-adguard.png)

### Pi-hole v6
Configure Pi-hole v6 base URL, App Password, and sync interval to feed Deep DNS Analytics. See [Pi-hole v6](../integrations/pihole.md).

![Settings — Pi-hole v6 Configuration](../img/settings-pihole.png)

### TP-Link Deco Mesh
Configure the primary Deco gateway IP, admin password, and satellite polling interval. See [TP-Link Deco Mesh](../integrations/deco.md).

![Settings — TP-Link Deco Configuration](../img/settings-deco.png)

### Tailscale VPN
Configure your Tailscale API key (`tskey-api-...`), tailnet name, and sync interval. See [Tailscale VPN](../integrations/tailscale.md).

![Settings — Tailscale Configuration](../img/settings-tailscale.png)

---

## 3. Outbound Alert Channels & Scheduled Digest

Configure proactive out-of-band alerting (`/settings?tab=alerts`) so critical network events and scheduled summaries reach you immediately:

- **Supported Providers**:
  - **Generic Webhook** — structured JSON `POST` (ready for **Alberto Home Butler**, Home Assistant, or custom receivers) with optional **Signing Secret** (sends both `X-IPLoom-Secret` and HMAC-SHA256 `X-IPLoom-Signature: sha256=<hex>`), **Custom Headers** (e.g. `Authorization: Bearer ...`), and automatic transient retry on `5xx`/network errors.
  - **Discord** Webhook (formatted embeds).
  - **Telegram** Bot API (`bot_token` + `chat_id`).
- **Subscribed Events**: New Untrusted Device (`new_device`), Watched Device Offline / Back Online (`device_offline` / `device_recovered`), Port Drift Detected (`port_drift`), Data Quota Exceeded (`quota_exceeded`), WAN Outage / Recovery (`wan_down` / `wan_recovered`), Public IP Changed (`wan_ip_changed`), High-Severity DNS Anomaly (`dns_anomaly`), Tailscale Key Expiring (`tailscale_key_expiry`), Homelab Service Down / Recovered / TLS Cert Expiring (`service_down` / `service_recovered` / `tls_cert_expiring`), and Network Digest Report (`network_digest`).
- **Scheduled Network Digest**: Push a daily or weekly summary (devices online/new/stale, WAN uptime & latency, DNS queries/block %, top traffic consumers, port drift) with both human-readable text and structured `details` JSON to any channel subscribed to `network_digest`. Includes an on-demand **Send Now** trigger.
- **Cooldown Deduplication**: Per-channel cooldown window (`cooldown_seconds`) prevents alert storms on flapping links.

![Settings — Outbound Alert Channels & Network Digest](../img/settings-alerts.png)

---

## 4. Port Lookup & Classification Rules

Manage built-in and custom device classification rules (`/settings?tab=lookup`). Rules match devices by hostname regex, MAC vendor regex, and open TCP ports to automatically assign icons and categories. See [Device Classification](../features/device-classification.md) for rule evaluation logic.

![Settings — Classification & Port Lookup Rules](../img/settings-classification.png)

Click **Add Rule** (or the pencil icon on any rule) to open the interactive rule editor with icon picker and priority control:

![Add / Edit Classification Rule Modal](../img/classification-rule-modal.png)

---

## 5. Custom Assets (Brands & Device Icons)

Personalize device visuals (`/settings?tab=assets`) by uploading custom brand logos or device category icons:
- Filter by **All**, **Brand Logos**, or **Device Icons**, and search by asset name.
- Supported formats: `PNG`, `JPG`, `WEBP`, `GIF`, `ICO` (up to **2 MB**; SVG is blocked for security).

![Settings — Custom Assets Gallery](../img/settings-assets.png)

Click **Upload Asset** to drag-and-drop or browse for a new logo/icon:

![Upload Custom Asset Modal](../img/asset-upload-modal.png)

---

## 6. Storage, Data Retention & Off-Site Backup

Keep DuckDB storage bounded and protected against SD-card failure (`/settings?tab=storage`):
- **Live Storage Metrics**: Inspect current disk usage for `final_scanner.duckdb`, `dns_logs.duckdb`, and available host disk space.
- **Data Retention Windows**: Customize retention days for scans, status history, traffic/Wi-Fi telemetry, DNS logs, notifications (`0` disables pruning), plus **WAN Probes (d)** (default `30`, `1–365`) and **Speedtests (d)** (default `90`, `1–730`).
- **On-Demand Prune & Compact**: Run batched retention rollups/pruning or trigger `COPY FROM DATABASE` compaction to physically shrink `.duckdb` files on disk.
- **Nightly Off-Site Backup**: Ship a checkpointed DuckDB snapshot (`iploom-YYYY-MM-DD.duckdb`) nightly after compaction to **Google Drive** (OAuth2 with least-privilege `drive.file` scope), **SFTP** (verified against `/data/ssh_known_hosts` — trust the server once in `/ssh`), or **WebDAV**, with Fernet-encrypted credentials, automatic rotation (`keep_last`), and an on-demand **Back Up Now** button.
- **Local Backup & Restore**: Download a full DuckDB backup snapshot or upload a backup file to restore.

For retention config keys, hourly rollups, and the nightly 00:00 maintenance pipeline, see [Database Schema — Data Retention, Rollups & Compaction](../developer/database-schema.md#data-retention-rollups-compaction).

![Settings — Storage, Data Maintenance & Off-Site Backup](../img/settings-storage.png)
