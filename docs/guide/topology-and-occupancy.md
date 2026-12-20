# Topology & IP Occupancy

IPLoom provides two spatial views of your local network: an interactive **Topology** graph for visualising physical/wireless links and open ports, and an **IP Occupancy** map for tracking subnet address allocation.

---

## Network Topology

The **Topology** page (`/topology`) renders a physics-based node-link graph mapping how devices connect across your LAN (*Gateway → Mesh Satellites / APs → Client Devices*).

### Node Status & Visual Legend
Every node displays a color-coded status halo in the top-left legend:

| Status | Color | Meaning |
| :--- | :---: | :--- |
| **ACTIVE** | Blue / Cyan | Device is online and healthy. |
| **INSECURE** | Amber | Device exposes an insecure or sensitive port (e.g., Telnet, unencrypted HTTP/SMB). |
| **THREAT** | Red | Device is flagged as untrusted or blocked with security alerts. |

### Interactive Controls
- **Filter by Port**: Narrow the graph to devices exposing a specific TCP port (e.g., `22`, `80`, `443`, `1883`).
- **Find Device**: Search and highlight a specific host, dimming unrelated nodes for clarity.
- **Show Ports Toggle**: Expands discovered open ports as satellite badges attached to each host node, highlighting insecure ports immediately.
- **Zoom, Pan & Reset**: Use mouse wheel/drag or the `+`, `↺`, `−` controls in the bottom-right corner.
- **Node Inspection**: Click any node to open its side panel with IP, MAC, traffic rate, open port warnings, and a direct link to **Device Details**.

> [!TIP]
> Parent-child links between your router, mesh satellites, and wireless clients are populated automatically when [TP-Link Deco](../integrations/deco.md) or [OpenWrt](../integrations/openwrt.md) is enabled. Deco has primary priority for live mesh clients (45-minute freshness window), while OpenWrt links wireless clients not claimed by Deco. Manually pinning an **Upstream Connection** in Device Details overrides auto-hubbing until cleared back to **Main Gateway (Default)**. Every upstream transition is logged in the **Roaming / Upstream History** card on the device's Network tab.

![Network Topology Graph](../img/topology.png)

### Port-Aware Topology View
Toggling **Show Ports** attaches open TCP port nodes directly to each device, making it easy to audit exposed services across your entire network at a glance.

![Network Topology — Show Ports Enabled](../img/topology-ports.png)

---

## IP Occupancy

The **IP Occupancy** page (`/occupancy`) visualizes every host address in your configured subnet (e.g., `.1` through `.254` for a `/24` network) as an interactive grid.

### Address States
- **Online**: Currently active device responding to ARP/ICMP sweeps.
- **Offline**: Known device in the inventory that is currently unreachable.
- **Available**: Unassigned IP address with no recorded device.

### Practical Workflows
- **Static IP Planning**: Filter by **Available** to immediately spot contiguous free IP ranges before assigning static addresses to servers, cameras, or smart home hubs.
- **IPAM Conflict Detection**: Automatically flags an alert banner whenever multiple distinct MAC addresses are observed sharing the same IP address (`/api/v1/devices/ipam`).
- **Subnet Auditing**: Filter by **Online** or **Offline** to verify which IP blocks are densely populated or identify ghost/retired leases.
- **Quick Navigation**: Click any occupied IP tile to inspect the assigned device's hostname, MAC, and jump straight to its **Device Details** page.

![IP Occupancy Subnet Grid](../img/occupancy.png)
