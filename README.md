# Home Lab Network Simulation
### A simulated small office network built in Cisco Packet Tracer

![Topology](Screenshots/topology-overview.png)

---

## 📋 Project Overview

This project simulates a small office network for a fictional company. 
The network is designed to serve three departments — 
Management, Staff, and Guest — with full traffic isolation using VLANs and 
centralized routing using a router-on-a-stick topology.

The goal of this project was to demonstrate practical knowledge of VLANs, 
trunking, DHCP, and inter-VLAN routing using Cisco IOS commands.

---

## 🏢 Network Scenario

| Department | VLAN | Network | Gateway |
|---|---|---|---|
| Management | VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| Staff | VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| Guest | VLAN 30 | 192.168.30.0/24 | 192.168.30.1 |

---

## 🔧 Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- VLANs and 802.1Q Trunking
- Router-on-a-Stick (inter-VLAN routing)
- DHCP Server (configured on router)

---

## 🗺️ Topology

The network uses a single router and single switch setup:

- **R1 (Cisco 2911)** — Handles inter-VLAN routing and DHCP for all three VLANs
- **SW1 (Cisco 2960)** — Handles VLAN segmentation and trunking
- **Trunk link** — GigabitEthernet0/0 on R1 to GigabitEthernet0/1 on SW1 carries all VLAN traffic tagged with 802.1Q
- **Access ports** — Fa0/1 and Fa0/2 for VLAN 10, Fa0/3 and Fa0/4 for VLAN 20, Fa0/5 and Fa0/6 for VLAN 30

---

## ⚙️ Configuration Summary

### VLANs (SW1)
- Three VLANs created and named: MANAGEMENT, STAFF, GUEST
- Access ports assigned per department
- GigabitEthernet0/1 configured as 802.1Q trunk carrying VLANs 10, 20, 30

### Router-on-a-Stick (R1)
- GigabitEthernet0/0 brought up as the physical trunk interface
- Three subinterfaces created: Gi0/0.10, Gi0/0.20, Gi0/0.30
- Each subinterface assigned a gateway IP and configured with dot1q encapsulation

### DHCP (R1)
- Three DHCP pools configured — one per VLAN
- First 10 addresses of each subnet excluded and reserved for network devices
- DNS server set to 8.8.8.8 (Google DNS)

---

## 📊 Verification Screenshots

### DHCP Bindings — all 6 PCs received addresses automatically
![DHCP Bindings](Screenshots/dhcp-bindings.png)

### Interface Status — all subinterfaces up/up
![Interfaces Brief](Screenshots/interfaces-brief.png)

### Ping — PC to gateway (same VLAN)
![Ping Gateway](Screenshots/ping-gateway.png)

### Ping — PC to PC across VLANs (inter-VLAN routing working)
![Ping Inter-VLAN](Screenshots/ping-intervlan.png)

### Ping — PC to PC within same VLAN
![Ping Same VLAN](Screenshots/ping-same-vlan.png)

---

## ✅ Test Results

| Test | Source | Destination | Result |
|---|---|---|---|
| Gateway ping | PC-MGT-1 | 192.168.10.1 | ✅ Success |
| Gateway ping | PC-STAFF-1 | 192.168.20.1 | ✅ Success |
| Gateway ping | PC-GUEST-1 | 192.168.30.1 | ✅ Success |
| Same VLAN | PC-MGT-1 | PC-MGT-2 | ✅ Success |
| Inter-VLAN | PC-MGT-1 | PC-STAFF-1 | ✅ Success |
| Inter-VLAN | PC-MGT-1 | PC-GUEST-1 | ✅ Success |
| Inter-VLAN | PC-GUEST-1 | PC-MGT-1 | ✅ Success |
| Inter-VLAN | PC-GUEST-1 | PC-STAFF-1 | ✅ Success |

---

## 🧠 What I Learned

- How VLANs create logical network separation on a single physical switch
- How 802.1Q trunking carries multiple VLANs over a single link
- How router-on-a-stick enables inter-VLAN routing without needing multiple 
  physical router interfaces
- How to configure and verify DHCP pools on a Cisco router
- How to systematically troubleshoot using show commands like 
  `show vlan brief`, `show interfaces trunk`, and `show ip interface brief`

---

## 📁 Files

| File | Description |
|---|---|
| `home-lab-network-simulation.pkt` | Cisco Packet Tracer project file |
| `test-results.md` | Full ping test results |
| `Screenshots/` | All verification screenshots |

---

*Tools used: Cisco Packet Tracer (free via NetAcad) — no paid software required*
