## Scenario

> You are an investigator assigned to assist Drumbo, a company that recently fell victim to a ransomware attack. The attack began when an employee received an email that appeared to be from the boss. It featured the company’s logo and a familiar email address. Believing the email was legitimate, the employee opened the attachment, which compromised the system and deployed ransomware, encrypting sensitive files. Your task is to investigate and analyze the artifacts to uncover information about the attacker.

## Questions & Answers

Q1: The phishing email used to deliver the malicious attachment showed several indicators of a potential social engineering attempt. Recognizing these indicators can help identify similar threats in the future. What is the suspicious email address that sent the attachment?

Answer: `theceojamessmith@Drurnbo.com`

- Open with **Mozilla Thunderbird**

![](../../../zimage/Pasted%20image%2020250725210932.png)

The attackers substituted the letter "n" in place of "m," creating "`drurnbo.com`" instead of "`drumbo.com`."

Q2: The ransomware was identified as part of a known malware family. Determining its family name can provide critical insights into its behavior and remediation strategies.  
What is the family name of the ransomware identified during the investigation?

Answer: `BadRabbit`

![](../../../zimage/Pasted%20image%2020250725211523.png)

![](../../../zimage/Pasted%20image%2020250725212236.png)

Q3: Upon execution, the ransomware dropped a file onto the compromised system to initiate its payload. Identifying this file is essential for understanding its infection process.  
What is the name of the first file dropped by the ransomware?

Answer: `infpub.dat`

- On Relations

![](../../../zimage/Pasted%20image%2020250725212754.png)

![](../../../zimage/Pasted%20image%2020250725213958.png)

Q4: Inside the dropped file, the malware contained hardcoded artifacts, including usernames and passwords that could provide clues about its origins or configuration.  
What is the only person's username found within the dropped file?

Answer: alex

1. Download the file, then open it.

![](../../../zimage/Pasted%20image%2020250725220814.png)

2. Search the report.

![](../../../zimage/Pasted%20image%2020250725221755.png)

Q5: After execution, the ransomware communicated with a C2 server. Recognizing its communication techniques can assist in mitigation.  
What MITRE ATT&CK sub-technique describes the ransomware’s use of web protocols for sending and receiving data?

Answer: `T1071.001`

![](../../../zimage/Pasted%20image%2020250726115600.png)

![](../../../zimage/Pasted%20image%2020250726123952.png)

Q6: Persistence mechanisms are a hallmark of sophisticated ransomware. Identifying how persistence was achieved can aid in recovery and prevention of reinfection.  
What is the MITRE ATT&CK Sub-Technique ID associated with the ransomware’s persistence technique?

Answer: `T1053.005`

This technique allows attackers to maintain access to compromised systems by scheduling malicious tasks to execute automatically at specified times or system events, ensuring that the ransomware can reinfect or continue its malicious operations even after a system reboot.

![](../../../zimage/Pasted%20image%2020250726124049.png)

```
schtasks /Create /RU SYSTEM /SC ONSTART /TN rhaegal /TR "C:\WINDOWS\system32\cmd.exe /C Start \"\" \"C:\Windows\dispci.exe\" -id 3705069510 && exit"
```

Q7: As part of its infection chain, the ransomware created specific tasks to ensure its continued operation. Recognizing these tasks is crucial for system restoration. What are the names of the tasks created by the ransomware during execution?

Answer: `rhaegal, drogon`

```
schtasks /Create /RU SYSTEM /SC ONSTART /TN rhaegal /TR "C:\WINDOWS\system32\cmd.exe /C Start \"\" \"C:\Windows\dispci.exe\" -id 3705069510 && exit"
```

```
schtasks /Create /SC once /TN drogon /RU SYSTEM /TR "C:\WINDOWS\system32\shutdown.exe /r /t 0 /f" /ST 05:55:00
```

Q8: The malicious binary `dispci.exe` displayed a **suspicious message** upon execution, urging users to disable their defenses. This tactic aimed to evade detection and enable the ransomware's full execution. What suspicious message was displayed in the Console upon executing this binary?

Answer: `Disable your anti-virus and anti-malware programs`

![](../../../zimage/Pasted%20image%2020250725232221.png)

Q9: To modify the Master Boot Record (MBR) and encrypt the victim’s hard drive, the ransomware utilized a specific driver. Recognizing this driver is essential for understanding the encryption mechanism.  
What is the name of the driver used to encrypt the hard drive and modify the MBR?

Answer: `DiskCryptor`

![](../../../zimage/Pasted%20image%2020250726132749.png)

DiskCryptor is a legitimate open-source full-disk encryption tool that has been co-opted by various ransomware families for malicious purposes. In this case, the ransomware leveraged `DiskCryptor` to execute its encryption mechanisms, effectively rendering the system inoperable without the decryption key.

Q10: Attribution is key to understanding the threat landscape. The ransomware was tied to a known attack group through its tactics, techniques, and procedures (TTPs).  
What is the name of the threat actor responsible for this ransomware campaign?

Answer: `Sandworm`

![](../../../zimage/Pasted%20image%2020250726112704.png)

Q11: The ransomware rendered the system unbootable by corrupting critical system components. Identifying the technique used provides insight into its destructive capabilities.  
What is the MITRE ATT&CK ID for the technique used to corrupt the system firmware and prevent booting?

Answer: `T1495`

![](../../../zimage/Pasted%20image%2020250725235255.png)

---