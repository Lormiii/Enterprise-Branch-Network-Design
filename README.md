# Enterprise Branch Network Design Using Cisco Packet Tracer

## Project Overview

This project involves designing and implementing a secure branch office network using Cisco Packet Tracer.

The network consists of three departments:

- Admin
- Finance
- IT

VLAN segmentation was implemented to separate departmental traffic. Router-on-a-Stick was configured to enable communication between VLANs, while DHCP was configured on the router to automatically assign IP addresses to all devices.

An Access Control List (ACL) was implemented to restrict Finance VLAN users from accessing the IT VLAN while allowing all other communication.

---

# Network Topology

![Network Topology](screenshots/topology.png)

---

# Objectives

The main objectives of this project were:

- Design a small branch office network
- Configure VLANs for different departments
- Configure trunk links between switches and router
- Implement Router-on-a-Stick inter-VLAN routing
- Configure DHCP services on the router
- Apply ACL security restrictions
- Test and verify network connectivity

---

# Network Devices Used

| Device            | Quantity |
| ----------------- | -------- |
| Cisco Router      | 1        |
| Cisco 2960 Switch | 2        |
| PCs               | 6        |

---

# VLAN Design

| Department | VLAN ID | Network Address |
| ---------- | ------- | --------------- |
| Admin      | 10      | 192.168.10.0/24 |
| Finance    | 20      | 192.168.20.0/24 |
| IT         | 30      | 192.168.30.0/24 |

---

# Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN
- Trunking
- Router-on-a-Stick
- DHCP
- Extended ACL
- IPv4 Addressing

---

# Implementation

## VLAN Configuration

Three VLANs were created:

- VLAN 10 - Admin
- VLAN 20 - Finance
- VLAN 30 - IT

More details:

[VLAN Configuration](docs/VLAN-Configuration.md)

---

## Router-on-a-Stick

The router was configured with subinterfaces:

- G0/0.10 → Admin VLAN
- G0/0.20 → Finance VLAN
- G0/0.30 → IT VLAN

More details:

[Network Design](docs/Network-Design.md)

---

## DHCP Configuration

The router was configured as a DHCP server to automatically assign IP addresses to all departments.

Details:

[DHCP Configuration](docs/DHCP-Configuration.md)

---

## ACL Security

An extended ACL was configured with the following rule:

- Block Finance VLAN (192.168.20.0/24)
- From accessing IT VLAN (192.168.30.0/24)
- Allow all other communication

Details:

[ACL Configuration](docs/ACL-Configuration.md)

---

# Testing Results

| Test            | Result        |
| --------------- | ------------- |
| Admin → Finance | ✅ Successful |
| Admin → IT      | ✅ Successful |
| IT → Finance    | ✅ Successful |
| Finance → IT    | ❌ Blocked    |

Testing details:

[Testing Results](docs/Testing.md)

---

# Screenshots

## VLAN Configuration

![VLAN](<screenshots/Switch0 -VLAN.png>)

![VLAN](<screenshots/Switch1 -VLAN.png>)

## Trunk Configuration

![Trunk](<screenshots/Switch0-trunk interfaces.png>)

![Trunk](<screenshots/Switch1-trunk interfaces..png>)

## DHCP Assignment

![DHCP](screenshots/DHCPassignment.png)

## ACL Configuration

![ACL](<screenshots/ACL config.png>)

---

# Project Files

```
Enterprise-Branch-Network-Design/

├── packet-tracer/
│   └── Enterprise-Branch-Network.pkt

├── configs/
│   ├── router-config.txt
│   ├── switch1-config.txt
│   └── switch2-config.txt

├── docs/

└── screenshots/
```

---

# Skills Demonstrated

- Network Design
- VLAN Configuration
- Cisco Routing and Switching
- DHCP Administration
- ACL Implementation
- Network Troubleshooting
- Cisco IOS Configuration

---

# Author

Augustin Selorm Ayesu
