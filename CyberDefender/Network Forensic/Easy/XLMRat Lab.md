## Description

> Analyze network traffic to identify malware delivery, deobfuscate scripts, and map attacker techniques using MITRE ATT&CK, focusing on stealthy execution and reflective code loading.
## Scenario

> A compromised machine has been flagged due to suspicious network traffic. Your task is to analyze the PCAP file to determine the attack method, identify any malicious payloads, and trace the timeline of events. Focus on how the attacker gained access, what tools or techniques were used, and how the malware operated post-compromise.

## Questions & Answers

Q1: The attacker successfully executed a command to download the first stage of the malware. What is the URL from which the first malware stage was installed?

Answer: `hxxp://45[.]126.209[.]4:222/mdm[.]jpg`

```
tcp.stream eq 0
```

- Attacker download the malicious script named `xlm.txt` to install the first stage of malware.
- It use `WScript.exe` and `powershell.exe` to bypass execution, default policy for access to malicious link.

![](../../../zimage/Pasted%20image%2020250722110248.png)

![](../../../zimage/Pasted%20image%2020250722110338.png)

- Use regex to transform into python:

```
values = re.findall(r'"(.*)"', vbs_lines)
data = [x for x in values]
print("".join(data))
```

![](../../../zimage/Pasted%20image%2020250722110537.png)

Q2: Which hosting provider owns the associated IP address?

Answer: reliablesite.net

- Access `45[.]126.209[.]4`

![](../../../zimage/Pasted%20image%2020250722112532.png)

- Autonomous System Numbers (ASNs) represent collections of IP networks operated by one or more network operators, which manage routing policies. ASNs are important for analyzing and managing networks. They help organizations identify where IP addresses come from, control network traffic, and improve security.

Q3: By analyzing the malicious scripts, two payloads were identified: a loader and a secondary executable. What is the SHA256 of the malware executable?

Answer: 1eb7b02e18f67420f42b1d94e74f3b6289d92672a0fb1786c30c03d68e81d798

- Download `xlm.txt` -> access `mdm.jpg`
- After researching dropped files related to two files above, there is no malware executable that we need. Although `mdm.jpg` is the secondary executable, it is not also the answer.
- Return to malicious ip `45.126.209.4` , attacker perhaps continue installing`download.exe` from C&C server after `xlm.txt` according to virustotal. 

![](../../../zimage/Pasted%20image%2020250722140028.png)

![](../../../zimage/Pasted%20image%2020250722140917.png)

Q4: What is the malware family label based on Alibaba?

Answer: AsyncRat

![](../../../zimage/Pasted%20image%2020250722141330.png)

Q5: What is the timestamp of the malware's creation?

Answer: 2023-10-30 15:08

Q6: Which LOLBin is leveraged for stealthy process execution in this script? Provide the full path.

Answer: `C:\Windows\Microsoft.NET\Framework\v4.0.30319\RegSvcs.exe`

- On `mdm.jpg`, delete `#` to deobfuscate the script. 

![](../../../zimage/Pasted%20image%2020250722145034.png)

Q7: The script is designed to drop several files. List the names of the files dropped by the script.

Answer: Conted.vbs,Conted.bat,Conted.ps1

- `Conted.ps1`

![](../../../zimage/Pasted%20image%2020250722145418.png)

- `Conted.bat`

![](../../../zimage/Pasted%20image%2020250722145446.png)

- `Conted.vbs`

![](../../../zimage/Pasted%20image%2020250722145701.png)
