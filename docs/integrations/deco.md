# TP-Link Deco Mesh Integration

Integrate your TP-Link Deco Mesh network with IPLoom to unlock real-time Wi-Fi client tracking, mesh satellite nodes mapping, signal strength history, and physical topology trees.

---

> [!NOTE]
> Like all IPLoom integrations, TP-Link Deco **enriches** scanner-discovered devices with mesh node placement (`deco_node`), Wi-Fi band, RSSI signal strength, and link speeds. See [System Architecture](../getting-started/architecture.md#1-local-ip-scan-as-the-definitive-source-of-truth).

---

## How it Works

IPLoom includes a built-in reverse-engineered client for TP-Link Deco Mesh routers written in pure Python. It communicates with the local router's administrative CGI endpoints without relying on external cloud APIs or proprietary libraries.

- **Encrypted Login Handshake:** Supports newer firmware authentication protocols using dynamic AES key/IV generation and RSA password encryption.
- **Legacy MD5 Login:** Includes an automatic fallback to legacy MD5-based logins for older firmware models.
- **Topology Tree Structure:** Queries both the primary node and satellites to map physical parent-child connections.

---

## 1. Prerequisites

- A local TP-Link Deco Mesh network (e.g. Deco M4, M5, X20, X60, etc.).
- Administrative password for your Deco network (set during initial setup via the Deco mobile app).
- Network routing that allows the IPLoom host to reach the primary Deco node IP address (usually the default gateway `192.168.68.1` or `192.168.0.1`).

---

## 2. Configuration in IPLoom

1. Navigate to **Settings → Integrations → TP-Link Deco** in IPLoom.
2. Fill in the connection settings:
   - **Host:** IP address of your primary Deco router (e.g., `192.168.0.1`).
   - **Password:** Router admin interface password.
3. Click **Test** to verify settings, then **Save**.

![Settings — TP-Link Deco Configuration](../img/settings-deco.png)

4. Open **Integrations → TP-Link Deco** to view mesh nodes and associated wireless clients.

![TP-Link Deco Integration Dashboard](../img/integrations-deco.png)

Once saved, a background scheduler runs a synchronization job at regular intervals (default: every 60 seconds) and feeds parent-child links into the [Network Topology](../guide/topology-and-occupancy.md) view.

![Mesh Topology Tree](../img/topology.png)

---

## 3. Data Sync Flow

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant D as Deco Client (IPLoom)
    participant R as Primary Deco Router
    participant DB as DuckDB Database

    S->>D: Trigger Sync
    D->>R: Authenticate (AES/RSA Handshake)
    R-->>D: Return stok Session Token
    D->>R: GET admin/device?form=device_list (Satellite Nodes)
    R-->>D: Return Node details (CPU, RAM, MAC)
    D->>R: GET admin/client?form=client_list (Associated Clients)
    R-->>D: Return associated Wi-Fi metrics (RSSI, speeds)
    D->>DB: Record Wi-Fi Signal History
    D->>DB: Update device parent_id relationships
```

---

## 4. Attributes Captured & Logged

During each sync, IPLoom updates the following fields in the database for each associated client:

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `deco_node` | `TEXT` | Name of the specific Deco satellite node the device is connected to. |
| `connection_type` | `TEXT` | Attributed connection interface (`wireless` or `wired`). |
| `wlan_band` | `TEXT` | Active band interface (`2.4GHz` or `5GHz`). |
| `wlan_rssi` | `INTEGER` | Wi-Fi signal strength in dBm or signal level (0-5). |
| `up_speed` / `down_speed` | `BIGINT` | Real-time byte-rate indicators. |

### Signal Strength Timeline
Every RSSI value fetched is logged to the `wifi_signal_history` table (`id`, `device_id`, `rssi`, `band`, `mesh_node`, `source = 'deco'`, `timestamp`) and charted on each wireless device's **Network & Security** tab:

![Wireless Client RSSI Signal History](../img/device-details-wifi.png)

---

## 5. Troubleshooting

- **Deco Connection Refused:** Make sure the IP address corresponds to your *primary* Deco unit. Satellite units do not run the administrative CGI API.
- **Login Failures:** Try logging into the Deco router's local web panel via your browser (`http://<deco-ip>`) to verify your admin password.
- **Topology nodes aren't updating:** The background sync maps MAC addresses to associate parent nodes. Make sure the network scanner has run at least once to discover the nodes' hardware interfaces.
