# VLAN Configuration

## Purpose

VLANs were created to logically separate departments and improve security and network management.

---

## VLAN Table

| VLAN ID | Department |
| ------- | ---------- |
| 10      | Admin      |
| 20      | Finance    |
| 30      | IT         |

---

## VLAN Creation Commands

Example:
enable
configure terminal

vlan 10
name Admin

vlan 20
name Finance

vlan 30
name IT

## Port Assignment

Example:

Admin PCs:
interface fa0/1
switchport mode access
switchport access vlan 10

Finance PCs:

interface fa0/2
switchport mode access
switchport access vlan 20

IT PCs:

interface fa0/3
switchport mode access
switchport access vlan 30

---

## Verification

Command:
show vlan brief

![VLAN](<../screenshots/Switch0-trunk interfaces.png>)

![VLAN](<../screenshots/Switch1-trunk interfaces..png>)

---

## Result

All devices were successfully assigned to their correct VLANs.
