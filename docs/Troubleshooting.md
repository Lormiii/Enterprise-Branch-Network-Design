# Troubleshooting

## Issue 1: PCs Not Receiving IP Addresses

### Problem

PCs were unable to obtain IP addresses automatically.

### Cause

DHCP pool configuration was incorrect.

### Solution

Verified:

- Network address
- Default gateway
- DHCP pool name

Command:

show ip dhcp binding

---

# Issue 2: VLANs Unable to Communicate

### Problem

Devices from different VLANs could not ping each other.

### Cause

Router-on-a-Stick configuration issue.

### Solution

Checked:

- Router subinterfaces
- Encapsulation
- Trunk connection

Command:

show ip interface brief

---

# Issue 3: Trunk Link Not Working

### Problem

VLAN traffic was not passing between switches.

### Cause

Switch port was configured as access instead of trunk.

### Solution

Configured:

switchport mode trunk

Verification:

show interfaces trunk

---

# Issue 4: ACL Blocking Wrong Traffic

### Problem

ACL prevented all communication.

### Cause

Incorrect ACL placement or missing permit statement.

### Solution

Added:

access-list 100 permit ip any any

and verified ACL direction.

---

## Lessons Learned

This project improved understanding of:

- VLAN segmentation
- Routing between VLANs
- DHCP configuration
- ACL security
- Network troubleshooting
