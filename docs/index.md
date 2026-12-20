# IPLoom Documentation

[![Build, Test & Publish](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/actions/workflows/docker-publish.yml)
[![Version](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FIPLoom%2FIPLoom-Home-Network-Management-System%2Fmaster%2FVERSION&search=(.*)&replace=v%241&label=version&color=0f172a)](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/blob/master/VERSION)
[![GHCR](https://img.shields.io/badge/ghcr.io-iploom%2Fiploom-0f172a?logo=github)](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/pkgs/container/iploom)
[![Documentation Status](https://readthedocs.org/projects/iploom/badge/?version=latest)](https://iploom.readthedocs.io/en/latest/?badge=latest)

**IPLoom** is a local-first network monitoring, device discovery, and security suite for the modern home — built with FastAPI, DuckDB, and Vue 3.

![IPLoom Dashboard](img/dashboard.png)

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Getting Started**

    ---

    Deploy IPLoom via Docker or local setup, review the system architecture, and connect the mobile app.

    [:octicons-arrow-right-24: Installation & Setup](getting-started/installation.md)

-   :material-monitor-dashboard:{ .lg .middle } **User Guide**

    ---

    Tour the web UI: Dashboard, Devices, Topology, IP Occupancy, Analytics, Logs, and Settings.

    [:octicons-arrow-right-24: Dashboard & Devices](guide/dashboard-and-devices.md)

-   :material-radar:{ .lg .middle } **Core Features**

    ---

    Layer 2 ARP discovery, automatic device classification, access schedules, and data quotas.

    [:octicons-arrow-right-24: Scanning Engine](features/scanning-engine.md)

-   :material-puzzle:{ .lg .middle } **Integrations**

    ---

    Connect OpenWrt, AdGuard Home, TP-Link Deco, Tailscale VPN, MQTT, and Home Assistant.

    [:octicons-arrow-right-24: Browse Integrations](integrations/index.md)

-   :material-code-braces:{ .lg .middle } **Developer Reference**

    ---

    REST API endpoints, WebSocket streams, and DuckDB time-series storage architecture.

    [:octicons-arrow-right-24: API Reference](developer/api-reference.md)

</div>
