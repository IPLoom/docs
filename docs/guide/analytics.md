# Analytics & Security

The **Analytics** page (`/analytics`) turns historical DuckDB telemetry and hourly rollups into actionable bandwidth, DNS, and security insights across three dedicated tabs.

---

## 1. Traffic, Usage & WAN Health

The default **Traffic** tab analyzes internet uplink health alongside network-wide bandwidth collected from [OpenWrt](../integrations/openwrt.md) (`nlbwmon`):

- **WAN & Gateway Health**: Continuous background TCP probe tracking external WAN reachability, 24-hour uptime %, gateway & WAN RTT (with p95 latency and 24-hour timeline chart), public IPv4 address, and on-demand **Probe Now**. Available even without OpenWrt configured.
- **Time-Range Selector**: Switch between `24h`, `7d`, `30d`, `3m`, `MTD`, `YTD`, `1y`, and `All` (seamlessly combining raw telemetry with hourly rollups).
- **Aggregate Traffic Timeline**: Dual-series Download vs. Upload chart highlighting peak throughput windows.
- **Top Bandwidth Consumers**: Ranked breakdown of devices transferring the most data.
- **Device Type & Category Usage**: Compare inventory distribution against actual traffic share per category.
- **Activity Heatmap**: Day-of-week × hour-of-day intensity matrix showing when your LAN is busiest.

![Analytics — Traffic, Usage & WAN Health](../img/analytics-overview.png)

### WAN & Gateway Health Monitor & Speedtest
Continuous 60-second background TCP probe tracking external WAN reachability (`1.1.1.1:443` by default), local gateway RTT, 24-hour uptime percentage, `p95` latency, and public IPv4 address. Includes an on-demand **Probe Now** button, a lightweight zero-binary **Run Speedtest** probe (download/upload Mbps, idle vs. loaded latency, and jitter via Cloudflare speed endpoints), and a 24-hour WAN vs. Gateway RTT line chart. Outages, recoveries, and public IP changes fire alerts via [Outbound Alert Channels](settings.md#3-outbound-alert-channels-scheduled-digest).

![WAN & Gateway Health Monitor](../img/analytics-wan-health.png)

### Homelab Service & TLS Certificate Monitors
Monitor local HTTP(S) web apps, TCP ports, and TLS certificate expiration dates right alongside WAN health (no external uptime tool required):
- **HTTP/HTTPS**: Tracks reachability, expected HTTP status code, response latency, and TLS certificate days remaining.
- **TCP / TLS**: Async socket connect probes and certificate expiry checks (`tls_cert_expiring` alert when `< 14` days remain).
- **24-Hour Uptime & On-Demand Probe**: Displays 24h uptime %, latest latency, TLS days-remaining badge, and one-click **Probe**.

![Homelab Service & TLS Certificate Monitors](../img/analytics-service-monitors.png)

---

## 2. DNS Security & Deep Analysis

When [AdGuard Home](../integrations/adguard.md) or [Pi-hole v6](../integrations/pihole.md) is configured, the **DNS Security** tab (`/analytics?tab=dns`) provides both macro telemetry and deep threat/behavior analysis:

- **DNS Summary KPIs**: Total queries, blocked count, block percentage, and average resolution latency (unioning `dns_device_hourly` rollups + recent `dns_logs` for long-range accuracy).
- **Passed vs. Blocked Timeline & Top Lists**: Track normal vs. blocked spikes, top queried/blocked domains, query types, risky clients, and **Top Clients** (with two-line device name + IP labels).

![Analytics — DNS Telemetry](../img/analytics-dns.png)

### Resolver Health & Performance
Displays cache hit ratio %, `p50` / `p95` / `p99` resolution latency percentiles, encrypted DNS ratio (`DoH`/`DoT`/`DoQ`), response code distribution (`NOERROR`, `NXDOMAIN`, `SERVFAIL`, `REFUSED`), upstream resolver latency, and semantic domain categories.

![DNS — Resolver Health & Performance](../img/analytics-dns-health.png)

### Deep DNS Threat & Behavior Analysis
Dedicated anomaly tabs with severity badges and one-click **Block / Allow** triage:

- **New Domains (NOD)**: Domains observed for the first time inside the selected window, with requesting client and query count.
- **NXDOMAIN / DGA**: Devices with elevated `NXDOMAIN` failure ratios (`>= 20%`, min 20 queries) indicating misconfigured apps or DGA malware.
- **Tunneling**: Flags high-entropy leftmost labels (`>= 3.8` bits/char), excessive domain lengths (`>= 60` chars), or bursty unique subdomains (`>= 25`) under a single root domain.
- **Beaconing**: Periodic `(device, root domain)` polling with low inter-arrival jitter (`CV <= 0.15`).
- **DoH Bypass**: Clients querying known public encrypted-DNS resolvers (`dns.google`, `cloudflare-dns.com`, `doh.opendns.com`, etc.) to evade local filtering.
- **Volume Spikes**: Devices whose last-hour query count exceeds `3x` their 7-day hourly baseline.
- **Threat Feed**: Nightly refresh (plus on-demand **Refresh Feed** button) of Abuse.ch URLhaus threat domains cached in `dns_logs.duckdb`, joined against observed `dns_domains` to flag known malicious domains with one-click **Block**.

![DNS — Deep Threat & Behavior Analysis](../img/analytics-dns-anomalies.png)

### Root Domain Rollup (eTLD+1)
Collapses noisy subdomains (e.g. dozens of `*.netflix.com` or CDN hosts) under their registered root domain with unique subdomain counts, client counts, total queries, and block percentage.

![DNS — Root Domain Rollup (eTLD+1)](../img/analytics-dns-roots.png)

---

## 3. Security Center

The **Security** tab (`/analytics?tab=security`) leads with a live **Network Health Score** card (`0–100`, `A`–`D` grade, with clickable remediation pills powered by `GET /api/v1/analytics/security/score`), followed by a 4-card KPI overview strip and four clickable audit panels:

| Audit Panel | What It Tracks | Recommended Action |
| :--- | :--- | :--- |
| **Untrusted Devices** | Online devices not yet marked as trusted. | Review hardware vendor/hostname and either **Approve** or open Device Details. |
| **Risky Open Ports** | Hosts exposing sensitive or unencrypted ports (`21`, `22`, `23`, `135`, `139`, `445`, `3389`). | Restrict firewall rules or disable unnecessary services on the host. |
| **Blocked Devices** | Hosts currently restricted by manual block, schedule, or quota. | Verify active blocks or restore access if needed. |
| **New Devices (7d)** | Recently observed devices added in the last 7 days. | Confirm expected hardware and assign a display name. |

![Analytics — Security Center](../img/analytics-security.png)
