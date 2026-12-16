# Small Business Network Design & Segmentation

A segmented small business network built in Cisco Packet Tracer for a retail coffee shop environment. The architecture isolates internal management, Point-of-Sale (POS) terminals, and public guest Wi-Fi onto separate VLANs using a Router-on-a-Stick topology and Extended Access Control Lists (ACLs) to enforce PCI-DSS-style traffic boundaries.

---

## Tools & Technologies Used

* **Simulation & Topology Design:** Cisco Packet Tracer
* **Routing & Switching:** Cisco 2911 ISR (Cisco IOS), Cisco 3560-24PS Multilayer Switch
* **Network Protocols & Services:** 802.1Q VLAN Trunking, Router-on-a-Stick Inter-VLAN Routing, DHCP Server & Address Exclusions, Extended IPv4 ACLs, WPA2-PSK (AES) Wireless Security

---

## Architecture & Topology

![Coffee Shop Network Topology](Network%20Map.png)

* **Router (`CoffeeShop-RTR`):** Cisco 2911 ISR handling inter-VLAN routing (802.1Q subinterfaces), centralized DHCP services, and ingress ACL traffic filtering.
* **Switch (`CoffeeShop-SW`):** Cisco 3560-24PS Multilayer Switch configured with Layer 2 VLAN segmentation, access ports, and an 802.1Q trunk uplink (`Gi0/1`) carrying VLANs `10, 20, 30, 99`.
* **Wireless (`Guest WiFi`):** AccessPoint-PT broadcasting SSID `CoffeeShopGuest` on 2.4 GHz (Channel 6) secured with `WPA2-PSK` (AES).
* **WAN Uplink:** Connected to simulated ISP cloud via `GigabitEthernet0/0`.

---

## Network Segmentation & IP Addressing

| VLAN | Name | Subnet | Default Gateway | DHCP Pool / Exclusion | Assigned Devices |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `MANAGEMENT_OFFICE` | `192.168.10.0/24` | `192.168.10.1` | `.1–.20` excluded (`.21–.254` dynamic) | Manager PC, Office Printer (`192.168.10.10`) |
| **20** | `POS` | `192.168.20.0/24` | `192.168.20.1` | `.1–.20` excluded (`.21–.254` dynamic) | POS Terminal, Receipt Printer (`192.168.20.10`) |
| **30** | `GUEST_WIFI` | `192.168.30.0/24` | `192.168.30.1` | `.1–.20` excluded (`.21–.254` dynamic) | Guest Wireless Clients (`Guest 1`, `Guest 2`) |
| **99** | `NETWORK_MANAGEMENT` | `192.168.99.0/24` | `192.168.99.1` | Static Management | Switch SVI (`192.168.99.2`) |

*Note: All DHCP pools assign `8.8.8.8` as the primary DNS server.*

---

## Security & Traffic Filtering

### Extended ACL (`GUEST_RESTRICTIONS`)
Applied inbound on `GigabitEthernet0/1.30` (`GUEST_WIFI_GATEWAY`) to prevent guest clients from reaching internal corporate, POS, or network infrastructure subnets while preserving DHCP lease acquisition and internet access:

![Coffee Shop Network Topology](GuestWifiACL.png)
