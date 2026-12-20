# MQTT Broker Integration

IPLoom can publish real-time device presence and metadata to any MQTT broker (such as Mosquitto or EMQX), enabling event-driven home automations and third-party consumers.

## Data Pipeline

```mermaid
graph LR
    Scanner[Network Scanner] -->|Updates Status| DB[(DuckDB)]
    Scanner -->|Trigger| MQTT[MQTT Service]
    
    subgraph "Messaging Layer"
        MQTT -->|Publish| Broker[MQTT Broker]
    end
    
    subgraph "Consumers"
        Broker -->|Discovery & State| HA[Home Assistant]
        Broker -->|Subscribe| Custom[Custom Automations / Node-RED]
    end
```

## Configuration

1. Go to **Settings → Integrations → MQTT**.
2. Toggle **Enabled** on.
3. Enter your **Broker Host** (e.g., `192.168.1.50`), **Port** (default `1883`), and optional credentials.
4. Define a **Base Topic** (default: `network_scanner`).
5. Click **Test** to verify broker connectivity, then **Save**.

![MQTT Configuration in Settings](../img/settings-mqtt.png)

## Topic Structure

Each device is identified by `unique_id = iploom_{mac_without_colons_lowercase}`:

| Topic | Description | Payload Example |
| :--- | :--- | :--- |
| `{base_topic}/devices/{unique_id}/status` | Device presence (`retain=true`). | `online` or `offline` |
| `{base_topic}/devices/{unique_id}/attributes` | Rich metadata JSON (`retain=true`). | `{"ip_address": "192.168.1.42", "vendor": "Apple"}` |
| `{base_topic}/status` | IPLoom service health (LWT). | `online` or `offline` |

## Home Assistant Auto-Discovery

When connected to a broker shared with Home Assistant, IPLoom automatically publishes MQTT Discovery payloads to register every device as a `device_tracker` entity.

> [!TIP]
> See the [Home Assistant Integration Guide](./home-assistant.md) for discovery payload schemas, icon mappings, Lovelace cards, and automation examples.

## Technical Details

The MQTT service (`app/services/mqtt.py`) maintains a persistent connection using `paho-mqtt` with a **Last Will and Testament (LWT)** so consumers are immediately notified (`offline`) if the IPLoom container stops unexpectedly.

> [!TIP]
> Use **MQTT Explorer** to subscribe to `{base_topic}/#` and verify live payloads before wiring up automations.
