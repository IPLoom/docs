# Analytics & Security

The **Analytics** page (`/analytics`) turns historical DuckDB telemetry and hourly rollups into actionable bandwidth, DNS, and security insights across three dedicated tabs.

---

## 1. Traffic & Usage Overview

The default **Overview** tab analyzes network-wide bandwidth and device activity using data collected from [OpenWrt](../integrations/openwrt.md) (`nlbwmon`):

- **Time-Range Selector**: Switch between 24-hour, 7-day, and 30-day windows (seamlessly combining raw telemetry with hourly rollups).
- **Aggregate Traffic Timeline**: Dual-series Download vs. Upload chart highlighting peak throughput windows.
- **Top Bandwidth Consumers**: Ranked breakdown of devices transferring the most data.
- **Device Type & Category Usage**: Compare inventory distribution against actual traffic share per category.
- **Activity Heatmap**: Day-of-week × hour-of-day intensity matrix showing when your LAN is busiest.

![Analytics — Traffic & Usage Overview](../img/analytics-overview.png)

---

## 2. DNS Analytics

When [AdGuard Home](../integrations/adguard.md) is configured, the **DNS** tab (`/analytics?tab=dns`) provides deep visibility into domain resolution across your LAN:

- **DNS Summary KPIs**: Total queries, blocked count, block percentage, and average resolution latency.
- **Passed vs. Blocked Timeline**: Track normal DNS traffic alongside blocked ad/tracker/malware spikes.
- **Top Queried & Top Blocked Domains**: Identify noisy IoT devices or aggressive tracking domains.
- **Top DNS Clients**: Rank devices by query volume and block ratio.
- **Query Type Breakdown**: Distribution across `A`, `AAAA`, `HTTPS`, `PTR`, `SRV`, and other record types.

![Analytics — DNS Telemetry](../img/analytics-dns.png)

---

## 3. Security Center

The **Security** tab (`/analytics?tab=security`) surfaces actionable security findings across four audit panels:

| Audit Panel | What It Tracks | Recommended Action |
| :--- | :--- | :--- |
| **Untrusted Devices** | Discovered devices not yet marked as trusted. | Review hardware vendor/hostname and either **Approve (Trust)** or **Block**. |
| **Blocked Devices** | Hosts currently restricted by manual block, schedule, or quota. | Verify active blocks or restore access if needed. |
| **New Devices** | Recently observed MAC addresses added to the inventory. | Confirm expected hardware and assign a display name. |
| **Risky Open Ports** | Hosts exposing sensitive or unencrypted ports (e.g., `21`, `23`, `445`, `3389`). | Restrict firewall rules or disable unnecessary services on the host. |

![Analytics — Security Center](../img/analytics-security.png)
