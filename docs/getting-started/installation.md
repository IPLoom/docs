# Setup Guide

IPLoom is designed to be flexible. You can run it as a production-ready Docker container, set it up manually for development, or install the companion Mobile App.

## 📱 Mobile App (Android Companion)

Install the companion Android app for real-time presence tracking, push notifications, and local SSH terminal management. See the [Mobile Application Guide](mobile-app.md) for setup instructions.

[:material-download: Download Android APK](../assets/iploom-mobile.apk){ .md-button .md-button--primary }

---

## 🐋 Docker Image

The official IPLoom Docker image is available on GitHub Container Registry (GHCR):

```bash
docker pull ghcr.io/iploom/iploom:latest
```

[View on GHCR →](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/pkgs/container/iploom)

---

## 🐋 Docker Setup (Recommended)

Docker is the easiest way to get IPLoom running with all its dependencies pre-configured.

### 1. Requirements
- Docker and Docker Compose.
- **Linux Host**: Highly recommended for full Scapy performance (`network_mode: host`).

### 2. Environment Variables

Configure the container behavior using these environment variables:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `APP_ENV` | `production` | Set to `development` for debug logging. |
| `SECRET_KEY` | *(auto-generated)* | JWT signing secret. If unset, a random key is generated and persisted to `/data/.secret_key`. |
| `CORS_ORIGINS` | `http://localhost,http://localhost:5173` | Comma-separated list of allowed CORS origins. |
| `DB_PATH` | `/data/final_scanner.duckdb` | Path to the database file inside the container. |
| `DB_SCHEMA_PATH` | `app/schema.sql` | Path to the schema file inside the container. |
| `DUCKDB_THREADS` | `1` | DuckDB worker threads (`1` recommended for Raspberry Pi / ARM). |
| `DUCKDB_MEMORY_LIMIT` | `1GB` (`256MB` in Compose) | Main DuckDB memory cap before spilling to disk (keep well below container RAM limit). |
| `DUCKDB_DNS_MEMORY_LIMIT` | `512MB` (`128MB` in Compose) | DNS DuckDB memory cap before spilling to disk. |
| `ASSETS_DIR` | `/data/assets` | Directory for uploaded custom brand and device icons. |
| `WORKERS` | `1` | Number of Uvicorn workers (**must stay `1`** — DuckDB single-writer locking and in-process schedulers require a single worker). |
| `TZ` | `UTC` | Default container timezone (e.g., `Asia/Kolkata`, `America/New_York`; `tzdata` is bundled). Can also be changed live anytime in **Settings → General → System Timezone**. |

### 3. Docker Compose
Create a `docker-compose.yml` file:

```yaml
services:
  iploom:
    image: ghcr.io/iploom/iploom:latest
    container_name: iploom
    network_mode: host # Required for Scapy discovery (ports: is ignored in host mode)
    volumes:
      - ./data:/data
    environment:
      - TZ=UTC
      - APP_ENV=production
      - DB_PATH=/data/final_scanner.duckdb
      - DUCKDB_THREADS=1
    restart: unless-stopped
```

### 4. Persistent Storage
All persistent state (`final_scanner.duckdb`, `dns_logs.duckdb`, `.secret_key`, `ssh_known_hosts`, `openwrt_stats.json`, `assets/`, `system.jsonl`, `discovery.json`) is stored under **`/data`** inside the container. Map a single host directory to `/data`:

```yaml
volumes:
  - ./data:/data
```

> [!NOTE]
> Avoid mounting to `/app/data` or leaving `/data` unmapped — Docker will auto-create an anonymous volume for `/data`.

### 5. Networking Requirements (Linux)
The scanner requires raw socket access to perform ARP requests.
- **Host Mode** (`network_mode: host`): Gives the scanner full access to the host network interface. **Recommended.**
- **Bridge Mode**: If using bridge mode, MAC address resolution will be limited to the container's virtual interface.

> [!IMPORTANT]
> For Linux deployments, always use `network_mode: host` to allow the scanner full access to the network interface.

### 6. Launch & Sign In
```bash
docker compose up -d
```
Access the UI at `http://localhost` (port 80). On first launch, register your administrator account and complete the onboarding wizard; on subsequent visits, sign in with your credentials.

![IPLoom Sign In](../img/login.png)

### 7. Upgrading Docker
Before upgrading, download a backup from **Settings → Storage & Data** (or copy your `./data` directory), then pull the latest image and recreate the container:

```bash
docker compose pull
docker compose up -d
```

Database schema migrations run automatically on startup while preserving `/data`.

### 8. Reverse Proxy & HTTPS (WebSockets)
If you expose IPLoom behind Nginx, Caddy, or Traefik over HTTPS, enable WebSocket upgrade headers so the **Integrated SSH Terminal** (`/api/v1/ssh/ws/{ip}`) and **Live Notifications** (`/api/v1/notifications/ws`) work properly.

=== "Nginx"

    ```nginx
    server {
        listen 443 ssl http2;
        server_name iploom.local;

        location / {
            proxy_pass http://127.0.0.1:80;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            # Required for SSH Terminal & Live Notifications WebSockets
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_read_timeout 3600s;
        }
    }
    ```

=== "Caddy"

    ```caddyfile
    iploom.local {
        reverse_proxy 127.0.0.1:80
    }
    ```
    *(Caddy forwards WebSocket upgrade headers automatically.)*

> [!NOTE]
> Remember to add your external HTTPS origin to `CORS_ORIGINS` (e.g., `CORS_ORIGINS=https://iploom.local`) in `docker-compose.yml`.

---

## 💻 Manual Development Setup

If you want to contribute to the project or run it natively:

### Backend (FastAPI)
1.  **Install Python 3.9+**.
2.  **Install Npcap (Windows Only)**: Required for Scapy.
3.  **Setup Environment**:
    ```bash
    cd backend
    python -m venv venv
    source venv/bin/activate # or venv\Scripts\activate
    pip install -r requirements.txt
    ```
4.  **Run**:
    ```bash
    # Note: Must run as Admin/Sudo for scanning
    python -m uvicorn app.main:app --reload --port 8000
    ```

### Frontend (Vue 3)
1.  **Install Node.js**.
2.  **Setup**:
    ```bash
    cd ui
    npm install
    ```
3.  **Run**:
    ```bash
    npm run dev
    ```

---

## 🛠️ Windows Troubleshooting

### 1. Install Npcap
The scanner uses Scapy, which requires a packet capture driver on Windows.
- Download and install **[Npcap](https://npcap.com/#download)**.
- **IMPORTANT**: Ensure "Install Npcap in WinPcap API-compatible Mode" is checked during installation.

### 2. Run as Administrator
Sending raw network packets (ARP) requires high-level privileges. Always open your terminal (PowerShell or CMD) as **Administrator** before running the backend.

### 3. Automatic Fallback
The system includes a smart fallback. If raw ARP packets are restricted by your security policy, IPLoom will automatically pivot to a **Parallel Ping Sweep**. This ensures devices are found even without specialized drivers.

### 4. Firewall
If devices are not being found:
- Ensure the devices are on the same subnet as the host.
- Temporarily disable host firewall to test if ARP packets are being blocked.
