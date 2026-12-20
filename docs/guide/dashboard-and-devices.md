# Dashboard & Devices

The **Dashboard** and **Devices** views are the primary operational workspaces in IPLoom, combining real-time LAN telemetry, global search, alert notifications, full device inventory controls, and web-based SSH access.

---

## Global Top Bar, Search & Notifications

The top navigation bar is persistent across every screen and provides:

- **Global Command Search (`Ctrl+K` / `⌘+K`)**: Instantly jump to any device by hostname, display name, IP, MAC address, or vendor, or navigate directly to a page.
- **Integration Status Pills**: Live color-coded indicators for **OpenWrt**, **AdGuard Home**, **TP-Link Deco**, **Tailscale**, and **MQTT** — green means healthy, amber/red highlights sync errors.
- **Live WebSocket Indicator**: Confirms real-time push updates are connected (`/api/v1/notifications/ws`).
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

Use the **Scanner Active** badge and refresh button in the top-right corner to check worker state or trigger an immediate scan.

![IPLoom Dashboard Overview](../img/dashboard.png)

---

## Device Inventory

The **Devices** page (`/devices`) is your complete hardware ledger.

### Summary & Filtering
- **Summary Strip**: Quick counts for Total Devices, Online, Offline, and Top Vendor.
- **Search & Filters**: Filter in real time by text (name, IP, MAC, vendor), **Status** (`Online` / `Offline`), or **Device Type** (`IoT`, `Server`, `Router/Gateway`, `Mobile`, etc.).
- **Column Sorting**: Sort by Device Name, Network Info, Activity, Open Ports, Type, or Last Seen.

### Toolbar Actions
- **Find New (Radar Discovery)**: Opens the live streaming subnet scanner (`/api/v1/discovery/scan/stream`) to sweep a subnet and selectively onboard newly discovered hosts without cluttering your database.
- **Scan Network**: Triggers a full background discovery and enrichment cycle.
- **Export / Import JSON**: Back up or migrate your device metadata, display names, and trust flags as JSON.
- **Row Actions**: Trust/approve untrusted devices, toggle manual internet blocking, edit device metadata, or remove stale entries.

![Device Inventory List](../img/devices.png)

### Live Subnet Discovery (Radar)
Click **Find New** on the Devices toolbar to launch the streaming subnet discovery modal. Devices appear progressively as ARP/ping responses arrive and can be onboarded individually.

![Live Subnet Discovery Modal](../img/discovery-modal.png)

---

## Device Details

Click any device in the inventory to open `/devices/{id}`, structured into three tabs.

### 1. Overview Tab
Provides complete identity and live telemetry for the selected host:
- **Device Identification**: Editable display name, hostname, classification type, brand logo, vendor (with on-demand OUI lookup), MAC address, IP address, and Static/Dynamic IP management.
- **Availability & Uptime Fidelity**: Visual timeline showing online/offline periods, current streak, and average downtime.
- **Open Ports & Deep Audit**: Lists discovered TCP ports and service banners; click **Deep Audit** to scan the top 1,000 common ports on demand.
- **Traffic & DNS Counters**: 24-hour bandwidth sparklines and AdGuard query/block summaries when integrations are enabled.

![Device Details — Overview Tab](../img/device-details.png)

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

IPLoom includes a dedicated **SSH** workspace (`/ssh` in the left sidebar) for managing interactive browser-based SSH sessions without an external client:

- **SSH Candidates & Custom Hosts:** Automatically lists discovered devices with TCP port `22` / `ssh` open alongside any host with saved SSH credentials. You can also connect to any custom IP and port directly from the sidebar.
- **Multi-Tab Sessions & WinSCP-Style SFTP Commander:** Open multiple concurrent terminal tabs, each with its own WebSocket connection, live status indicator, `xterm.js` canvas, and rearrangeable layout presets (**Side Split**, **WinSCP Bottom Terminal**, **Terminal Only**, **Files Only** — saved in `localStorage`).
- **Dual-Pane File Transfer & Inline Editor:** Browse remote target files (breadcrumbs, Up/Home/Hidden/New Folder/Rename/Delete/Copy Path), browse a local PC folder via the browser File System Access API (with drag-and-drop fallback), stream uploads/downloads, and **double-click** (or click Edit) on any remote text file to open the built-in UTF-8 editor modal (`Ctrl+S` save, `Ctrl+F` find, word wrap, Tab indent).
- **Device Details Deep-Link:** Any device with port `22` open displays a **Terminal (`>_`)** icon inside the Open Ports card on the Overview tab. Clicking it navigates directly to `/ssh` with that host selected and ready to connect.
- **Authentication & Encrypted Vault:**
  - Supports **Password** authentication and **SSH Key** authentication (PEM/OpenSSH Ed25519, RSA, or ECDSA private keys, optional passphrases, and optional OpenSSH `*-cert.pub` certificates).
  - Manage reusable keys from the **SSH Keys** modal on `/ssh`, or opt in to **Save credentials (encrypted)** per host to pre-fill future tabs.
  - All saved passwords, private keys, and passphrases are **Fernet-encrypted at rest** in DuckDB using a key derived from `/data/.secret_key` and are never returned to the browser.
- **SSH Host-Key Verification (TOFU):** On first connection to a host, IPLoom displays its **SHA-256 host key fingerprint** and asks you to trust and save it to `/data/ssh_known_hosts`. If a previously trusted host presents a different key, IPLoom blocks the connection with a mismatch warning until you explicitly verify or replace the stored key.

![Dedicated Web SSH Workspace](../img/ssh-terminal.png)
