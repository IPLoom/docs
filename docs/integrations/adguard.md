# AdGuard Home Integration Guide

Integrate your AdGuard Home instance with IPLoom to unlock DNS-level analytics, per-device query tracking, and ad/tracker blocking visibility across your entire network.

## How it Works

IPLoom uses a **"Pull" model**, periodically connecting to the AdGuard Home REST API (`/control/querylog`, `/control/stats`) to fetch DNS query logs. By default, it polls every **5 minutes** (configurable).

**Features:**
- **Paginated DNS Query Logs**: Walks `/control/querylog` using `older_than` cursors (up to 10 pages × 1,000 queries per sync) into a dedicated DuckDB database (`dns_logs.duckdb`) without dropping bursts.
- **Rich DNS Metadata**: Captures `rcode` (`NOERROR`, `NXDOMAIN`, `SERVFAIL`), `cached`, `upstream`, `client_proto` (`plain`/`doh`/`dot`/`doq`), `filter_rule`, `etld1` root domain, `first_seen`, and semantic domain categories.
- **Domain Filter Test Tool**: Run live `/control/filtering/check_host` diagnostics with matched filter list names, exact rules, step-by-step evaluation trace, and one-click allowlist overrides.
- **Exclusive Allowlist & Local DNS Rewrites CRUD**: Manage `@@||domain^` (and `$important`) allowlist rules and local DNS rewrites directly from the AdGuard Integration page with server-side search and pagination.
- **Device-Enriched Blocked Log**: Server-side paginated and searchable Recently Blocked Queries joined with IPLoom devices (showing device icon, clickable name, IP, and sanitized category).
- **Configurable Retention**: Raw DNS logs roll up into hourly per-device aggregates (`dns_device_hourly`) and prune after `retention_dns_days` (default **10 days**).

> **Note:** IPLoom maps DNS clients using device **IP address**. Devices must be discovered by the Network Scanner first for their DNS stats to be attributed correctly. Unrecognised client IPs are still logged but appear as anonymous entries.

---

## Prerequisites

- AdGuard Home **v0.107+** running on your network (local LAN access from the IPLoom host is sufficient).
- AdGuard Home web UI accessible over HTTP/HTTPS (e.g. `http://192.168.1.50:3000`).
- An AdGuard Home user account with at least **read access** (the default `admin` account works).
- Query log must be **enabled** in AdGuard Home settings (`Settings → General → Query Log`).

---

## 1. AdGuard Home Setup

No special packages or ACL changes are needed. Ensure the following in the AdGuard Home UI:

### Step 1: Enable Query Log

1. Open AdGuard Home and go to **Settings → General Settings**.
2. Scroll to **Query Log** and make sure it is **enabled**.
3. Set the retention period to at least **7–10 days** (IPLoom defaults to `retention_dns_days = 10`, configurable in Settings).

### Step 2: Verify API Access

AdGuard Home's REST API is enabled by default. You can confirm it works by opening a browser or running:

```bash
curl -u admin:yourpassword http://192.168.1.50:3000/control/stats
```

A JSON response with `num_dns_queries`, `num_blocked_filtering`, etc. confirms the API is reachable.

---

## 2. IPLoom Configuration

1. Open IPLoom and navigate to **Settings → Integrations → AdGuard Home**.
2. Fill in your details:

   | Field        | Description                                      | Example                        |
   |--------------|--------------------------------------------------|--------------------------------|
   | **URL**      | Full base URL of your AdGuard Home instance      | `http://192.168.1.50:3000`     |
   | **Username** | AdGuard Home login username                      | `admin`                        |
   | **Password** | AdGuard Home login password                      | `••••••••`                     |
   | **Interval** | Polling frequency in minutes (default: `5`)      | `5`                            |

3. Click **Test** to verify connectivity, then **Save**.

![Settings — AdGuard Home Configuration](../img/settings-adguard.png)

4. Open **Integrations → AdGuard Home** to view live protection status, DNS summary stats, **Test Domain Filtering**, **Exclusive Allowlist**, **Local DNS Rewrites**, and server-side paginated **Recently Blocked Queries**.

![AdGuard Home Integration Dashboard](../img/integrations-adguard.png)

### Test Domain Filtering
Enter any domain to query AdGuard Home's live `/control/filtering/check_host` engine. IPLoom resolves the matched filter list ID to its human-readable name, displays the exact matched rule, CNAME/IPs, and a step-by-step evaluation trace — plus a one-click **Add to Allowlist & Re-test** (or **Remove & Re-test**) action.

![AdGuard Home — Test Domain Filtering with Evaluation Trace](../img/integrations-adguard-test.png)

### Exclusive Allowlist & Local DNS Rewrites
Manage `@@||domain^` (and `$important` override) allowlist entries with server-side search, pagination, and Add/Edit/Delete controls, alongside Local DNS Rewrites (`domain → IP/CNAME`) synced directly to AdGuard Home.

![AdGuard Home — Exclusive Allowlist CRUD](../img/integrations-adguard-allowlist.png)

### Recently Blocked Queries
Server-side paginated and searchable blocked log across your full `dns_logs.duckdb` retention window. Client IPs are joined with IPLoom devices to display device icons, clickable names, IP addresses, sanitized categories, and one-click **Allow** actions.

![AdGuard Home — Device-Enriched Recently Blocked Queries](../img/integrations-adguard-blocked.png)

---

## 3. What Gets Synced

Each sync cycle does the following:

