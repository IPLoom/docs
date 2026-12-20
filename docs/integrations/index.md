# Integrations

IPLoom integrates with your router, DNS resolver, mesh Wi-Fi, VPN overlay, and smart home platform to enrich discovered devices with real-time telemetry and controls.

> [!IMPORTANT]
> **Enrichment vs. Source of Truth:** The local network scanner (ARP + Ping sweep) is the primary source of truth for LAN devices. Integrations enrich existing devices with Wi-Fi RSSI, DNS analytics, traffic stats, and firewall controls. See [System Architecture](../getting-started/architecture.md#1-local-ip-scan-as-the-definitive-source-of-truth).

![Integrations Configuration in Settings](../img/settings-integrations.png)

<div class="grid cards" markdown>

-   :material-router-wireless:{ .lg .middle } **OpenWrt Router**

    ---

    Sync DHCP leases, track per-device bandwidth via `nlbwmon`, and enforce instant firewall blocks.

    [:octicons-arrow-right-24: OpenWrt Guide](openwrt.md)

-   :material-shield-check:{ .lg .middle } **AdGuard Home**

    ---

    Pull DNS query logs, blocked domains, and per-device 24-hour DNS analytics.

    [:octicons-arrow-right-24: AdGuard Guide](adguard.md)

-   :material-wifi:{ .lg .middle } **TP-Link Deco Mesh**

    ---

    Track mesh satellite nodes, Wi-Fi frequency bands (`2.4GHz`/`5GHz`), and RSSI signal history.

    [:octicons-arrow-right-24: Deco Guide](deco.md)

-   :material-vpn:{ .lg .middle } **Tailscale VPN**

    ---

    Sync remote tailnet nodes, OS/client versions, and audit VPN trust status.

    [:octicons-arrow-right-24: Tailscale Guide](tailscale.md)

-   :material-broadcast:{ .lg .middle } **MQTT Broker**

    ---

    Publish real-time device presence (`home`/`not_home`) and metadata to any MQTT broker.

    [:octicons-arrow-right-24: MQTT Guide](mqtt.md)

-   :material-home-assistant:{ .lg .middle } **Home Assistant**

    ---

    Auto-register discovered devices as `device_tracker` entities via MQTT Discovery.

    [:octicons-arrow-right-24: Home Assistant Guide](home-assistant.md)

</div>

## Capability Matrix

| Integration | Protocol | Pull / Push | Key Capabilities |
| :--- | :--- | :--- | :--- |
| **OpenWrt** | LuCI JSON-RPC (`ubus`) | Pull (15m) | DHCP leases, `nlbwmon` traffic, instant block, schedules, quotas |
| **AdGuard Home** | REST API | Pull (5m) | DNS query logs, block detection, per-device 24h DNS stats |
| **TP-Link Deco** | Local CGI (AES/RSA) | Pull (1m) | Satellite node mapping, RSSI history, band & speed metrics |
| **Tailscale** | Tailscale REST API | Pull (15m) | Tailnet node inventory, online status, trust auditing |
| **MQTT / HA** | MQTT (`paho-mqtt`) | Push (Real-time) | Presence topics, LWT health, Home Assistant auto-discovery |
