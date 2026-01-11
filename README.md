# Ubiquiti-Unifi-Network
# UniFi Home Network – Secure Segmentation Design

This repository documents my Ubiquiti UniFi-based home network, with a focus on security through proper network segmentation using VLANs and firewall rules. The setup includes a dedicated rack with gateway, switch, NAS, and clean wire management throughout the house.

## Security Goals
- Prevent compromised IoT devices from accessing the main network
- Isolate security cameras to protect privacy and prevent reconnaissance
- Provide safe, restricted internet access for guests
- Maintain a clean, trusted main LAN for personal devices and homelab traffic
- Enable future integration with monitoring tools (e.g., exporting logs to Splunk/Wazuh)

## Hardware
- UniFi Dream Machine Pro (UDM Pro) or Dream Machine SE – Gateway & Controller
- UniFi Switch (e.g., Switch Lite 8 PoE or USW-24-PoE)
- Multiple UniFi Access Points (U6-Lite / U6-Pro)
- Synology/QNAP NAS – Centralized storage and backups
- Patch panel, rack-mounted PDU, and structured cabling

## Photos
### Network Rack
![Network rack overview – UDM Pro, switch, NAS, patch panel, and power management](photos/rack-overview.jpg)

![Close-up of gateway (UDM Pro/SE)](photos/gateway.jpg)

![UniFi switch and PoE connections](photos/switch.jpg)

![NAS setup with drives and network connections](photos/nas.jpg)

### Cable Management & Wire Runs
![Clean patch panel termination](photos/patch-panel.jpg)

![Structured cabling runs to living room AP](photos/wire-run-living-room.jpg)

![In-wall runs to bedroom and office APs](photos/wire-run-bedroom-office.jpg)

![Ceiling-mounted AP installation](photos/ceiling-ap.jpg)

## VLAN Configuration

| VLAN ID | Name     | Subnet           | Purpose                                | Firewall Rules Summary                                      |
|---------|----------|------------------|----------------------------------------|-------------------------------------------------------------|
| 1       | Main     | 192.168.1.0/24   | Trusted devices (laptops, phones, homelab) | Full access; allowed outbound to other VLANs (restricted)  |
| 10      | IoT      | 192.168.10.0/24  | Smart home devices (plugs, bulbs, TVs) | Internet only<br>Blocked from Main/Cameras/Guest            |
| 20      | Cameras  | 192.168.20.0/24  | IP security cameras (UniFi Protect)    | Internet (firmware only)<br>Blocked from all internal<br>Allow Main → Cameras |
| 30      | Guest    | 192.168.30.0/24  | Visitor WiFi                           | Internet only<br>Client isolation<br>Bandwidth limited<br>Blocked internal |
| 99      | Lab      | 192.168.99.0/24  | Homelab servers, testing VMs           | Restricted access for cybersecurity lab traffic             |

## WiFi SSIDs
- `Home-Main` → VLAN 1 (WPA3)
- `Home-IoT` → VLAN 10 (WPA3)
- `Home-Cameras` → VLAN 20 (hidden, WPA3)
- `Home-Guest` → VLAN 30 (WPA2/3, optional portal)

## Key Firewall Rules (UDM Pro)
- Default policy: Drop inter-VLAN traffic
- Allow Main → IoT/Cameras (for apps/control)
- Allow Main → Lab
- Allow all VLANs → Internet (DNS, NTP, limited ports)
- Block IoT/Cameras/Guest → Main/Lab
- Threat Management / IDS/IPS enabled globally

## Network Diagram
```mermaid
graph TD
    Internet --> UDM[UDM Pro/SE]
    UDM --> Switch[UniFi Switch]
    Switch --> APs[UniFi Access Points]
    Switch --> NAS[NAS]
    UDM --> VLAN1[Main<br>192.168.1.0/24]
    UDM --> VLAN10[IoT<br>192.168.10.0/24]
    UDM --> VLAN20[Cameras<br>192.168.20.0/24]
    UDM --> VLAN30[Guest<br>192.168.30.0/24]
    UDM --> VLAN99[Lab<br>192.168.99.0/24]



### Why This Is Worth Posting
- Shows **practical application** of networking and security concepts (segmentation, least privilege, defense in depth).
- Directly supports claims on your resume about “network segmentation,” “firewall rules,” and “secure infrastructure design.”
- Pairs beautifully with your cybersecurity homelab repo—link them together.

Make the repo **public** (after redacting any real IPs/MAC addresses), add it to your LinkedIn/GitHub profile, and reference it in applications (e.g., “See my documented UniFi network segmentation: github.com/yourname/unifi-home-network”).

Want me to help add sanitized config exports, generate a better Mermaid diagram, or write a short blog-style post about the security rationale? Happy to expand it further!
