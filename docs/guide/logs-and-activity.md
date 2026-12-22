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
- **Live Offline Grace Queue**: When devices missed by ARP/ping are being monitored before confirming `offline`, a compact amber banner card appears at the top (plus a count pill on the **Connectivity** tab) showing each queued device, IP, queue start time, and remaining countdown (`GET /api/v1/devices/pending-offline`). Hidden automatically when empty.
- Spot flapping Wi-Fi clients, intermittent IoT sensors, or unexpected server reboots.
- Search by device name, IP, or MAC address to inspect a single host's connection stability.

![Logs — Connectivity Events](../img/events.png)

---

## 3. Background Tasks

Execution audit log for all scheduled and manual background workers (`/logs?tab=tasks`):
- Filter by **Task Type**: `Network Scan`, `AdGuard Sync`, `Pi-hole Sync`, `OpenWRT Sync`, `Deco Sync`, `Tailscale Sync`, `Port Drift`.
- Wrapped, fixed-width layout with zero horizontal overflow. Click any row to open the **Log Detail Modal** (wrapped by default with line-wrap toggle, pretty-printed Details JSON, full traceback, and **Copy JSON**).

![Logs — Background Tasks](../img/logs-tasks.png)

![Logs — Task Event Detail Modal](../img/logs-task-modal.png)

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
