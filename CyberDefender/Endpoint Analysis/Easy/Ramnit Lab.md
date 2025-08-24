- Tags: #volatility3 #virustotal 

---
## Scenario

> Our intrusion detection system has alerted us to suspicious behavior on a workstation, pointing to a likely malware intrusion. A memory dump of this system has been taken for analysis. Your task is to analyze this dump, trace the malware’s actions, and report key findings.

---
## Questions & Answers

Q1: What is the name of the process responsible for the suspicious activity?

```
vol -f .\159-Ramnit\temp_extract_dir\memory.dmp windows.pslist
```

![](../../../zimage/Pasted%20image%2020250724203219.png)

Q2: What is the exact path of the executable for the malicious process? 

```
vol -f .\159-Ramnit\temp_extract_dir\memory.dmp windows.cmdline
```

![](../../../zimage/Pasted%20image%2020250724202518.png)

Q3: Identifying network connections is crucial for understanding the malware's communication strategy. What IP address did the malware attempt to connect to?

```
vol -f .\159-Ramnit\temp_extract_dir\memory.dmp windows.netscan
```

![](../../../zimage/Pasted%20image%2020250724210533.png)

Q4: To determine the specific geographical origin of the attack, Which city is associated with the IP address the malware communicated with?

![](../../../zimage/Pasted%20image%2020250724210544.png)

Q5: Hashes serve as unique identifiers for files, assisting in the detection of similar threats across different machines. What is the SHA1 hash of the malware executable?

```
vol -f .\159-Ramnit\temp_extract_dir\memory.dmp windows.dumpfile --pid 4628
```

![](../../../zimage/Pasted%20image%2020250724210648.png)

![](../../../zimage/Pasted%20image%2020250724211058.png)

Q6: Examining the malware's development timeline can provide insights into its deployment. What is the compilation timestamp for the malware?

![](../../../zimage/Pasted%20image%2020250724211121.png)

Q7: Identifying the domains associated with this malware is crucial for blocking future malicious communications and detecting any ongoing interactions with those domains within our network. Can you provide the domain connected to the malware?

![](../../../zimage/Pasted%20image%2020250724211139.png)
