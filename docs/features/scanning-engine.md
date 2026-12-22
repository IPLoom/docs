# Scanning Engine

The Scanning Engine is the heart of IPLoom. It is designed to be resilient, fast, and capable of operating across different network environments (Linux vs. Windows, Docker vs. Bare Metal).

## Discovery Logic

IPLoom uses a multi-layered approach to ensure 100% device parity. It prioritizes low-level hardware discovery but includes high-level network fallbacks.

### Discovery Sequence

```mermaid
sequenceDiagram
    participant S as Scheduler/User
    participant W as Scan Worker
    participant N as Network (LAN)
    participant D as Database
    
    S->>W: Trigger Scan (Target Subnet)
    W->>D: Set status: 'running'
    
    rect rgb(240, 240, 240)
        Note over W, N: Phase 1: Network Discovery
        W->>N: Scapy Layer 2 ARP Broadcast
        N-->>W: ARP Responses (MAC + IP)
        W->>N: Parallel ICMP Ping Sweep (Fallback)
        N-->>W: Ping Responses
    end
    
    W->>W: Merge & Deduplicate Results
    
    rect rgb(240, 240, 240)
        Note over W, N: Phase 2: Device Enrichment
        W->>N: rDNS Hostname Lookup
        W->>N: Targeted TCP Port Scan
        N-->>W: Open Ports & Banners
    end
    
    W->>D: Save Scan Results
    W->>D: Upsert Device Inventory
    
    rect rgb(230, 245, 255)
        Note over W, N: Phase 3: Strict Scan-Only Presence & Grace Queue
        W->>D: Mark ping_scan 'offline' if last_seen < job_start
        W->>W: Enqueue missing 'online' devices in memory (_pending_offline)
        Note over W: Integrations (OpenWrt/Deco/AdGuard) only enrich metadata
    end

    W->>D: Set status: 'done'

    loop Every 30s (only while queue non-empty)
        W->>N: Re-probe queued IPs (ARPScanner + PingScanner)
        alt Device responds
            W->>D: Mark ping_scan 'online' & remove from queue silently
        else Still unreachable after offline_grace_minutes
            W->>D: Set status: 'offline' (history changed_at = first_ts)
            W->>W: Publish MQTT offline + watched alert
        end
    end
```

### ⚡ Real-Time Subnet Streaming Scan (Radar)
To make discovery scans responsive and avoid HTTP connection timeouts (common with synchronous sweeps on large subnets), IPLoom provides a real-time streaming endpoint:
- **Endpoint:** `GET`/`POST` `/api/v1/discovery/scan/stream`
- **Format:** Newline-Delimited JSON (NDJSON) or Server-Sent Events.
- **Payload Stream:**
  1. `{"event": "start", "subnet": "192.168.1.0/24"}` (sent immediately to establish connection)
  2. `{"event": "device", "device": { ... }}` (sent progressively as each IP completes scanning)
  3. `{"event": "complete"}` (closing event)
- **Safety Guarantee:** Unlike full database scans, subnet scans **do not write/update the primary SQL database ledger**. Devices are kept in-memory for auditing, allowing users to select and manually onboard newly discovered nodes without polluting the ledger automatically.

![Live Subnet Streaming Discovery (Radar)](../img/discovery-modal.png)

---

## Discovery Methods

### 1. Scapy ARP Discovery (Preferred)
Scapy generates raw Ethernet frames with ARP requests addressed to the broadcast MAC (`ff:ff:ff:ff:ff:ff`).
- **Pros**: Extremely fast; bypasses OS-level IP restrictions; reliably captures MAC addresses.
- **Cons**: Requires `root` or `Administrator` privileges; requires `network_mode: host` in Docker.

### 2. Parallel Ping Sweep (Fallback)
If Layer 2 access is restricted (common on Windows without Npcap or in bridge-mode Docker), IPLoom pivots to a Layer 3 ICMP ping sweep.
- **Logic**: Uses `asyncio.Semaphore` to ping hundreds of IPs simultaneously.
- **MAC Resolution**: After a successful ping, IPLoom attempts to resolve the MAC address by querying the system's local ARP cache (`arp -a`).

## Enrichment Phase

Once a device is found, IPLoom performs "Enrichment" to gather more metadata:

### Port Scanning
Instead of scanning all 65,535 ports, IPLoom uses a **Targeted Port Strategy**:
1.  **Rule-Based Ports**: It extracts all ports defined in your **Classification Rules**.
2.  **Basics**: It always checks common infrastructure ports (80, 443, 22, 1883, 8123, etc.).
3.  **Deep Audit**: If a manual "Deep Audit" is triggered, it scans the top 1000 common ports.

### Hostname Resolution
Performs reverse DNS lookups to identify local network names (e.g., `raspberrypi.local`).

### Vendor Lookup (OUI)
IPLoom uses a multi-service fallback chain to identify device manufacturers:
1.  **Local OUI Cache**: Checks a local database of common MAC prefixes.
2.  **External API Chain**: Iteratively queries `macvendors.com`, `macvendors.co`, and `maclookup.app`.
3.  **Rate-Limit Handling**: If any service returns a `429 Too Many Requests`, IPLoom engages a **1-hour global cool-down** to prevent further spamming and protect your IP reputation.

## Reliability: Strict Scan-Only Presence & In-Memory Grace Queue

To prevent dashboard "flickering" and eliminate ghost `online` states caused by cached DHCP leases or stray DNS queries:

### 1. Strict Scan-Only Source of Truth
Only **`ping_scan`** (Scapy **ARP** + **ICMP ping** discovery) decides whether a device is `online` or `offline`. Integrations (**OpenWrt**, **TP-Link Deco**, **AdGuard Home**) strictly **enrich** metadata, Wi-Fi RSSI, DHCP, DNS, and traffic — they update `last_seen` but never force or hold a device `online`.

### 2. In-Memory Offline Grace Queue
When `ping_scan` misses a previously `online` device:
1. It is buffered in an **in-memory** queue (`_pending_offline[device_id] = first_ts`) — zero schema migrations and zero DB writes during transient Wi-Fi flaps.
2. A lightweight `offline_monitor_loop()` ticks every **30 seconds** (sleeping immediately when the queue is empty) and re-probes queued IPs using the same `ARPScanner` + `PingScanner` discovery probes.
3. If the device responds before **`offline_grace_minutes`** (default `5`, configurable `0–60` in **Settings → Discovery & Monitoring → Automated Discovery**; `0` = instant offline), it is removed silently with **zero** fake offline/online history rows or alerts.
4. If it remains unreachable past the grace window, it is confirmed `offline` with `device_status_history.changed_at = first_ts` (the exact timestamp it first entered the queue), while `devices.last_seen` preserves the true `max_last_seen` across sources.

Live queued devices appear inside **Logs & Activity → Connectivity** (see [Logs & Activity](guide/logs-and-activity.md)).

## Worker Architecture

The scanning logic runs in a dedicated `scan_runner_loop`:
- **Concurrency Control**: A semaphore limits the number of simultaneous device enrichments to prevent network congestion or CPU spikes on low-power devices like Raspberry Pi.
- **Stale Scan Cleanup**: On startup, the system automatically marks any `running` or `queued` scans from a previous session as `interrupted`.

Every completed scan is recorded in **Logs & Activity → Scan History**:

![Scan History Log](../img/scans.png)

## Troubleshooting

For Windows Npcap installation, Administrator permissions, and firewall checks, see [Installation & Setup — Windows Troubleshooting](../getting-started/installation.md#windows-troubleshooting).
