# Dashboard & Devices

The **Dashboard** and **Devices** views are the primary operational workspaces in IPLoom, combining real-time LAN telemetry, global search, alert notifications, full device inventory controls, and web-based SSH access.

---

## Global Top Bar, Search & Notifications

The top navigation bar is persistent across every screen and provides:

- **Global Command Search (`Ctrl+K` / `⌘+K`)**: Instantly jump to any device by hostname, display name, IP, MAC address, or vendor, or navigate directly to a page.
- **Integration Status Pills**: Live color-coded indicators for **OpenWrt**, **AdGuard Home**, **TP-Link Deco**, **Tailscale**, and **MQTT** — green means healthy, amber/red highlights sync errors.
- **Live WebSocket & Integration Health Indicator**: Confirms real-time push updates are connected (`/api/v1/notifications/ws`) and turns **amber/red** with a `· N stale` count if any enabled integration's last successful sync goes stale or errors. Clicking opens a popover showing exact sync age and health badge.
- **New & Stale Lifecycle Pill**: Displays live counts (`X New · Y Stale`) for devices discovered in the last 24 hours and offline devices exceeding your configured stale threshold (default `20` days). Clicking the pill navigates directly to **Device Lifecycle** (`/devices/lifecycle`).
- **Notifications Bell**: Displays unread alert badges for newly discovered devices, policy triggers, and integration warnings.
- **Theme Toggle**: Switch between Light and Dark themes (persisted in browser `localStorage`).

![Global Command Search (Ctrl+K)](../img/command-palette.png)

![Real-Time Notifications Panel](../img/notifications-panel.png)

---

## Dashboard

The **Dashboard** (`/`) aggregates live LAN health into four top-level KPI cards and three interactive charts:

| Widget | What It Shows |
| :--- | :--- |
| **Devices Online** | Active vs. total discovered devices, brand count, and offline count. |
| **Network Trust** | Percentage of trusted devices, untrusted device alert pill, and total audited open ports. |
| **Traffic (24h)** | Aggregate download/upload throughput over the last 24 hours (requires [OpenWrt](../integrations/openwrt.md)). |
| **DNS Queries (24h)** | Total DNS queries, block percentage, and top querying client (requires [AdGuard Home](../integrations/adguard.md)). |
| **Network Throughput** | 24-hour time-series area chart comparing Download vs. Upload volume. |
| **Device Types** | Donut chart breaking down your inventory by classified device category. |
| **DNS Security Pulse** | 24-hour timeline comparing Passed vs. Blocked DNS requests. |
| **Service & WAN Uptime (30d)** | Full-width Uptime-Kuma-style daily bars for internet uplink and enabled homelab service monitors. |
| **Top Apps (24h)** | Ranked friendly app buckets inferred from DNS queries with estimated active windows and blocked counts. |

Use the **WAN status pill** (showing live WAN RTT and 24-hour uptime, linking directly to **Analytics → WAN**) and refresh button in the top-right corner to monitor uplink health or refresh all widgets. A compact stale/error integration banner appears automatically at the top of the Dashboard whenever an enabled integration lags behind its expected sync window.

![IPLoom Dashboard Overview](../img/dashboard.png)

---

## Device Inventory

The **Devices** page (`/devices`) is your complete hardware ledger.

### Summary & Filtering
- **Summary Strip**: Quick counts for Total Devices, Online, Offline, and Top Vendor.
- **Search & Filters**: Filter in real time by text (name, IP, MAC, vendor), **Status** (`Online` / `Offline`), or **Device Type** (`IoT`, `Server`, `Router/Gateway`, `Mobile`, etc.).
- **Column Sorting**: Sort by Device Name, Network Info, Activity, Open Ports, Type, or Last Seen.

### Toolbar Actions
- **Groups**: Manage household/logical device groups and shared data quotas (`GroupsManagerModal`).
- **Find New (Radar Discovery)**: Opens the live streaming subnet scanner (`/api/v1/discovery/scan/stream`) to sweep a subnet and selectively onboard newly discovered hosts without cluttering your database.
- **Scan Network**: Triggers a full background discovery and enrichment cycle.
- **Export / Import JSON**: Back up or migrate your device metadata, display names, and trust flags as JSON.
- **Row Actions**: Trust/approve untrusted devices, toggle manual internet blocking, edit device metadata, or remove stale entries.

![Device Inventory List](../img/devices.png)

### Live Subnet Discovery (Radar)
Click **Find New** on the Devices toolbar to launch the streaming subnet discovery modal. Devices appear progressively as ARP/ping responses arrive and can be onboarded individually.

![Live Subnet Discovery Modal](../img/discovery-modal.png)

### Device Lifecycle & Stale Cleanup
Navigate to `/devices/lifecycle` (or click the **New / Stale** pill in the Top Bar) to review recent arrivals and clean up long-offline devices:
- **KPI Strip**: New arrivals (24h / 7d), Stale devices (`≥ N` days offline), Randomized MAC count (locally-administered MACs common on guest phones), and Average Fleet Age with trust percentage.
- **Fleet Facts & Age Distribution**: Highlights your oldest Network Veteran, Latest Arrival, Longest Ghost, Top Stale Sources, and a visual age distribution (`< 24h`, `1–7d`, `7–30d`, `30–90d`, `90d+`).
- **Actionable Tabs**: Bulk-select and remove stale offline devices (with confirmation modal) or trust/inspect/remove newly discovered devices from the last 7 days. Configure the offline threshold (`stale_device_days`, default `20`, `0` = off) in **Settings → General → Device Lifecycle**.
- **Smart Randomized-MAC Merge Suggestions**: Automatically detects likely duplicate device pairs caused by rotated Private Wi-Fi MAC addresses (same normalized hostname / device type / vendor) and offers one-click **Merge** to consolidate history.

