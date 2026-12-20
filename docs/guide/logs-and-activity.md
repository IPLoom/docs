# Logs & Activity

The **Logs & Activity** page (`/logs`) consolidates backend diagnostics, device presence changes, background worker executions, DNS queries, and historical scan records into five filterable tabs.

---

## 1. System Logs

Real-time application log viewer (`/logs?tab=all`) backed by IPLoom's structured log stream:
- Filter by **Severity Level**: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`.
- Full-text **Search** to isolate specific integration errors, scanner retries, or auth events.
- **Clear Logs** action (protected by confirmation modal) to reset the log buffer after troubleshooting.

![Logs — System Logs](../img/logs-system.png)

---

## 2. Connectivity Events

Chronological feed of every device `online` and `offline` transition (`/logs?tab=connectivity`), paired with event volume charts:
- Spot flapping Wi-Fi clients, intermittent IoT sensors, or unexpected server reboots.
- Search by device name, IP, or MAC address to inspect a single host's connection stability.

![Logs — Connectivity Events](../img/events.png)

---

## 3. Background Tasks

Execution audit log for all scheduled and manual background workers (`/logs?tab=tasks`):
- Filter by **Task Type**: `Network Scan`, `AdGuard Sync`, `OpenWRT Sync`, `Deco Sync`, `Tailscale Sync`.
- Inspect start/finish timestamps, execution duration, synced record counts, and single-line `WARNING` summaries when an external host is temporarily unreachable.

![Logs — Background Tasks](../img/logs-tasks.png)

---

## 4. DNS Query Logs

Live searchable DNS query table (`/logs?tab=dns`) synced from [AdGuard Home](../integrations/adguard.md):
- Filter by **All Queries**, **Blocked Only**, or **Allowed Only**.
- Search by domain name or client IP/device to quickly diagnose why a website or app is being blocked, or verify that tracking domains are filtered.

![Logs — DNS Query Logs](../img/logs-dns.png)

---

## 5. Scan History

Full ledger of every scheduled and manual discovery sweep (`/logs?tab=scans`):
- Displays target subnet, scan trigger, status (`done`, `running`, `interrupted`), total hosts discovered, and duration.
- See [Scanning Engine](../features/scanning-engine.md) for details on ARP discovery, port enrichment, and soft-offline retries.

![Logs — Scan History](../img/scans.png)
