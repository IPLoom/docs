# Analytics

The **Analytics** page (`/analytics`) turns historical DuckDB telemetry and hourly rollups into actionable bandwidth, DNS, heatmap, WAN, and service monitoring insights across five dedicated tabs — with a dedicated two-row header (**Row 1:** view tabs · **Row 2:** monochrome Range strip with `24H`, `Yest`, `7D`, `30D`, `3M`, `MTD`, `Last M`, `YTD`, `1Y`, `All`, and `Custom` `From`/`To` date picker).

> **Note:** The Security Center moved from `/analytics?tab=security` to its own dedicated page at **`/security`** (existing `?tab=security` links redirect automatically).

---

## 1. Traffic & Usage

The default **Traffic** tab analyzes network-wide bandwidth collected from [OpenWrt](../integrations/openwrt.md) (`nlbwmon`):

- **Compact KPI Strip**: `Total Download`, `Total Upload`, `Active Devices`, and `Avg Throughput`.
- **Aggregate Traffic Timeline**: Dual-series Download vs. Upload chart highlighting peak throughput windows.
- **Top Bandwidth Consumers**: Ranked breakdown of devices transferring the most data.
- **Device Type & Category Usage**: Compare inventory distribution against actual traffic share per category.
- **Data by App & Website (Bytes)**: When [OpenWrt](../integrations/openwrt.md) `conntrack` (`nf_conntrack_acct=1`) and AdGuard Home are active, displays real per-app byte totals (`↓ rx · ↑ tx`), mapped vs. unmapped coverage %, top client, and a **Data Share** donut chart (`GET /api/v1/analytics/dns/app-bytes`). Flows whose destination IP isn't in `dns_ip_cache` (e.g., shared CDNs, cached DNS, or DoH) are grouped honestly under **Unmapped**.

![Analytics — Traffic & Usage](../img/analytics-overview.png)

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

### App Usage & Activity Windows (DNS)
Groups raw DNS domains into friendly apps (YouTube, Netflix, GitHub, WhatsApp, Steam, smart-home ecosystems, etc.) with optional **device group filtering**:

- **Summary Strip**: Classified queries, apps detected, top app with estimated active time, and blocked app queries.
- **Estimated 5-Minute Active Windows**: Counts distinct 5-minute epoch buckets containing queries for each app so usage time stays bounded and lightweight on DuckDB/ARM hardware.
- **Adaptive Chart**: Stacked daily bar chart for multi-day ranges (`7D`+), switching automatically to a **Query Share** donut chart on single-day ranges (`24H`/`Yest`).

![DNS — App Usage & Activity Windows](../img/analytics-dns-apps.png)

---

## 3. Heatmaps & Device Compare

The **Heatmaps** tab (`/analytics?tab=heatmaps`) surfaces day-of-week × hour-of-day behavioral patterns using rolled-up hourly tables unioned with live logs:

- **Traffic Consumption Heatmap**: Hourly byte intensity with optional **Highlight anomalies (>2× avg)** overlay (10 MB noise floor) flagging surprise spikes.
- **DNS Activity Heatmap**: Switch between **All Queries**, **Blocked**, and **Block %** modes with timezone-accurate day/hour bucketing.
- **Connectivity Flaps Heatmap**: Visualizes recurring offline transitions from `device_status_history` to spot unstable devices or scheduled drops.
- **Click-a-Cell Drilldown**: Click any cell to inspect top contributing devices for that hour and jump straight to filtered logs.
- **Device Compare**: Overlay up to **3 devices'** hourly traffic or DNS query counts on a single line chart.

![Analytics — Heatmaps & Device Compare](../img/analytics-heatmaps.png)

---

## 4. WAN Health & Speedtests

The **WAN** tab (`/analytics?tab=wan`) is dedicated strictly to internet uplink health and speedtest trends (read-only view; all schedules, targets, retention, and manual **Probe Now** / **Run Speedtest** triggers live in [Settings → Discovery & Monitoring](settings.md#2-discovery-monitoring) and [Settings → Storage](settings.md#6-storage-data-retention-off-site-backup)):

- **Top KPI Strip**: `WAN Status`, `24h Uptime`, `WAN RTT` (`p95`), `Gateway RTT`, and `Public IPv4`.
- **Latency History Card**: WAN vs. gateway TCP round-trip time across the selected range.
- **Speedtest History Card**: Full-width chart with **Throughput** (`Download` / `Upload` Mbps) and **Latency & Jitter** (`Idle` / `Loaded` / `Jitter` ms) segmented toggle. Renders as labeled bars for `≤ 2` runs and switches automatically to line charts at `3+` runs. Default auto-speedtest cadence is **every 1 hour**.

![WAN & Gateway Health Monitor](../img/analytics-wan-health.png)

---

## 5. Homelab Services & TLS Monitors

The **Services** tab (`/analytics?tab=services`) provides a clean read-only status board for local HTTP(S), TCP port, and TLS certificate expiry monitors (add/remove/probe controls live in [Settings → Discovery & Monitoring](settings.md#2-discovery-monitoring)):

- **Top KPI Strip**: `Total Monitors`, `Online`, `Down`, and `Expiring TLS (<14d)`.
- **Monitor Rows**: Live up/down dot, target address, protocol badge (`HTTP`/`TCP`/`TLS`), 24-hour uptime %, latest latency, and TLS days-remaining badge (`tls_cert_expiring` alert when `< 14` days remain).

![Homelab Service & TLS Certificate Monitors](../img/analytics-service-monitors.png)

---

## 6. Security Center (`/security`)

The **Security** page (`/security`, promoted from `/analytics?tab=security`) leads with a live **Network Health Score** card (`0–100`, `A`–`D` grade, with clickable remediation pills powered by `GET /api/v1/analytics/security/score`), followed by a 4-card KPI overview strip and four clickable audit panels:

| Audit Panel | What It Tracks | Recommended Action |
| :--- | :--- | :--- |
| **Untrusted Devices** | Online devices not yet marked as trusted. | Review hardware vendor/hostname and either **Approve** or open Device Details. |
| **Risky Open Ports** | Hosts exposing sensitive or unencrypted ports (`21`, `22`, `23`, `135`, `139`, `445`, `3389`). | Restrict firewall rules or disable unnecessary services on the host. |
| **Blocked Devices** | Hosts currently restricted by manual block, schedule, or quota. | Verify active blocks or restore access if needed. |
| **New Devices (7d)** | Recently observed devices added in the last 7 days. | Confirm expected hardware and assign a display name. |
| **OpenWrt Port Forwards & Firewall Rules** | Live UCI `redirect` and `rule` entries correlated with LAN devices, highlighting WAN-exposed and high-risk ports (`21`, `22`, `23`, `135`, `139`, `445`, `3389`, `5900`). | Audit forgotten forwards and restrict router-level WAN rules. |

![Security Center](../img/analytics-security.png)
