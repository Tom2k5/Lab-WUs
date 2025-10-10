## Description

![](../../zimage/Pasted%20image%2020250920210624.png)

- SMTP Address : `132.232.40.201`
- Source Address : `update@windows-update.site`
- Destination Address : `dylan@letsdefend.io`
- E-mail Subject : Upgrade your system to Windows 11 Pro for FREE
- Device Action : Allowed
- Trigger Reason : Redirected site contains a click fix type script for Lumma Stealer distribution.

## Analysis

- Victim accessed the phising site via browser.exe

![](../../zimage/Pasted%20image%2020250920221056.png)

![](../../zimage/Pasted%20image%2020250920230046.png)

Resolved IP of sus domain: `132.232.40.201`

- After then, endpoint spawned `powershell.exe` to run `mshta.exe` process.

![](../../zimage/Pasted%20image%2020250920221017.png)

![](../../zimage/Pasted%20image%2020250920225845.png)

Des IP (Malware Hosting): `172.67.139.19`. Victim would get `maloy.mp4`

![](../../zimage/Pasted%20image%2020250920230220.png)

---
## Appendix

IOCs:
- SMTP IP: `132.232.40.201`
- Sender Mail: `update@windows-update.site`
- URL: `https://windows-update.site/`
- IP - Botnet: `172.67.139.19`
- URL - Botnet : `https://overcoatpassably.shop/Z8UZbPyVpGfdRS/maloy.mp4`