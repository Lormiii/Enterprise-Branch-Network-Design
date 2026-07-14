# ACL Configuration

## Objective

The purpose of the ACL is to prevent Finance VLAN users from accessing the IT VLAN.

Security requirement:

Finance VLAN (20) ❌ IT VLAN (30)

---

## ACL Rule

Traffic blocked:

Source:

192.168.20.0/24

Destination:

192.168.30.0/24

---

## ACL Configuration

Example:

access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255

access-list 100 permit ip any any

---

## Applying ACL

The ACL was applied to the router subinterface:

interface g0/0.30

ip access-group 100 out

---

## Verification

Command:

show access-lists

![ACL](<../screenshots/ACL config.png>)

---

## Result

Finance VLAN is blocked from accessing IT VLAN, while other communication remains allowed.
