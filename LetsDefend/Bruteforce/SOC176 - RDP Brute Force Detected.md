## Description

![](../../zimage/Pasted%20image%2020250923124400.png)

- Event Time : Mar, 07, 2024, 11:44 AM
- Rule : SOC176 - RDP Brute Force Detected
- Level : Security Analyst
- Source IP Address : 218.92.0.56
- Destination IP Address : 172.16.17.148
- Destination Hostname : Matthew
- Protocol : RDP
- Firewall Action : Allowed
- Alert Trigger Reason : Login failure from a single source with different non existing accounts

---
## Analysis

- Attacker tried to brutefore with user: `sysadmin`, `admin`, `guest` but all are wrong except for `Matthew` user.
- Connection via Logon type 10 (RDP).

![](../../zimage/Pasted%20image%2020250923124815.png)

- After getting initial access, attacker worked on Discovery stage with commands below.

![](../../zimage/Pasted%20image%2020250923125842.png)

---
## Appendix

IOCs:
- Attacker's IP: `218.92.0.56`
