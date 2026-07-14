# Network Design

## Overview

This project implements a secure branch office network using Cisco Packet Tracer.

The network was designed for three departments:

- Admin
- Finance
- IT

The design uses VLAN segmentation to separate departmental traffic and Router-on-a-Stick configuration to allow communication between VLANs.

---

## Network Devices

The following devices were used:

| Device            | Quantity |
| ----------------- | -------- |
| Cisco Router      | 1        |
| Cisco 2960 Switch | 2        |
| End Devices (PCs) | 6        |

---

## Network Topology

The router connects to Switch0 using a trunk link. Switch0 connects to Switch1 using another trunk link.

All PCs are connected to access ports assigned to their respective VLANs.

![Topology](../screenshots/topology.png)

---

## IP Addressing Scheme

| Department | VLAN | Network         | Gateway      |
| ---------- | ---- | --------------- | ------------ |
| Admin      | 10   | 192.168.10.0/24 | 192.168.10.1 |
| Finance    | 20   | 192.168.20.0/24 | 192.168.20.1 |
| IT         | 30   | 192.168.30.0/24 | 192.168.30.1 |

---

## Routing Design

Router-on-a-Stick was implemented using router subinterfaces:

- G0/0.10 for VLAN 10
- G0/0.20 for VLAN 20
- G0/0.30 for VLAN 30

Each subinterface acts as the default gateway for its VLAN.

---

## Security Implementation

An Extended ACL was configured to prevent Finance users from accessing the IT department while allowing all other communication.
