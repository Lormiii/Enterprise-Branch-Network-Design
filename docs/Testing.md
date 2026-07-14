# Network Testing

## Objective

Testing was performed to confirm that VLAN communication, DHCP, and ACL rules were working correctly.

---

## Connectivity Tests

| Source  | Destination | Expected Result | Status |
| ------- | ----------- | --------------- | ------ |
| Admin   | Finance     | Allowed         | PASS   |
| Admin   | IT          | Allowed         | PASS   |
| IT      | Finance     | Allowed         | PASS   |
| Finance | IT          | Blocked         | PASS   |

---

## Ping Testing

Example:

Admin PC:

ping 192.168.20.12

Result:

Successful

Finance PC:

ping 192.168.30.12

Result:

Request timed out (blocked by ACL)

---

## Verification Commands

Used commands:

show vlan brief

show interfaces trunk

show ip interface brief

show ip dhcp binding

show access-lists

![Ping Tests](<../screenshots/ping test Admin-Finance.png>)

![Ping Tests](<../screenshots/ping test Finance-IT.png>)

---

## Conclusion

All network requirements were successfully tested and verified.
