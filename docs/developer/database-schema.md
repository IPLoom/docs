# Database Schema

IPLoom utilizes **DuckDB** for its primary data storage. DuckDB was chosen for its high-performance columnar storage, making it ideal for analytical queries over historical network data while remaining lightweight enough to run on embedded systems.

## Entity Relationship Diagram

```mermaid
erDiagram
    DEVICES ||--o{ SCAN-RESULTS : "found in"
    DEVICES ||--o{ DEVICE-PORTS : "has"
    DEVICES ||--o{ STATUS-HISTORY : "state changes"
    DEVICES ||--o{ TRAFFIC-HISTORY : "usage"
    DEVICES ||--o{ DEVICE-QUOTAS : "enforced by"
    DEVICES ||--o{ DEVICE-BLOCK-SCHEDULES : "governed by"
    
    SCANS ||--o{ SCAN-RESULTS : "contains"
    
    DEVICES {
        string id PK
        string ip
        string mac
        string display_name
        string device_type
        timestamp last_seen
        string vendor
        boolean is_trusted
        boolean is_blocked
        boolean is_manual_block
        boolean is_manual_unblock
        boolean is_quota_exceeded
        boolean is_scheduled_block
    }
    
    DEVICE-QUOTAS {
        string device_id FK
        bigint limit_bytes
        bigint current_usage
        int period_hours
        timestamp last_reset_at
        boolean enabled
    }

    DEVICE-BLOCK-SCHEDULES {
        string id PK
        string device_id FK
        string name
        string start_time
        string end_time
        string days
        boolean enabled
    }

    SCANS {
        string id PK
        string target
        string status
        timestamp started_at
        timestamp finished_at
    }
    
    SCAN-RESULTS {
        string id PK
        string scan_id FK
        string ip
        string mac
        string open_ports
    }
    
    DEVICE-PORTS {
        string device_id FK
        int port
        string service
        timestamp last_seen
    }
    
    STATUS-HISTORY {
        string id PK
        string device_id FK
        string status
        timestamp changed_at
    }
```

## Key Tables

### `devices`
The core inventory of your network. Each device has an immutable UUID primary key (`id`) referenced by all child tables and `dns_logs.duckdb`.
- **Canonical MAC Identity**: `mac` is normalized to lowercase (`aa:bb:cc:dd:ee:ff`) and protected by a `UNIQUE` index (`idx_devices_mac_unique`). Multiple `NULL` values remain allowed for Layer-3 / MAC-less hosts, while IP fallbacks only match MAC-less rows to prevent DHCP reuse hijacking.
- **VPN Linking**: Tailscale nodes live in `vpn_nodes` and optionally link to `devices.id` via a nullable `device_id` column (`idx_vpn_nodes_device_id`).
- **Policy Flags**: Tracks the current blocking state across multiple layers:
    - `is_manual_block`: Administrator manual override.
    - `is_manual_unblock`: High-priority administrator unblock (bypasses all other rules).
    - `is_quota_exceeded`: Automatically managed by the Quota service.
    - `is_scheduled_block`: Automatically managed by the Schedule service.

### `device_quotas`
Stores bandwidth consumption policies. Linked 1:1 with devices to enforce data caps over recurring periods.

### `device_block_schedules`
Stores recurring time windows for internet access restriction. Supports 7-day granularity.

### `scans` & `scan_results`
Tracks every network scan performed by the system.
- `scans` stores the metadata (duration, success/failure).
- `scan_results` is a snapshot of exactly what was found at that specific moment in time.

### `device_status_history`
Enables the "Uptime" and "Presence" analytics. Every time a device flips between `online` and `offline`, a new row is added here. This allows the UI to calculate availability percentages over any time range.

### `device_traffic_history`
Stores data consumption metrics gathered from integrations like **OpenWrt**.
- `rx_bytes` / `tx_bytes`: Cumulative data transferred.
- `down_rate` / `up_rate`: Current speed at the time of sync.

