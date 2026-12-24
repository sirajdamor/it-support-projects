# Small Office Network Lab (Cisco Packet Tracer)

I built a segmented small-office network in Cisco Packet Tracer to practice multi-VLAN design, inter-VLAN routing, and core network services (DHCP, DNS, HTTP).

## What I Built
- Configured VLAN 10, VLAN 20, and VLAN 30 on a Cisco 2960 switch to separate department traffic.
- Set up Router-on-a-Stick (`802.1Q` sub-interfaces) on Router `R1` for inter-VLAN routing.
- Configured centralized DHCP pools per VLAN (`VLAN10`, `VLAN20`, `serverPool`), local DNS records, and an internal HTTP web server on `Server0`.
- Verified dynamic IP leases (`ipconfig`), cross-VLAN reachability (`ping 192.168.30.10` with `0%` packet loss and `TTL=127`), and core network services from client PCs.

## Files & Screenshots
- Packet Tracer `.pkt` topology file (`small-office-network-vlans.pkt`)

### 1. Network Topology
![Network Topology](01-topology.png)

### 2. Switch VLAN Assignment (`show vlan brief`)
![Switch VLANs](02-switch-vlans.png)

### 3. Router Subinterfaces (`show ip interface brief`)
![Router Subinterfaces](03-router-subinterfaces.png)

### 4. Centralized DHCP Server Pools (`Server0`)
![DHCP Server Pools](04-dhcp-server.png)


### 5. Inter-VLAN Connectivity (`ipconfig` & `ping 192.168.30.10`)
![PC Ping Test](05-pc-ping-test.png)

## Tools Used
Cisco Packet Tracer • VLANs • Router-on-a-Stick (`dot1Q`) • DHCP • DNS • HTTP