![Device Lifecycle — Fleet Facts, Age Distribution & Stale Cleanup](../img/device-lifecycle.png)

---

## Device Details

Click any device in the inventory to open `/devices/{id}`, structured into three tabs.

### 1. Overview Tab
Provides complete identity and live telemetry for the selected host:
- **Device Identification**: Editable display name, hostname, classification type, brand logo, vendor (with on-demand OUI lookup), MAC address, IP address, Static/Dynamic IP management, plus custom **Notes**, **Tags**, and **Group / Household Owner** assignment (supporting shared group schedules and shared data quotas via `/api/v1/groups/*`).
- **Quick Diagnostics (Live Ping, Wake-on-LAN, SNMPv2c, Ports / DNS)**: Click **Ping** to open the **Live Ping** modal (continuous 1s ICMP monitor with real-time latency area chart, Sent/Recv, Loss %, Min/Avg/Max/Jitter stats, and scrollable reply log), send a **Wake (WoL)** UDP magic packet (or schedule recurring WoL jobs via `/api/v1/tools/wol-schedules`), click **Ports / DNS** for quick TCP port checks (`/api/v1/tools/port-check`) and local-vs-upstream DNS diffs (`/api/v1/tools/dns-lookup`), or open **SNMP** to query `sysName`/`sysDescr`/`sysUpTime`, interface operational status, and switch Bridge MIB MAC-to-port tables.
- **Host Telemetry (SSH)**: On the Overview sidebar, click **Poll SSH** inside the **Host Telemetry (SSH)** card to collect live CPU load, memory %, root disk %, uptime, and running Docker containers (`POST /api/v1/ssh/telemetry/{device_id}`) using saved SSH credentials (validates host keys against `/data/ssh_known_hosts` — trust the host once in `/ssh`).
- **Watch Uptime Toggle**: Click **Watch** in the device header to subscribe the device to outbound `device_offline` alerts via [Alert Channels](settings.md#3-outbound-alert-channels).
- **Availability & Uptime Fidelity**: Visual timeline showing online/offline periods, current streak, and average downtime.
- **Open Ports & Deep Audit**: Lists discovered TCP ports and service banners; click **Deep Audit** to scan the top 1,000 common ports on demand.
- **Traffic & DNS Counters**: 24-hour bandwidth sparklines and AdGuard query/block summaries when integrations are enabled.

![Device Details — Overview Tab](../img/device-details.png)

![Live Ping Modal — Real-Time Latency Chart & ICMP Log](../img/device-ping-modal.png)

### 2. Network & Security Tab
Focuses on deeper network telemetry and security posture:
- **Wi-Fi & Mesh Telemetry**: Connected Deco satellite node or OpenWrt AP, frequency band (`2.4GHz` / `5GHz`), and historical RSSI signal strength chart.
- **DHCP Lease & Static Reservations**: Current router lease status and one-click static DHCP reservation (via OpenWrt).
- **Trust & Verification**: Mark the device as **Verified / Trusted** or audit exposed services.

![Device Details — Network & Security Tab](../img/device-details-network.png)

For wireless clients synced via TP-Link Deco or OpenWrt, the same tab displays live Wi-Fi band, connected mesh satellite node, and historical RSSI signal strength:

![Device Details — Wireless Client & RSSI History](../img/device-details-wifi.png)

### 3. Access Control Tab
Centralizes per-device internet restrictions enforced through OpenWrt:
- **Access Status Banner**: Shows the resolved policy state (`Access Permitted` vs. `Blocked`) and which policy layer is active.
- **Internet Access Schedule**: Interactive 7-day × 24-hour **Weekly Access Heatmap** with drag-to-select time windows (see [Internet Access Scheduling](../features/access-scheduling.md)).
- **Internet Data Quota**: Configure recurring Megabyte caps with automatic reset and manual usage reset (see [Internet Data Quotas](../features/data-quotas.md)).

![Device Details — Access Control & Weekly Heatmap](../img/device-details-access.png)

![Device Details — Internet Data Quota Manager](../img/device-details-quota.png)

---

## Dedicated SSH Workspace

Any device with TCP port `22` open displays a **Terminal (`>_`)** icon inside the Open Ports card on the Overview tab. Clicking it navigates directly to the dedicated **SSH Workspace** (`/ssh`) with that host selected — featuring multi-tab terminals, encrypted credential & SSH key/certificate storage, WinSCP-style dual-pane SFTP, and an inline syntax-highlighted file editor.

See the full [SSH Workspace & SFTP Guide](ssh-workspace.md) for layout presets, SFTP transfers, `chmod`, and security details.

![Dedicated Web SSH Workspace](../img/ssh-terminal.png)