### Additional Core & Integration Tables
| Table | Purpose |
| :--- | :--- |
| `config` | Key-value runtime settings (subnets, scan intervals, MQTT, onboarding state). |
| `users` | Admin user accounts (`username`, bcrypt `hashed_password`, `is_active`, `region`). |
| `device_ports` | Deduplicated open ports, protocols, services, and banners discovered per device. |
| `scan_schedules` | Recurring background scan schedules. |
| `classification_rules` | Built-in and custom device classification rules (hostname, vendor, ports, icon, priority). |
| `device_discovery_sources` | Provenance tracking showing which scanners/integrations observed each device. |
| `integrations` | Stored configuration and enabled state for OpenWrt, AdGuard Home, TP-Link Deco, and Tailscale. |
| `vpn_nodes` | Imported remote overlay nodes (e.g., Tailscale) with IP, OS, client version, and trust state. |
| `wifi_signal_history` | Historical Wi-Fi RSSI / band telemetry collected from Deco and OpenWrt integrations. |
| `device_upstream_history` | Transition-only log of upstream parent changes (`from_parent_id`, `to_parent_id`, `connection_type`, `band`, `rssi`, `source`) for roaming history. |
| `notifications` | Persistent alert log (new devices, scans, policy events) with read/unread state. |
| `custom_assets` | Uploaded and seeded brand/device icon metadata. |
| `ssh_keys` | Reusable SSH private keys (Ed25519/RSA/ECDSA), optional passphrases (both Fernet-encrypted), optional OpenSSH certificates, and SHA-256 fingerprints. |
| `ssh_profiles` | Opt-in saved per-host SSH profiles (`ip`, `port`, `username`, `auth_type`, `key_id`, or Fernet-encrypted `password_enc`). |
| `remote_profiles` | Opt-in saved, shared VNC/RDP profiles (`protocol`, `ip`, `port`, `username`, `domain`, Fernet-encrypted `password_enc`, `ssh_tunnel`, `ssh_profile_id`). |
| `ssh_snippets` | User-saved reusable quick shell commands (`id`, `name`, `command`) for the SSH workspace. |
| `device_traffic_hourly` | Hourly bandwidth rollups (`device_id`, `hour`, `rx_bytes`, `tx_bytes`, `down_rate`, `up_rate`, `samples`) aggregated from `device_traffic_history` after 7 days. |
| `wifi_signal_hourly` | Hourly Wi-Fi signal rollups (`device_id`, `hour`, `min/avg/max_rssi`, `band`, `mesh_node`, `samples`) aggregated from `wifi_signal_history` after 7 days. |

### Separate DNS Analytics Database (`dns_db`)
High-volume AdGuard Home DNS query logs are stored in a dedicated DuckDB database (`dns_logs.duckdb`) to isolate write volume from the main inventory DB:
- `dns_domains`: Normalized domain dictionary (`id`, `domain`); orphan domains are pruned automatically when no longer referenced by `dns_logs`.
- `dns_logs`: Per-query records linked to `device_id`, `domain_id`, query type, blocked status, and timestamp.
- `dns_device_hourly`: Hourly per-device DNS aggregates (`device_id`, `hour`, `total_queries`, `blocked_queries`, `avg_response_ms`) rolled up before raw `dns_logs` are pruned.
- `dns_ip_cache`: Bounded cache mapping resolved public `A`/`AAAA` answer IPs (`ip` PK) to `domain` and `last_seen`, populated during AdGuard Home sync for `conntrack` byte attribution.
- `app_flow_usage`: Hourly per-device/per-domain flow byte rollups (`hour`, `device_id`, `domain` PK, `rx_bytes`, `tx_bytes`) populated from OpenWrt `conntrack -L` deltas (unmapped flows roll into `_unmapped_`).
- `dns_threat_domains`: Cached Abuse.ch URLhaus malicious domain list refreshed nightly and joined against `dns_domains` for threat-feed alerts.

### Additional Operational Tables (`final_scanner.duckdb`)
- `device_groups`, `group_block_schedules`, `group_quotas`: Household/logical device groups with shared access schedules and shared data caps (linked via `devices.group_id`, alongside `devices.notes` and `devices.tags`).
- `service_monitors` & `service_monitor_history`: Homelab HTTP(S)/TCP/TLS uptime & certificate expiry monitor definitions and probe history.
- `wan_speedtests`: Manual and scheduled WAN throughput (`down_mbps`, `up_mbps`), idle/loaded latency, and jitter samples.
- `wol_schedules`: Recurring Wake-on-LAN jobs evaluated by the background scheduler.

## Data Retention, Rollups & Compaction

To keep storage bounded on Raspberry Pi / SD-card deployments without losing long-term analytics, IPLoom runs an automated maintenance pipeline (`backend/app/services/maintenance/`).

### Configurable Retention Settings
All retention windows are stored in the `config` table and configurable under **Settings → Data Retention** (`0` disables pruning for that category):

