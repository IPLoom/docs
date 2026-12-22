# FAQ & Recovery

Quick answers for common operational, tuning, and recovery scenarios. For provider-specific issues, see the troubleshooting section inside each [Integration Guide](../integrations/index.md) or [Installation — Windows Troubleshooting](installation.md#windows-troubleshooting).

---

## Raspberry Pi & Low-Power ARM Tuning

IPLoom is engineered to run smoothly on Raspberry Pi (ARM64) and SD-card storage:

- Keep `DUCKDB_THREADS=1` and `WORKERS=1` in your `docker-compose.yml` to prevent CPU contention and DuckDB write lock conflicts.
- Set bounded retention windows in **Settings → Storage & Data** (defaults: `30` days for scans/history, `10` days for raw DNS logs).
- Nightly maintenance runs at **00:00 local time** (`TZ`) to roll up hourly telemetry, prune expired rows, checkpoint WAL files, and selectively compact `.duckdb` files.

---

## Forgot Admin Password / Resetting Auth

IPLoom locks `/api/v1/auth/register` once the first admin account exists. If you lose access:

1. Stop the container:
   ```bash
   docker compose stop
   ```
2. Remove the user row from `/data/final_scanner.duckdb` using the DuckDB CLI:
   ```bash
   duckdb ./data/final_scanner.duckdb "DELETE FROM users;"
   ```
3. Restart the container (`docker compose up -d`) and open the UI to register a fresh admin account.

> [!WARNING]
> Always stop the IPLoom container before opening `final_scanner.duckdb` with the CLI to avoid database lock errors.

---

## Recovering from a Database Lock or Corrupt WAL

If the container was forcefully killed mid-write and refuses to start with a DuckDB lock/WAL error:

1. Stop the container (`docker compose down`).
2. Back up `./data` to a safe copy.
3. Verify no stale `uvicorn` or `duckdb` process holds the file open (`lsof ./data/final_scanner.duckdb`).
4. Start the container again (`docker compose up -d`). If a backup snapshot is needed, restore your latest `.duckdb` backup into `./data/final_scanner.duckdb` (or via **Settings → Storage & Data** once running).

---

## Scanning Multiple Subnets

You can monitor multiple VLANs or subnets if the IPLoom host has routing/interface access to them:

- Enter comma-separated CIDR blocks in **Settings → Discovery & Monitoring** (e.g., `192.168.0.0/24,192.168.10.0/24`).
- Layer 2 ARP discovery works on directly attached subnets; routed remote subnets automatically fall back to parallel ICMP ping sweeps.

---

## Devices Appear Online/Offline Repeatedly (Flapping)

IPLoom already performs **3 intra-scan retries** and requires **3 consecutive missed full scans** before marking a device `offline`. If a sleepy IoT or mobile device still flaps:

- Increase the scan interval slightly in **Settings → Discovery & Monitoring** (e.g., from 5 minutes to 10 minutes).
- Check **Logs & Activity → Connectivity Events** to verify whether the device is genuinely dropping off Wi-Fi or roaming between mesh nodes.

---

## Web SSH Terminal or Live Notifications Disconnect Behind a Proxy

Both features use WebSockets (`/api/v1/ssh/ws/{ip}` and `/api/v1/notifications/ws`). Ensure your reverse proxy forwards `Upgrade` and `Connection: upgrade` headers and uses a long `proxy_read_timeout` (see [Installation — Reverse Proxy & HTTPS](installation.md#8-reverse-proxy-https-websockets)).
