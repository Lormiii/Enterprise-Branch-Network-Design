# DHCP Configuration

## Overview

The router was configured as a DHCP server to automatically assign IP addresses to all devices.

This removes the need for manual IP configuration.

---

## DHCP Pools

Three DHCP pools were created:

| Pool         | Network         |
| ------------ | --------------- |
| ADMIN_POOL   | 192.168.10.0/24 |
| Finance_POOL | 192.168.20.0/24 |
| IT_POOL      | 192.168.30.0/24 |

---

## DHCP Configuration Example

ip dhcp pool ADMIN_POOL

network 192.168.10.0 255.255.255.0

default-router 192.168.10.1

---

## Address Exclusion

Gateway addresses were excluded:
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1
ip dhcp excluded-address 192.168.30.1

---

## Verification

Command:
show ip dhcp binding

PCs successfully received IP addresses automatically.

![DHCP](../screenshots/DHCPassignment.png)
