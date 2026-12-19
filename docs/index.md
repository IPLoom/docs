# IPLoom Documentation

Welcome to the official documentation for **IPLoom** — a local-first network monitoring, device discovery, and security suite for the modern home.

## Getting Started

- **[Installation & Setup](setup_guide.md)** — Deploy IPLoom via Docker or local setup.
- **[Architecture Overview](architecture.md)** — Tech stack, data flow, and system design.
- **[Mobile Application](mobile_app.md)** — Companion client with built-in SSH terminal.

## Core Features

- **[Scanning Engine](scanning_engine.md)** — Layer 2 ARP discovery, ping sweeps, and port scanning.
- **[Device Classification](classification_rules.md)** — Rule-based hardware identification.
- **[Internet Access Scheduling](internet_access_scheduling.md)** — Recurring time-window blocking rules.
- **[Internet Data Quotas](internet_data_quotas.md)** — Per-device bandwidth limits and enforcement.

## Integrations

Connect IPLoom to your router, DNS server, mesh Wi-Fi, VPN, and smart home:

| Integration | Capabilities | Guide |
| :--- | :--- | :--- |
| **MQTT & Home Assistant** | Real-time presence publishing and HA MQTT Discovery | [MQTT Guide](mqtt_integration.md) · [HA Guide](home_assistant_integration.md) |
| **OpenWrt Router** | DHCP leases, `nlbwmon` traffic stats, instant device blocking | [OpenWrt Guide](openwrt_integration.md) |
| **AdGuard Home** | DNS query analytics, per-device query & block metrics | [AdGuard Guide](adguard_integration.md) |
| **TP-Link Deco Mesh** | Wi-Fi RSSI history, frequency bands, mesh node topology | [Deco Guide](deco_integration.md) |
| **Tailscale VPN** | Overlay tailnet node tracking and trust auditing | [Tailscale Guide](tailscale_integration.md) |

## Developer Resources

- **[API Reference](api_reference.md)** — REST endpoints and payload schemas.
- **[Database Schema](database_schema.md)** — DuckDB tables and historical metrics layout.
