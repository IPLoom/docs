# IPLoom Documentation

[![Build, Test & Publish](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/actions/workflows/docker-publish.yml)
[![Version](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FIPLoom%2FIPLoom-Home-Network-Management-System%2Fmaster%2FVERSION&search=(.*)&replace=v%241&label=version&color=0f172a)](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/blob/master/VERSION)
[![GHCR](https://img.shields.io/badge/ghcr.io-iploom%2Fiploom-0f172a?logo=github)](https://github.com/IPLoom/IPLoom-Home-Network-Management-System/pkgs/container/iploom)
[![Documentation Status](https://readthedocs.org/projects/iploom/badge/?version=latest)](https://iploom.readthedocs.io/en/latest/?badge=latest)

**IPLoom** is a local-first network monitoring, device discovery, and security suite for the modern home — built with FastAPI, DuckDB, and Vue 3.

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Getting Started**

    ---

    Deploy IPLoom via Docker or local setup, explore the architecture, and connect the mobile client.

    [:octicons-arrow-right-24: Installation & Setup](getting-started/installation.md)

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

    REST API endpoints, payload schemas, and DuckDB time-series storage architecture.

    [:octicons-arrow-right-24: API Reference](developer/api-reference.md)

</div>

## Quick Navigation

| Section | Guides |
| :--- | :--- |
| **Getting Started** | [Installation & Setup](getting-started/installation.md) · [Architecture](getting-started/architecture.md) · [Mobile App](getting-started/mobile-app.md) |
| **Core Features** | [Scanning Engine](features/scanning-engine.md) · [Device Classification](features/device-classification.md) · [Access Scheduling](features/access-scheduling.md) · [Data Quotas](features/data-quotas.md) |
| **Integrations** | [MQTT](integrations/mqtt.md) · [Home Assistant](integrations/home-assistant.md) · [OpenWrt](integrations/openwrt.md) · [AdGuard Home](integrations/adguard.md) · [TP-Link Deco](integrations/deco.md) · [Tailscale](integrations/tailscale.md) |
| **Developer** | [API Reference](developer/api-reference.md) · [Database Schema](developer/database-schema.md) |
