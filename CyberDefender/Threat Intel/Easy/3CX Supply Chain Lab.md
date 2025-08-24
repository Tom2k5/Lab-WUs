- Tags: #virustotal

---
## Scenario

> A large multinational corporation heavily relies on the 3CX software for phone communication, making it a critical component of their business operations. After a recent update to the 3CX Desktop App, antivirus alerts flag sporadic instances of the software being wiped from some workstations while others remain unaffected. Dismissing this as a false positive, the IT team overlooks the alerts, only to notice degraded performance and strange network traffic to unknown servers. Employees report issues with the 3CX app, and the IT security team identifies unusual communication patterns linked to recent software updates.

> As the threat intelligence analyst, it's your responsibility to examine this possible supply chain attack. Your objectives are to uncover how the attackers compromised the 3CX app, identify the potential threat actor involved, and assess the overall extent of the incident.

 ---
## Questions & Answers

Q1: Understanding the scope of the attack and identifying which versions exhibit malicious behavior is crucial for making informed decisions if these compromised versions are present in the organization. How many versions of 3CX **running on Windows** have been flagged as malware?
- Answer: 2

![](../../../zimage/Pasted%20image%2020250719002627.png)

![](../../../zimage/Pasted%20image%2020250719004318.png)

Q2: Determining the age of the malware can help assess the extent of the compromise and track the evolution of malware families and variants. What's the UTC creation time of the `.msi` malware?
- Answer: 2023-03-13 06:33

![](../../../zimage/Pasted%20image%2020250719004401.png)

Q3: Executable files (`.exe`) are frequently used as primary or secondary malware payloads, while dynamic link libraries (`.dll`) often load malicious code or enhance malware functionality. Analyzing files deposited by the Microsoft Software Installer (`.msi`) is crucial for identifying malicious files and investigating their full potential. Which malicious DLLs were dropped by the `.msi` file?
- Answer: ffmpeg.dll,d3dcompiler_47.dll

Go to File Dropped on Behavior:

![](../../../zimage/Pasted%20image%2020250719004833.png)

Q4: Recognizing the persistence techniques used in this incident is essential for current mitigation strategies and future defense improvements. What is the MITRE Technique ID employed by the `.msi` files to load the malicious DLL?
- Answer: T1574

![](../../../zimage/Pasted%20image%2020250719005922.png)

Q5: Recognizing the malware type (`threat category`) is essential to your investigation, as it can offer valuable insight into the possible malicious actions you'll be examining. What is the threat category of the two malicious DLLs?
- Answer: Trojan

![](../../../zimage/Pasted%20image%2020250719010300.png)

![](../../../zimage/Pasted%20image%2020250719010351.png)

Q6: As a threat intelligence analyst conducting dynamic analysis, it's vital to understand how malware can evade detection in virtualized environments or analysis systems. This knowledge will help you effectively mitigate or address these evasive tactics. What is the MITRE ID for the virtualization/sandbox evasion techniques used by the two malicious DLLs?
- Answer: T1497

![](../../../zimage/Pasted%20image%2020250719010619.png)

Q7: When conducting malware analysis and reverse engineering, understanding anti-analysis techniques is vital to avoid wasting time. Which hypervisor is targeted by the anti-analysis techniques in the `ffmpeg.dll` file?
- Answer: VMware

![](../../../zimage/Pasted%20image%2020250719012856.png)

Q8: Identifying the cryptographic method used in malware is crucial for understanding the techniques employed to bypass defense mechanisms and execute its functions fully. What encryption algorithm is used by the `ffmpeg.dll` file?
- Answer: RC4

![](../../../zimage/Pasted%20image%2020250719013101.png)

Q9: As an analyst, you've recognized some TTPs involved in the incident, but identifying the APT group responsible will help you search for their usual TTPs and uncover other potential malicious activities. Which group is responsible for this attack?
- Answer: Lazarus

Search: [3CX hack highlights risk of cascading software supply-chain compromises | CSO Online](https://www.csoonline.com/article/575125/3cx-hack-highlights-risk-of-cascading-software-supply-chain-compromises.html#:~:text=At%20the%20end%20of%20March%2C%20an%20international%20VoIP,and%20macOS%20applications%20being%20poisoned%20with%20malicious%20code.)

![](../../../zimage/Pasted%20image%2020250719092421.png)

