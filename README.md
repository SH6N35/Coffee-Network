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

### Switch VLAN & Trunk Verification (`CoffeeShop-SW`)

![Switch VLAN Database](VLANS.png)

![Switch Interfaces Brief](Interfaces.png)

![Switch Trunk Configuration](Trunk.png)

---

## Router & DHCP Configuration (`CoffeeShop-RTR`)

### Subinterface & DHCP Pool Verification

![Router Interfaces Brief](RTR%20Config.png)

![DHCP Pool Status](DHCP%20Pool.png)

## Security & Traffic Filtering

### Extended ACL (`GUEST_RESTRICTIONS`)
Applied inbound on `GigabitEthernet0/1.30` (`GUEST_WIFI_GATEWAY`) to prevent guest clients from reaching internal corporate, POS, or network infrastructure subnets while preserving DHCP lease acquisition and internet access:

![Guest Wi-Fi Extended ACL](GuestWifiACL.png)

<details>
<summary>Click to view full Router Running Configuration</summary>

```ios
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
!
ip dhcp pool MANAGEMENT_OFFICE
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
!
ip dhcp pool POS
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 8.8.8.8
!
ip dhcp pool GUEST_WIFI
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8
!
interface GigabitEthernet0/1.10
 description MANAGEMENT_OFFICE_GATEWAY
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/1.20
 description POS_GATEWAY
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/1.30
 description GUEST_WIFI_GATEWAY
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip access-group GUEST_RESTRICTIONS in
!
interface GigabitEthernet0/1.99
 description NETWORK_MANAGEMENT_GATEWAY
 encapsulation dot1Q 99
 ip address 192.168.99.1 255.255.255.0
```
</details>
## Guest Wireless Deployment & Connectivity Testing

### Access Point Configuration (`Guest WiFi`)
Configured the dedicated `AccessPoint-PT` on Port 1 to broadcast the public guest wireless network onto VLAN 30 (`192.168.30.0/24`):
* **SSID:** `CoffeeShopGuest`
* **Radio Band & Channel:** 2.4 GHz (Channel 6) with 140m coverage range
* **Security & Encryption:** `WPA2-PSK` using `AES` encryption (`CoffeeGuest2026!`)

![Access Point Wireless Configuration](GuestWifiConfig.png)

### Guest Laptop Connectivity & DHCP Verification
Connected `Guest 1` and `Guest 2` wireless laptops to `CoffeeShopGuest` using the WPA2-PSK passphrase and verified:
* **Wireless Association:** Both endpoints successfully authenticated and established active 2.4 GHz links to the Access Point.
* **Dynamic IP Assignment:** Both laptops received DHCP leases from the `GUEST_WIFI` pool (`192.168.30.21+`) with default gateway `192.168.30.1` and DNS `8.8.8.8`.
* **Traffic Isolation:** Confirmed internet reachability while verifying that pings/connections to internal VLAN 10, VLAN 20, and VLAN 99 hosts are blocked by `GUEST_RESTRICTIONS`.

![Guest Laptop Wireless Connectivity](Wireless%20Connectivity.png)

---

## Static Endpoint & Peripheral Configuration

To prevent IP address conflicts and ensure reliable network printing across restarts, static IPv4 addresses were assigned within the `.1–.20` DHCP exclusion ranges on their respective VLANs:

### Office Printer (`VLAN 10 - MANAGEMENT_OFFICE`)
* **IPv4 Address:** `192.168.10.10/24`
* **Default Gateway:** `192.168.10.1`
* **DNS Server:** `8.8.8.8`

![Office Printer Static Configuration](Office%20printer%20config.png)

### POS Receipt Printer (`VLAN 20 - POS`)
* **IPv4 Address:** `192.168.20.10/24`
* **Default Gateway:** `192.168.20.1`
* **DNS Server:** `8.8.8.8`

![Receipt Printer Static Configuration](Reciept%20Printer%20Config.png)
