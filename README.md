# Computer Networks Lab — Cisco Packet Tracer Programs

## 1. List of All 12 Experiments

| No. | Experiment Name | One-Line Description |
|---:|---|---|
| 1 | Simple PDU using Hub and Switch | Create a LAN using hubs and switches, send packets between PCs using Simple PDU, and verify communication using ping. |
| 2 | Router IP Configuration and Ping Responses | Configure router interfaces with IP addresses and explore Reply, Request Timed Out and Destination Unreachable messages. |
| 3 | DHCP within and Outside a LAN | Configure a DHCP server to automatically assign IP addresses to devices within and outside its LAN. |
| 4 | Static Routing and Default Routing | Configure static and default routes on routers to enable communication between different networks. |
| 5 | Web Server and DNS Configuration | Configure a web server and DNS server to access a website using its domain name within a LAN. |
| 6 | TELNET Configuration | Configure TELNET to remotely access and manage a router from another PC. |
| 7 | RIP Routing Protocol | Configure RIP on multiple routers to exchange routing information and enable communication between networks. |
| 8 | OSPF Routing Protocol | Configure OSPF on routers to dynamically discover routes and select the shortest path between networks. |
| 9 | TTL / Life of a Packet | Observe how the TTL value of a packet decreases by one whenever it passes through a router. |
| 10 | ARP (Address Resolution Protocol) | Construct a LAN and observe how ARP maps IP addresses to MAC addresses. |
| 11 | VLAN Configuration | Create multiple VLANs on switches and enable communication between PCs belonging to the same VLAN. |
| 12 | WLAN Configuration | Create a wireless LAN, configure wireless security and connect laptops to a wireless router. |

---

## 2. Grouping of Experiments by Type

The 12 experiments can be grouped into five categories based on the networking concepts they demonstrate.

### A. Basic LAN and Connectivity

| Experiment No. | Experiment | Main Concept |
|---:|---|---|
| 1 | Simple PDU using Hub and Switch | LAN communication, Hub, Switch, PDU and Ping |
| 2 | Router IP Configuration and Ping Responses | Router interfaces, IP addressing and connectivity testing |

### B. IP Addressing and Network Services

| Experiment No. | Experiment | Main Concept |
|---:|---|---|
| 3 | DHCP within and Outside a LAN | Automatic IP address allocation, DHCP Server and IP Helper Address |
| 5 | Web Server and DNS Configuration | HTTP, DNS, Domain Names and Name Resolution |
| 6 | TELNET Configuration | Remote router access and VTY configuration |

### C. Routing and Routing Protocols

| Experiment No. | Experiment | Main Concept |
|---:|---|---|
| 4 | Static Routing and Default Routing | Manual route configuration and default gateway for routers |
| 7 | RIP Routing Protocol | Distance Vector Dynamic Routing |
| 8 | OSPF Routing Protocol | Link State Dynamic Routing and Shortest Path |

### D. Network Protocols and Packet Analysis

| Experiment No. | Experiment | Main Concept |
|---:|---|---|
| 9 | TTL / Life of a Packet | Packet lifetime and TTL decrement |
| 10 | ARP | IP-to-MAC address resolution |

### E. Network Segmentation and Wireless Communication

| Experiment No. | Experiment | Main Concept |
|---:|---|---|
| 11 | VLAN Configuration | Logical LAN segmentation, Access Ports and Trunk Ports |
| 12 | WLAN Configuration | Wireless connectivity, SSID and Wireless Security |

---

## 3. Important Concepts to Remember

| Concept | Related Experiments |
|---|---|
| IP Addressing | 1, 2, 3, 4 |
| Hub and Switch | 1, 11 |
| Router Configuration | 2, 4, 6, 7, 8 |
| Ping and Connectivity | 1, 2, 4, 7, 8, 12 |
| DHCP | 3 |
| Static and Default Routing | 4 |
| DNS and HTTP | 5 |
| TELNET | 6 |
| Dynamic Routing | 7, 8 |
| TTL | 9 |
| ARP and MAC Address | 10 |
| VLAN | 11 |
| Wireless Networking | 12 |

---

## 4. Routing Protocols — Quick Comparison

| Feature | Static Routing | RIP | OSPF |
|---|---|---|---|
| Type | Manually configured | Distance Vector | Link State |
| Route selection | Administrator specifies routes | Hop Count | Cost |
| Updates | No automatic updates | Periodic updates | Incremental updates |
| Main command | `ip route` | `router rip` | `router ospf` |

---

## 5. Important Cisco CLI Commands

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `interface fa0/0` | Enter interface configuration mode |
| `ip address` | Assign an IP address and subnet mask |
| `no shutdown` | Enable a router interface |
| `show ip interface brief` | Display interface IP addresses and status |
| `show ip route` | Display the routing table |
| `show ip protocols` | Display routing protocol information |
| `ping` | Test network connectivity |
| `arp -a` | Display the ARP table |
| `exit` | Exit the current configuration level |

---

## 6. Overall Learning Order

Follow the lab manual's original sequence:

1. Understand basic LAN communication.
2. Learn router configuration and IP addressing.
3. Learn automatic IP allocation using DHCP.
4. Understand static and default routing.
5. Learn DNS and Web Server configuration.
6. Learn remote access using TELNET.
7. Understand dynamic routing using RIP.
8. Understand dynamic routing using OSPF.
9. Observe packet TTL.
10. Understand ARP.
11. Configure VLANs.
12. Configure wireless LANs.

**Goal:** Be able to construct each topology, configure the devices, execute the required commands, verify connectivity and explain the underlying networking concepts.

---

*Reference: Computer Networks Lab Manual, Cycle 1, Experiments 1–12, pages 2–35.*