```mermaid
sequenceDiagram
    participant IPLoom Backend
    participant AdGuard Home API
    participant DNS DB (dns_logs.duckdb)
    participant Main DB (devices)

    IPLoom Backend->>AdGuard Home API: GET /control/querylog?limit=1000
    AdGuard Home API-->>IPLoom Backend: [ { time, client, question, status, elapsedMs } ]
    IPLoom Backend->>IPLoom Backend: Filter entries newer than last_sync cursor
    IPLoom Backend->>DNS DB (dns_logs.duckdb): Upsert domains, insert dns_logs rows
    IPLoom Backend->>AdGuard Home API: GET /control/stats
    AdGuard Home API-->>IPLoom Backend: { num_dns_queries, num_blocked_filtering, ... }
    IPLoom Backend->>DNS DB (dns_logs.duckdb): Aggregate 24h stats per device_id
    IPLoom Backend->>Main DB (devices): UPDATE dns_stats (queries_24h, blocked_24h, last_activity)
    IPLoom Backend->>DNS DB (dns_logs.duckdb): Roll up & prune dns_logs older than retention_dns_days
```

### DNS Log Fields Captured

| Field           | Source in AdGuard Response              | Description                      |
|-----------------|-----------------------------------------|----------------------------------|
| `timestamp`     | `item.time`                             | UTC timestamp of the query       |
| `domain`        | `item.question.name`                    | Domain that was queried          |
| `client_ip`     | `item.client`                           | IP address of the querying device|
| `status`        | `item.status`                           | AdGuard resolution status        |
| `query_type`    | `item.question.type`                    | DNS record type (`A`, `AAAA`, `PTR`, etc.) |
| `response_time` | `item.elapsedMs`                        | Query response time in ms        |
| `is_blocked`    | Derived from `status` & `filterId`      | `true` if blocked by a filter    |

### Block Status Detection

A query is marked as **blocked** (`is_blocked = true`) if any of these conditions are met:

- `status` is one of: `FilteredBlackList`, `SafeBrowsing`, `ParentalControl`, `Blocked`
- `status` starts with `Filtered` (and is not `FilteredSafeSearch`)
- `filterId` is present and the status contains `Filtered`

---

## 4. Analytics Page

Once configured, **Analytics → DNS** becomes active and displays top queried/blocked domains, per-device DNS activity, and query volume timelines.

![DNS Analytics View](../img/analytics-dns.png)

> For internal REST endpoints (`/api/v1/integrations/adguard/...`), see the [API Reference](../developer/api-reference.md#integrations).

---

## Technical Deep Dive: Data Processing Logic

IPLoom uses a sophisticated ingestion pipeline to ensure DNS data is accurate and doesn't overload the system.

### 1. High-Water Mark Deduplication
To avoid duplicate entries, the sync engine uses a **Cursor-based polling** strategy:
- Every successful sync stores the `timestamp` of the most recent query in the database.
- The next sync cycle requests entries from AdGuard Home and filters them locally: `if query_time > last_sync_cursor`.
- This ensures that even if sync intervals overlap or AdGuard returns previously seen logs, IPLoom only processes new data.

### 2. IP-to-Device Attribution
AdGuard Home logs queries by **Client IP**. IPLoom maps these to devices using the following priority:
1. **LAN Match**: Looks for a device in the `devices` table with a matching IP.
2. **Tailscale VPN Match**: If the IP belongs to a linked Tailscale node (`vpn_nodes.device_id`), attributes the query to that LAN device.
3. **Status Update**: If found, the device's `last_activity` is updated, and the query is linked to that `device_id`.
4. **Anonymous Logging**: If the IP is unknown (e.g., a guest device not yet scanned), the query is logged under the IP itself but won't show up on a specific device card.

### 3. Block Detection Logic
A query is only counted as "Blocked" if its status indicates a filtering action. We explicitly filter out certain statuses to maintain accuracy:
- **Included as Block**: `FilteredBlackList`, `SafeBrowsing`, `ParentalControl`, `Blocked`.
- **Excluded**: `FilteredSafeSearch`. We exclude SafeSearch because it represents a *redirect* to a safe version of a site (like Google or YouTube) rather than a denied request. Including it would artificially spike your blocking statistics.

### 4. Database Architecture
DNS logs are **tiered** to protect system performance:
- **Main DB**: Stores device metadata and 24h aggregate counters.
- **DNS DB (`dns_logs.duckdb`)**: A dedicated database optimized for high-volume time-series data. This ensures that a massive spike in DNS traffic doesn't cause lag in the primary device management UI.

---

## Troubleshooting

- **Status stays "Not Verified"**: Confirm the URL is reachable from the IPLoom host and the username/password are correct. Try the `curl` command from the IPLoom server.
- **No DNS Stats on Device Cards**: The device's IP must match a device already discovered by the **Network Scanner**. Devices with unknown IPs are logged but not attributed.
- **Analytics Page Empty After Sync**: Check the **Logs** page for `AdGuard Sync` events. A `completed` event shows how many queries were processed. If `0`, your query log may be empty or the `last_sync` cursor is ahead — try clicking **Sync Now**.
- **Only Getting Partial Data**: IPLoom fetches a maximum of **5,000 entries per sync**. On very busy networks, increase the sync frequency (lower the interval) to avoid missing queries between cycles.
- **`FilteredSafeSearch` not counted as blocked**: This is intentional — Safe Search redirects are not blocked requests and are excluded from the block count.
