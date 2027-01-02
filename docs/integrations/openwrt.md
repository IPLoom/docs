# OpenWRT Integration Guide

Integrate your OpenWRT router with IPLoom to automatically sync device lists (DHCP leases) and track real-time data consumption.

## How it Works

IPLoom uses a **"Pull" model**, connecting to your router via its JSON-RPC API (`ubus`/`luci-rpc`) every 15 minutes (configurable).

**Features:**
- **Traffic Monitoring**: Tracks Download/Upload usage per device (requires `nlbwmon`) for **all** devices, including Static IPs.
- **Per-App / Per-Website Byte Tracking**: Combines OpenWrt `conntrack -L` flow counters (`nf_conntrack_acct=1`) with AdGuard Home's DNS-answer IP cache to show real byte totals per app/domain in **Analytics → Traffic → Data by App & Website** (Web & Mobile).
- **Lease Tracking**: Shows when a device's IP lease will expire.
- **DHCP Reservations & Lease Release**: From a device's detail page (**IP Allocation**), manage router DHCP reservations (**Reserve on Router** / **Change IP** / **Remove Lease**) and clear stale active leases (**Release DHCP** / **Release Old DHCP Lease** via `POST /api/v1/devices/{device_id}/release-dhcp`, which removes matching entries from OpenWrt's dnsmasq leasefile and restarts `dnsmasq`). These actions are only shown when the OpenWrt integration is enabled.
- **Static IP Support**: Automatically correlates traffic data for devices with Static IPs by looking them up in the local database.
- **Immediate Device Blocking**: Cut off internet access instantly using firewall rules and connection flushing.
- **Internet Access Scheduling**: Automate blocking windows with a visual heatmap and drag-to-select interface (see [Internet Access Scheduling](../features/access-scheduling.md)).
- **Manual Override Precedence**: Manual blocks always take priority over schedules, ensuring devices stay restricted when you need them to be.
- **Scanner Priority**: Respects the network scanner's authority. Does **not** modify device status, name, or last seen dates, and does **not** create new devices that haven't been discovered by the scanner.

---

## 1. Router Setup (OpenWRT)

### Option A: Guided Setup Wizard (Recommended)

IPLoom includes a built-in **OpenWrt Setup Wizard (SSH)** with **Dry-Run → Review Plan → Apply & Verify** so you don't have to hand-edit JSON ACL files or run commands manually.

1. Go to **Settings → Integrations → OpenWrt** and click **Setup Wizard**.
2. Enter your router host/IP and SSH credentials (supports **password** — including a blank `root` password on default Dropbear — **saved SSH key**, or **saved SSH profile**).
   - First-time connections prompt you to verify the router's **SHA-256 SSH host-key fingerprint** (TOFU).
3. Click **Run Dry-Run Check** (strictly read-only). The wizard inspects:
   - OpenWrt release, model, package manager (`opkg` or `apk`), and free `/overlay` space (warns below 2 MB)
   - Installed packages: `nlbwmon`, `rpcd-mod-file`, `conntrack` *(plus optional `luci-app-nlbwmon`)*
   - `nlbwmon` and `rpcd` service states
   - `net.netfilter.nf_conntrack_acct=1` kernel accounting (live + persisted)
   - RPCD exec permissions (recognizes both the drop-in `/usr/share/rpcd/acl.d/iploom.json` and existing legacy `luci-base.json` grants)
4. Review the checklist and exact command preview, then click **Apply Changes**.
   - Only missing/out-of-date items are touched (strictly idempotent, never runs `upgrade`).
   - Uses a validated drop-in ACL file (`/usr/share/rpcd/acl.d/iploom.json`) with `jsonfilter` validation and **automatic rollback** if `rpcd restart` fails.
   - Persists conntrack byte accounting via drop-in `/etc/sysctl.d/99-iploom.conf`.
5. The wizard automatically re-checks the router and verifies IPLoom's RPC connection.

---

### Option B: Manual Setup (SSH)

If you prefer configuring the router yourself:

#### Step 1: Install Dependencies & Enable Conntrack Accounting

1. SSH into your router:
   ```bash
   ssh root@192.168.1.1
   ```

2. Install packages and enable `nlbwmon`:
   ```bash
   opkg update
   opkg install nlbwmon rpcd-mod-file conntrack
   # Optional LuCI web UI page:
   # opkg install luci-app-nlbwmon

   /etc/init.d/nlbwmon enable
   /etc/init.d/nlbwmon start
   ```

3. Enable per-flow byte accounting for `conntrack` (used for both connection flushing and per-app byte attribution):
   ```bash
   mkdir -p /etc/sysctl.d
   echo 'net.netfilter.nf_conntrack_acct=1' > /etc/sysctl.d/99-iploom.conf
   sysctl -w net.netfilter.nf_conntrack_acct=1
   ```

#### Step 2: Configure Permissions (Drop-in ACL)

By default, the router blocks `exec` commands for remote JSON-RPC sessions. Instead of editing `luci-base.json` directly, create a dedicated drop-in file `/usr/share/rpcd/acl.d/iploom.json`:

```bash
cat <<'EOF' > /usr/share/rpcd/acl.d/iploom.json
{
  "iploom": {
    "description": "IPLoom bandwidth monitoring, conntrack, and firewall control",
    "read": {
      "file": {
        "/": [ "list" ],
        "/*": [ "list" ],
        "/usr/sbin/nlbw": [ "exec" ],
        "/sbin/uci": [ "exec" ],
        "/bin/sh": [ "exec" ],
        "/etc/init.d/firewall": [ "exec" ],
        "/usr/sbin/conntrack": [ "exec" ]
      }
    }
  }
}
EOF

# Validate JSON and restart rpcd
jsonfilter -i /usr/share/rpcd/acl.d/iploom.json -e '@' >/dev/null
/etc/init.d/rpcd restart
```

