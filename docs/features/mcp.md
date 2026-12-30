# MCP Server (Read-Only)

IPLoom includes a native **Model Context Protocol (MCP)** server powered by the official **`mcp` v2 Python SDK (`MCPServer`)**, mounted directly inside FastAPI at **`/mcp`** over **Streamable HTTP** (no sidecar container, no extra port, zero DuckDB lock conflicts).

---

## 1. Quick Setup

1. Open **Settings → MCP & API Keys** (`/settings?tab=mcp`).
2. Ensure **MCP Server** is toggled **Enabled**.
3. Click **Create Key**, enter a label (e.g. `Antigravity Desktop`), and optionally set an expiry in days.
4. Copy the generated `iplm_...` key immediately — it is stored as a **SHA-256 hash** in DuckDB (`api_keys`) and never displayed again.
5. Paste the generated client configuration snippet into **Antigravity**, **Cursor**, or any Streamable HTTP MCP client.

![Settings — MCP & API Keys](../img/settings-mcp.png)

```json
{
  "mcpServers": {
    "iploom": {
      "url": "http://YOUR_IPLOOM_HOST/mcp",
      "headers": {
        "Authorization": "Bearer iplm_YOUR_API_KEY"
      }
    }
  }
}
```

> **Note:** Both `Authorization: Bearer iplm_...` and `X-API-Key: iplm_...` headers are accepted.

---

## 2. Exposed Read-Only Tools (20)

All 20 tools strictly reuse existing IPLoom services with bounded queries:

| Tool | Purpose |
| :--- | :--- |
| `get_network_overview` | Device counts, trust summary, pending offline count, and latest WAN status |
| `list_devices` | Filtered/paginated inventory (`status`, `device_type`, `search`, `limit`) |
| `get_device` | Detailed device metadata, open ports, discovery sources, and recent transitions |
| `get_pending_offline` | Live in-memory offline grace queue (`remaining_seconds`) |
| `get_device_policies` | Access schedules, data quotas, current usage %, and manual block flags |
| `list_groups` | Household/logical groups, member/online counts, and group schedules/quotas |
| `get_wan_status` | WAN reachability, 24h uptime %, `p95` latency, gateway RTT, and public IPv4 |
| `get_wan_speedtests` | Recent speedtest history (down/up Mbps, idle/loaded latency, jitter) |
| `list_service_monitors` | Local HTTP(S)/TCP/TLS monitor status, 24h uptime %, and TLS days left |
| `get_security_score` | Network Health Score (`0–100`, grade `A–D`) and remediation counts |
| `get_traffic_summary` | Total download/upload bytes, avg per active device, peak hour, and top consumers |
| `get_app_data_usage` | Per-domain/app flow byte rollups mapped from DNS + OpenWrt `conntrack` |
| `get_dns_summary` | DNS totals, block rate, avg latency, top queried/blocked domains (**with top caller**), and top clients |
| `get_dns_anomalies` | Active DNS threats (NXDOMAIN/DGA, tunneling, beaconing, DoH bypass, volume spikes) |
| `get_usage_peak_hours` | Top peak day×hour slots for `traffic`, `dns`, or `flaps` |
| `compare_devices` | Hourly traffic or DNS overlay for up to 3 devices |
| `get_integration_health` | `enabled`/`verified`/`last_sync`/`last_run` for configured integrations |
| `get_connectivity_events` | Recent online/offline transitions (optionally filtered by `device_id`) |
| `list_scans` | Recent discovery scans and status |
| `ping_host` | Bounded ICMP ping (`1–4` packets) returning reachability, packet loss %, and min/avg/max ms |

---

## 3. Security Boundaries

- **Read-only by default**: No write actions, no SSH/SFTP access, no raw DuckDB SQL, and no integration passwords/secrets are exposed.
- **Global kill switch**: Toggle **MCP Server** off in **Settings → MCP & API Keys** (`403` on all `/mcp` requests).
- **Per-key revocation & expiry**: Revoke or delete keys immediately without affecting login sessions.
- **Low SD-card overhead**: `last_used_at` updates are throttled to at most once per minute per key.
