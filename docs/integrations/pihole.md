# Pi-hole v6 Integration Guide

Connect a **Pi-hole v6** instance to IPLoom using its native REST API (`/api/auth`, `/api/stats/summary`, `/api/queries`, `/api/dns/blocking`) to feed the same `dns_logs.duckdb` database and unlock the full **Deep DNS Security** analytics suite.

---

## Prerequisites

- Pi-hole **v6.0+** reachable over HTTP/HTTPS from the IPLoom host (e.g. `http://192.168.1.50`).
- Pi-hole Web / App Password configured (**Settings → Web interface / API**).

---

## 1. IPLoom Configuration

1. Navigate to **Settings → Integrations → Pi-hole v6**.
2. Enter your **Pi-hole URL**, **App Password**, and **Sync Interval** (default `5` minutes).
3. Click **Test** to verify `/api/auth` + `/api/stats/summary`, then **Save** and **Sync**.

![Settings — Pi-hole v6 Configuration](../img/settings-pihole.png)

4. Open **Integrations → Pi-hole v6** to view 24-hour query volume, blocked count, block ratio, average resolution latency, and trigger manual syncs.

![Pi-hole v6 Integration Dashboard](../img/integrations-pihole.png)

---

## 2. What Gets Synced

- Incremental query log sync using Pi-hole v6's `from` cursor so already-ingested queries are skipped.
- Automatic device attribution by client IP/hostname, `etld1` root-domain extraction, semantic domain categorization, cache-hit detection, and `rcode` normalization.
- Feeds **Analytics → DNS Security** (Resolver Health, Newly Observed Domains, NXDOMAIN/DGA spikes, Tunneling, Beaconing, DoH Bypass, and Root Domain Rollup) identically to AdGuard Home.
