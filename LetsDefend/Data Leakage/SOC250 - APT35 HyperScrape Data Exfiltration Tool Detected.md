## Description

![](../../zimage/Pasted%20image%2020250922141049.png)

- EventID : 212
- Event Time : Dec, 27, 2023, 11:22 AM
- Rule : SOC250 - APT35 HyperScrape Data Exfiltration Tool Detected
- Level : Security Analyst
- Hostname : Arthur
- Ip Address : 172.16.17.72
- Process Name : EmailDownloader.exe
- Process Path : C:\Users\LetsDefend\Downloads\EmailDownloader.exe
- Parent Process : C:\Windows\Explorer.EXE
- Command Line : C:\Users\LetsDefend\Downloads\EmailDownloader.exe
- File Hash : cd2ba296828660ecd07a36e8931b851dda0802069ed926b3161745aae9aa6daa
- Trigger Reason : Unusual or suspicious patterns of behavior linked to the hash have been identified, indicating potential malicious intent.
- Device Action : Allowed

---
## Analysis

- EmailDownloader.exe is found on machine that is on running state.

![](../../zimage/Pasted%20image%2020250922141559.png)

- After running `EmailDownloader.exe`, machine seems to be connected to C2 server - `136.243.108.14:80`. It indicates mail exfiltration.

![](../../zimage/Pasted%20image%2020250922141937.png)

- Exchange Server - `172.16.20.3` in internal network notified that Arthur has download successfully multiple mails from it via OWA (Outlook Web App) before transmitting.

![](../../zimage/Pasted%20image%2020250922143047.png)

- Moreover, Arthur server was logged on via RDP from 173.209.51.54.

![](../../zimage/Pasted%20image%2020250922145849.png)

![](../../zimage/Pasted%20image%2020250922150000.png)

```ad-summary
**Summary:** Attacker - `173.209.51.54` logged on Arthur server to download multiple mails from exchange server with the aim of exfiltration via C2 server - `136.243.108.14:80`.
```

---
## Appendix

IOCs:
- IP: 173.209.51.54
- IP: 136.243.108.14
- Hash: cd2ba296828660ecd07a36e8931b851dda0802069ed926b3161745aae9aa6daa

MITRE:
- Gather Victim Identity Information via Email Addresses - T1589.002

Reference: [Gather Victim Identity Information: Email Addresses, Sub-technique T1589.002 - Enterprise | MITRE ATT&CK®](https://attack.mitre.org/techniques/T1589/002/)
