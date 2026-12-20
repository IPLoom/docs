# System Architecture

**IPLoom** is a modular, local-first home network monitoring suite. It pairs an asynchronous FastAPI backend and DuckDB analytical storage with a reactive Vue 3 frontend to deliver real-time LAN visibility.

## Architecture Overview

The system is split into three main layers:

1. **Frontend (Presentation Layer)**: Vue 3 SPA communicating with the backend via REST APIs and WebSockets.
2. **Backend (Application Layer)**: FastAPI service managing authentication, API routes, policy evaluation, and orchestration.
3. **Workers (Discovery & Sync Layer)**: Asynchronous background loops handling low-level network scanning, integration polling, MQTT publishing, and nightly storage maintenance.

### System Flow Diagram

```mermaid
graph TD
    User((User)) <--> UI[Vue 3 Frontend]
    UI <--> API[FastAPI Backend]
    
    subgraph "Backend Processes"
        API <--> DB[(DuckDB)]
        API <--> Cache[In-Memory State]
        
        subgraph "Workers"
            Scanner[Discovery Worker]
            Scheduler[Task Scheduler]
            MQTT[MQTT Service]
        end
        
        Scheduler --> Scanner
        Scanner -- "Scan Results" --> API
        Scanner -- "ARP/Ping/Port" --> LAN{Local Network}
        API -- "Broadcast State" --> MQTT
    end
    
    MQTT <--> Broker[MQTT Broker]
    Broker <--> HA[Home Assistant]
    API <--> AdGuard[AdGuard Home]
    API <--> OpenWrt[OpenWrt Router]
```

---

## Core Design Principles

### 1. Local IP Scan as the Definitive Source of Truth
The central tenet of IPLoom is that **local network sweeps are the absolute source of truth**.
- IPLoom does **not** rely on third-party router client tables to decide whether a LAN device is online.
- It actively broadcasts Layer 2 ARP requests and parallel ICMP Ping sweeps directly on the local subnet.
- **Integrations (OpenWrt, AdGuard Home, TP-Link Deco) only enrich this truth**: they attach bandwidth usage, DHCP leases, Wi-Fi RSSI, mesh satellite topology, and DNS query metrics to scanner-verified devices.

### 2. Scheduled vs. Streaming Discovery Scans
- **Scheduled Scans (Automatic)**: A background worker sweeps configured subnets on a user-defined interval and persists device state and history to DuckDB.
- **Instant Streaming Scans (Radar)**: Manual subnet sweeps stream discovered hosts in real time via `/api/v1/discovery/scan/stream` without mutating the persistent inventory until you choose to onboard a device.

### 3. Dynamic Topology & Mesh Mapping
The [Topology](../guide/topology-and-occupancy.md) view builds a *Gateway → Satellite APs → Clients* tree using `parent_id` links populated from TP-Link Deco and OpenWrt syncs.

### 4. Custom Brands & Classification Hierarchy
Device identity resolves through a prioritized pipeline: manual per-device overrides → custom classification rules → built-in OUI/hostname/port rules → uploaded custom brand/icon assets.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Web Frontend** | [Vue 3](https://vuejs.org/) (Composition API), [PrimeVue 4](https://primevue.org/), [Tailwind CSS](https://tailwindcss.com/), [Vite](https://vitejs.dev/), [Lucide Vue](https://lucide.dev/), ApexCharts |
| **Backend** | [FastAPI](https://fastapi.tiangolo.com/), [Uvicorn](https://www.uvicorn.org/), Scapy (Layer 2 ARP), `asyncio` (parallel ping & port scans), `paho-mqtt`, `httpx` |
| **Storage** | [DuckDB](https://duckdb.org/) — split across `/data/final_scanner.duckdb` (core inventory & history) and `/data/dns_logs.duckdb` (high-volume DNS telemetry). See [Database Schema](../developer/database-schema.md). |
| **Mobile Client** | Flutter (Android/iOS). See [Mobile Application](mobile-app.md). |

---

## Communication Patterns

- **REST API**: Standard JSON CRUD, analytics, and integration endpoints under `/api/v1` (see [API Reference](../developer/api-reference.md)).
- **WebSockets**: Interactive remote shell (`/api/v1/ssh/ws/{ip}`) and real-time alert streaming (`/api/v1/notifications/ws`), authenticated via `verify_ws_token()`.
- **Background Workers**: Dedicated loops for scheduled scans, integration syncs, access-control policy evaluation (every 60s), and nightly retention rollups/compaction.

## Deployment Strategy

IPLoom ships as a **monolithic multi-arch Docker image** (`linux/amd64`, `linux/arm64`) bundling the Nginx-served Vue UI and FastAPI backend under `supervisord`. For setup instructions and `network_mode: host` requirements, see [Installation & Setup](installation.md).
