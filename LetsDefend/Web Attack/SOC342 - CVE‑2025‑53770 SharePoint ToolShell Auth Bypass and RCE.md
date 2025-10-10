## Description

![](../../zimage/Pasted%20image%2020250918114127.png)
## Alert

- **Trigger Reason:**  Suspicious unauthenticated POST request targeting `ToolPane.aspx` with large payload size and spoofed referer indicative of CVE-2025-53770 exploitation.

CVE-2025-53770 is a critical unauthenticated remote code execution (RCE) vulnerability affecting Microsoft SharePoint Server 2016, 2019, and Subscription Edition.

- The vulnerability allows attackers to send a specially crafted HTTP POST request to the following endpoint: `/_layouts/15/ToolPane.aspx?DisplayMode=Edit`
- The request includes a Referer header pointing to `/layouts/15/signout.aspx`

This bypasses authentication and SharePoint's form digest validation. As a result, the server treats the request as legitimate and processes it under an unauthenticated context.

Once exploited, attackers can:
- Write malicious `.aspx` files to disk (e.g., `spinstall0.aspx`)
- Extract cryptographic secrets such as the SharePoint ValidationKey
- Craft valid, signed `__VIEWSTATE` payloads
- Achieve full remote code execution using tools like `ysoserial`

**Reference:** [CVE-2025-53770: Critical Unauthenticated RCE in Microsoft SharePoint](https://www.picussecurity.com/resource/blog/cve-2025-53770-critical-unauthenticated-rce-in-microsoft-sharepoint)

---
## Detection

#### Verify
- The alert details provide information about the source and destination IP addresses involved in the suspicious network traffic: 
	- SourceIPAddress: `107.191.58.76` 
	- Destination IP Address (Hostname): `172.16.20.17` ( SharePoint01)
#### Severity & Affected Versions
- **Affected Products:** Microsoft SharePoint Server 2016, 2019, and Subscription Edition.

#### Collect Data

- Reputation:

![](../../zimage/Pasted%20image%2020250918163955.png)

- Host information:

![](../../zimage/Pasted%20image%2020250918165242.png)

---
## Analysis

- On terminal history:

![](../../zimage/Pasted%20image%2020250918165309.png)

- **Abuse Powershell:**

![](../../zimage/Pasted%20image%2020250918165119.png)

- **csc.exe:**

![](../../zimage/Pasted%20image%2020250918171303.png)

- **Deployment of a Malicious ASPX File:**

![](../../zimage/Pasted%20image%2020250918165503.png)

- Abuse powershell.exe to extract cryptographic secrets from the server’s configuration, including:
	- ValidationKey
	- DecryptionKey
	- Signing algorithm

![](../../zimage/Pasted%20image%2020250918170555.png)

- Typical command chain observed: `w3wp.exe → cmd.exe → powershell.exe -EncodedCommand ...`

![](../../zimage/Pasted%20image%2020250918165831.png)

---
## Remediation Actions

- Patch Immediately: Apply the July 2025 security updates for SharePoint 2019 and Subscription Edition.
- Enable AMSI in SharePoint: AMSI blocks payload execution when Defender AV is installed. Full Mode is recommended.
- Rotate Machine Keys: Run `Update-SPMachineKey` via PowerShell or trigger the Machine Key Rotation timer job in Central Admin.
- Deploy Microsoft Defender: For alerting and post-exploit detection.
- Isolate Public-Facing Servers: If AMSI cannot be enabled, disconnect vulnerable servers until patched.

---
## Appendix

- IOCs:
	- IP: `107.191.58.76`
	- URL: `/_layouts/15/ToolPane.aspx?DisplayMode=Edit`
	- URL: `/layouts/15/signout.aspx`
