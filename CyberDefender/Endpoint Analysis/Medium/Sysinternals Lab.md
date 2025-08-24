- Tags: #FTK-imager #AmCache #virustotal #PSReadline #Rozena

Conduct endpoint forensic analysis to detect, analyze, and understand malware infections using disk images, registry artifacts, and threat intelligence.
## Scenario

> A user thought they were downloading the SysInternals tool suite and attempted to open it, but the tools did not launch and became inaccessible. Since then, the user has observed that their system has gradually slowed down and become less responsive.

## Questions & Answers
Q1: What was the malicious executable file name that the user downloaded?

Answer: `SysInternals.exe`

As the file was tampered or deleted prior to the disk capture (entirely of zeros), the hash is incorrect but still get metadata.

![](../../../zimage/Pasted%20image%2020250731221748.png)

![](../../../zimage/Pasted%20image%2020250731215720.png)

Q2: When was the last time the malicious executable file was modified?

Answer: `11/15/2022 21:18`

![](../../../zimage/Pasted%20image%2020250731215757.png)

Q3: What is the SHA1 hash value of the malware?

Answer: `fa1002b02fc5551e075ec44bb4ff9cc13d563dcf`

- False information as the file is entirely of zeros.

![](../../../zimage/Pasted%20image%2020250731221914.png)

![](../../../zimage/Pasted%20image%2020250731220626.png)

- To know the hash, we need to access alternative source of evidence: `AmCache`.
- `AmCache` is a Windows registry hive that records metadata about executable files that have been run on the system. This metadata includes the file path, hash values, and timestamps, making it an invaluable resource for forensic investigators when file content is unavailable or altered. To extract this information, we utilize a tool called `AmCacheParser`, developed by Eric Zimmerman.
- AmCache file's location: `C:\Windows\AppCompat\Programs\Amcache.hve`

```
.\AmcacheParser.exe -f "C:\Users\DELL\Downloads\Amcache.hve" --csv .
```

![](../../../zimage/Pasted%20image%2020250801105703.png)

![](../../../zimage/Pasted%20image%2020250801105613.png)

Q4: Based on the Alibaba vendor, what is the malware's family?

Answer: `Rozena`

![](../../../zimage/Pasted%20image%2020250801105458.png)

Q5: What is the first mapped domain's Fully Qualified Domain Name (FQDN)?

Answer: `www.malware430.com`

![](../../../zimage/Pasted%20image%2020250801105442.png)

Q6: The mapped domain is linked to an IP address. What is that IP address?

Answer: `192.168.15.10`

- I had searched the domain, but did not resolve the IPv4. The resolved ip is unknown, maybe it is internal or shut down.
- To determine the IP address linked to the mapped domain, we need to investigate whether any malicious commands were executed on the system that altered network configurations or redirected traffic.
=> Powershell, cmd.

**Powershell location:** 
```
C:\Users\<username>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
```

![](../../../zimage/Pasted%20image%2020250801125855.png)

Q7: What is the name of the executable dropped by the first-stage executable?

Answer: `vmtoolsIO.exe`

![](../../../zimage/Pasted%20image%2020250801131928.png)

Q8: What is the name of the service installed by 2nd-stage executable?

Answer: `VMwareIOHelperService`

![](../../../zimage/Pasted%20image%2020250801131933.png)

---