This grants the integration permission to run:
- `/usr/sbin/nlbw`: For per-device bandwidth tracking.
- `/sbin/uci`: For prioritizing firewall rules.
- `/bin/sh`: For executing system scripts.
- `/etc/init.d/firewall`: For reloading the firewall.
- `/usr/sbin/conntrack`: For flushing active connections on block and reading per-flow byte counters.

---

## 2. IPLoom Configuration

1. Go to **Settings → Integrations → OpenWrt** in IPLoom.
2. Enter your details:
   - **Router URL**: e.g., `http://192.168.1.1`
   - **Username**: `root` (or your custom user)
   - **Password**: Your router password.
   - **Interval**: Polling frequency in minutes (Default: 15).
3. Click **Test**. If successful, click **Save**.

![Settings — OpenWrt Configuration](../img/settings-integrations.png)

4. Open **Integrations → OpenWrt Router** to inspect synced leases, live bandwidth, and trigger an immediate sync with **Sync Now**.

![OpenWrt Integration Dashboard](../img/integrations-openwrt.png)

---

## Technical Deep Dive: Traffic & Lease Logic

The OpenWRT integration handles high-frequency network state data and ensures it remains consistent even if the router restarts.

### 1. Cumulative vs. Delta Traffic
OpenWRT's `nlbwmon` returns **cumulative** counters (total bytes since the service started). To provide useful "usage per interval" stats, IPLoom performs the following:
- **State Tracking**: Stores the `previous_total` for every MAC address in `data/openwrt_stats.json`.
- **Delta Calculation**: `Current Usage = Current_Total - Previous_Total`.
- **History Logging**: These deltas are stored in the `device_traffic_history` table, enabling the sparklines and traffic charts in the UI.

### 2. Counter Reset Handling (Router Reboots)
If the router is rebooted or `nlbwmon` is restarted, the cumulative counters reset to zero. 
- **Detection**: If `Current_Total` is less than `Previous_Total`, IPLoom detects a reset.
- **Logic**: Instead of logging a negative number or a massive spike, it treats the `Current_Total` as the actual delta for that period. This ensures your graphs remain clean and accurate after a power cycle.

### 3. Device Correlation
To ensure traffic is attributed to the correct device, IPLoom uses a multi-layered matching strategy:
1. **MAC Address (Primary)**: Traffic is tracked by MAC address at the router level.
2. **IP Matching**: DHCP leases are pulled to match MACs to current IPs.
3. **Internal ID**: The MAC/IP pair is looked up in the IPLoom `devices` table. If the device was already discovered by the **Network Scanner**, the traffic data is linked to its unique ID.

### 4. Pull Model vs. Real-time
Unlike the Network Scanner (which uses ARP/ICMP), the OpenWRT integration is a **passive observer**. It doesn't ping devices; it simply asks the router "what have you seen lately?" This makes it extremely lightweight and invisible to the network.

### 5. Immediate Device Blocking (Triple-Tap Enforcement)
To ensure that internet access is cut off instantly, IPLoom uses a "Triple-Tap" enforcement strategy via the router's firewall:
- **Priority Rules**: Instead of appending rules, IPLoom uses `uci reorder` to place the block rule at the **top** of the firewall chain (Index 0). This ensures it overrides any "Allow" rules for established connections.
- **Aggressive Target**: Uses the `DROP` target instead of `REJECT`. This is more effective as it simply discards packets, making the device's connection "vanish" from the network's perspective.
- **Connection Flushing**: The most critical step. Standard firewall rules only affect *new* connections. To stop an active video stream or download, IPLoom executes `conntrack -D` on the router to kill all existing stateful connections for that specific MAC address immediately.
- **Persistence**: All blocks are committed to the router's configuration (`uci commit`), ensuring they persist across router reboots.

---

## Troubleshooting

-   **Connection Failed**: Ensure `uhttpd` is running on the router and not blocked by firewall rules limiting access to LAN only.
-   **No Traffic Data**: Verify `nlbwmon` is running (`ps | grep nlbwmon`) and has gathered data (`ubus call nlbwmon dump`).
-   **Blocked Devices Still Have Internet**: If a device remains connected after being blocked, it is likely that existing data streams were not killed. Ensure the `/usr/sbin/conntrack` permission is correctly added to `luci-base.json` and that the router has the `conntrack` binary available.
-   **Missing Devices**: Ensure the device has been discovered by the IPLoom Network Scanner first. The OpenWRT integration ignores unknown devices to prevent database clutter.

---

## Router Health & Firewall Port Forwards

On **Integrations → OpenWrt Router**, IPLoom queries `system.info`, `network.interface.wan.status`, and UCI `firewall` redirects (`GET /api/v1/integrations/openwrt/router-health`) to display:

- **Router Load & Uptime**: 1m / 5m CPU load averages and router uptime.
- **Router Memory**: Live RAM utilization and available memory.
- **WAN Interface**: Active WAN IPv4 address, link state, interface name, and protocol.
- **Active Firewall Port Forwards**: Lists enabled WAN-to-LAN redirect rules (rule name, protocol, external port, internal target IP:port) for security auditing.

![OpenWrt — Router Health & Active Port Forwards](../img/integrations-openwrt-health.png)
