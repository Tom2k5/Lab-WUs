- Tags: #wireshark #EventViewer #eventID-400 #eventID-600 #BlueSky-Ransomware
## Scenario

> A high-profile corporation that manages critical data and services across diverse industries has reported a significant security incident. Recently, their network has been impacted by a suspected ransomware attack. Key files have been encrypted, causing disruptions and raising concerns about potential data compromise. Early signs point to the involvement of a sophisticated threat actor. Your task is to analyze the evidence provided to uncover the attacker’s methods, assess the extent of the breach, and aid in containing the threat to restore the network’s integrity.

## Questions & Answers

Q1: Knowing the source IP of the attack allows security teams to respond to potential threats quickly. Can you identify the source IP responsible for potential port scanning activity?

Answer: 

![](../../../zimage/Pasted%20image%2020250728113210.png)

Q2: During the investigation, it's essential to determine the account targeted by the attacker. Can you identify the targeted account username?

- Attacker: 87.96.21.84
- Victim: 87.96.21.81

![](../../../zimage/Pasted%20image%2020250728115914.png)

Q3: We need to determine if the attacker succeeded in gaining access. Can you provide the correct password discovered by the attacker?

Answer:

```
tcp.stream eq 1161
```

![](../../../zimage/Pasted%20image%2020250728115914.png)

Q4: Attackers often change some settings to facilitate lateral movement within a network. What setting did the attacker enable to control the target host further and execute further commands?

![](../../../zimage/Pasted%20image%2020250728130334.png)

![](../../../zimage/Pasted%20image%2020250728130357.png)

![](../../../zimage/Pasted%20image%2020250728141018.png)

Q5: Process injection is often used by attackers to escalate privileges within a system. What process did the attacker inject the C2 into to gain administrative privileges?

![](../../../zimage/Pasted%20image%2020250728141050.png)

Q6:

![](../../../zimage/Pasted%20image%2020250728141404.png)

![](../../../zimage/Pasted%20image%2020250728141334.png)

Q7: Understanding which group Security Identifier (SID) the malicious script checks to verify the current user's privileges can provide insights into the attacker's intentions. Can you provide the specific Group SID that is being checked?

![](../../../zimage/Pasted%20image%2020250728142030.png)


Q8:

![](../../../zimage/Pasted%20image%2020250728142011.png)

Q9: 

![](../../../zimage/Pasted%20image%2020250728142205.png)

Q10:

1179

![](../../../zimage/Pasted%20image%2020250728142645.png)

Q11:

![](../../../zimage/Pasted%20image%2020250728143153.png)

![](../../../zimage/Pasted%20image%2020250728143215.png)

Q12: What's the invoked PowerShell script used by the attacker for dumping credentials?

Answer: `Invoke-PowerDump.ps1`


Q13: Understanding which credentials have been compromised is essential for assessing the extent of the data breach. What's the name of the saved text file containing the dumped credentials?

Answer: `hashes.txt`

Q14: Knowing the hosts targeted during the attacker's reconnaissance phase, the security team can prioritize their remediation efforts on these specific hosts. What's the name of the text file containing the discovered hosts?

Answer: `extracted_hosts.txt`

```
tcp.stream eq 1188
```

![](../../../zimage/Pasted%20image%2020250728163828.png)

Q15: After hash dumping, the attacker attempted to deploy ransomware on the compromised host, spreading it to the rest of the network through previous lateral movement activities using SMB. You’re provided with the ransomware sample for further analysis. By performing behavioral analysis, what’s the name of the ransom note file?

Answer: 

![](../../../zimage/Pasted%20image%2020250728164922.png)

Q16: In some cases, decryption tools are available for specific ransomware families. Identifying the family name can lead to a potential decryption solution. What's the name of this ransomware family?

Answer: 

![](../../../zimage/Pasted%20image%2020250728165645.png)

---
