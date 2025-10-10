## Collect Data

- Ownership of the IP addresses and devices.
- If the traffic is coming from outside (Internet);
    - Ownership of IP address (Static or Pool Address? Who owns it? Is it web hosting?)
    - Reputation of IP Address (Search in VirusTotal, AbuseIPDB, Cisco Talos)
- If the traffic is coming from company network;
    - Hostname of the device
    - Who owns the device (username)
    - Last user logon time

---
## Examine HTTP Traffic

- Check traffic content for any suspicious conditions such as web attack payloads (SQL Injection, XSS, Command Injection, IDOR, RFI/LFI).
- Examine all the fields in the HTTP Request.

---
## Check If It Is a Planned Test

- Check if there is an email showing that there will be planned work by searching for information such as hostname, username, IP address on the mailbox.
- Check if the device generating malicious traffic belongs to attack simulation products. If the Hostname contains the name of Attack Simulation products (such as Verodin, AttackIQ, Picus…), these devices belong to Attack Simulation products within the framework of LetsDefend simulation and it is a planned work.

---
## Direction of Traffic
- Company network -> Internet.
- Internet -> Company network.
- Company network -> Company network.

---
## Check Whether the Attack Was Successful
Investigate whether the attack was successful. Detection mechanisms vary according to the attack type. Some tips that can help with your investigation;

- In Command Injection attacks, you can understand whether the attack was successful by looking at the `"Command History"` of the relevant device via Endpoint Security. In SQL Injection attacks, attackers can run commands on the device with the help of functions such as `"xp_cmdshell"`. For this reason, you may need to look at the `"Command History"` in SQL Injection attacks.
- You can guess by looking at the `HTTP Response size` in SQL Injection and IDOR attacks.


---
## Do You Need Tier 2 Escalation?
Tier 2 escalation should be performed in the following situations.
- In cases where the attack succeeds,
- When the attacker compromises a device in the internal network (in cases where the direction of harmful traffic is from inside → inside),

Tier 2 escalation is not required in the following cases.
- In cases where attacks from the Internet do not succeed.