| Config Key | Default | Tables Pruned |
| :--- | :---: | :--- |
| `retention_scans_days` | `30` days | `scans`, `scan_results` (skips active `running`/`queued` scans) |
| `retention_status_history_days` | `90` days | `device_status_history`, `device_upstream_history` |
| `retention_history_days` | `30` days | `device_traffic_history`, `wifi_signal_history`, their hourly rollups, `service_monitor_history`, and `wan_speedtests` |
| `retention_dns_days` | `10` days | `dns_logs`, orphan `dns_domains`, and expired `dns_device_hourly` |
| `retention_notifications_days` | `30` days | `notifications` |

### Hourly Rollups Before Deletion
Before raw high-frequency telemetry is deleted, IPLoom aggregates it into hourly buckets using `date_trunc('hour', ...)`:
- **`device_traffic_history` & `wifi_signal_history`** older than **7 days** roll into `device_traffic_hourly` and `wifi_signal_hourly`.
- **`dns_logs`** older than **`retention_dns_days`** roll into `dns_device_hourly`.
- Analytics endpoints transparently `UNION ALL` hourly rollups with recent raw rows so charts remain continuous across 30–90+ day ranges.

### Automated Nightly Maintenance & Compaction
- **Schedule:** Runs nightly at **00:00 local time** (using `config.timezone` from **Settings → General → System Timezone**, falling back to container `TZ`). Updating the timezone immediately reschedules the next run.
- **Sequential flow:**
  1. **Rollup & Prune:** Aggregates eligible raw rows into hourly tables, deletes expired rows in batches, and runs `CHECKPOINT` on both `final_scanner.duckdb` and `dns_logs.duckdb` to keep WAL files small.
  2. **Selective Compaction:** Because DuckDB `DELETE` + `CHECKPOINT` marks pages for internal reuse without shrinking the `.duckdb` file size on disk, IPLoom selectively compacts only the database(s) that had rows deleted. Compaction copies live data into a fresh temporary file via `COPY FROM DATABASE` and atomically swaps it into place (`os.replace()`).
- **Safety guards:**
  - Serialized via `maintenance_lock` (concurrent manual triggers return `409 Conflict`).
  - Respects `DUCKDB_THREADS=1`, drains background notification writes before swapping, skips compaction if scans are active, and requires sufficient free disk space (`507 Insufficient Storage` if free space is too low).

### Manual Maintenance (UI & API)
Trigger on-demand pruning, compaction, and backup/restore from [Settings → Storage & Data](../guide/settings.md#6-storage-data-retention-off-site-backup), or programmatically via the `/api/v1/system/*` endpoints documented in [API Reference — System Backup, Restore & Maintenance](api-reference.md#system-backup-restore-maintenance-constants).

![Storage & Data Maintenance Panel](../img/settings-storage.png)

## Performance Optimization

IPLoom uses specialized indexes to ensure that historical queries remain fast even after months of data collection:
- `idx_history_device_id`: Fast lookup for specific device uptime.
- `idx_traffic_timestamp`: Optimized for rendering traffic charts over time.
- `idx_scan_results_mac`: Correlation between devices and their scan history.

## Timezone and Timestamp Standard

All temporal columns (such as `last_seen`, `changed_at`, `started_at`, etc.) are standardized across the entire system:
- **Database Storage**: Timestamps are stored in UTC (timezone-naive or timezone-aware matching UTC offsets). DuckDB connections are configured globally with `SET TimeZone='UTC'`.
- **Server Local Time**: Internet access schedules, nightly maintenance (`00:00`), and calendar analytics ranges (`Yesterday`, `MTD`, `Last Month`, `YTD`) resolve using `config.timezone` (IANA via `zoneinfo` + bundled `tzdata`), falling back to the `TZ` environment variable.
- **Client Presentation**: Timezone shifting is performed presentationally on the client-side.
  - *Web UI*: ApexCharts graphs disable default UTC formatting (`datetimeUTC: false`) to automatically convert and render timestamps in the user's local browser timezone. Luxon parsed DateTimes (`parseUTC` / `formatDate`) are localized using `.toLocal()`, and the Traffic Heatmap passes exact `tz_offset` minutes to DuckDB for half-hour timezone accuracy (e.g., `Asia/Kolkata` `+05:30`).
  - *Mobile App*: Flutter's parsed DateTimes use `.toLocal()` to format and display chart labels and event streams in the device's local timezone.

## Manual Database Access

Since DuckDB is a file-based database, you can inspect it manually using the DuckDB CLI:

```bash
# Inside the container or data directory
duckdb /data/final_scanner.duckdb

# Example Query: Top 5 devices by open port count
SELECT display_name, json_array_length(open_ports) as ports 
FROM devices 
ORDER BY ports DESC 
LIMIT 5;
```

> [!CAUTION]
> Avoid modifying the database while the IPLoom service is running to prevent database locking issues.
