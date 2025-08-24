- Tags: #volatilityv3 #rootkit

Develop practical skills in Windows memory forensics using Volatility by detecting malware indicators, analyzing suspicious processes, and identifying code injection and unauthorized DLLs in a compromised system.
## Scenario

> A multinational corporation has suffered a cyber attack, resulting in the theft of sensitive data. The attack employed a previously unseen variant of the BlackEnergy v2 malware. The company's security team has obtained a memory dump from the infected machine and is seeking your expertise as a SOC analyst to analyze the dump in order to understand the scope and impact of the attack.

## Questions & Answers
Q1: Which volatility profile would be best for this machine?

Answer: `WinXPSP2x86`

![](../../../zimage/Pasted%20image%2020250801162109.png)

Q2: How many processes were running when the image was acquired?

Answer: `19`

![](../../../zimage/Pasted%20image%2020250801162526.png)

Q3: What is the process ID of `cmd.exe`?

Answer: `1960`

![](../../../zimage/Pasted%20image%2020250801162526.png)

Q4: What is the name of the most suspicious process?

Answer: `rootkit.exe`

Q5: Which process shows the highest likelihood of code injection?

Answer: `svchost.exe`

![](../../../zimage/Pasted%20image%2020250801163712.png)

- `svchost.exe` is likelihood of code injection, as malicious process always works under it to evade detection.
- `PAGE_EXECUTE_READWRITE` : **Sign of code injection.**

![](../../../zimage/Pasted%20image%2020250801165707.png)

- `MZ` : It is the signature of process injection by DLL or EXE.

Q6: There is an odd file referenced in the recent process. Provide the full path of that file.

Answer: `C:\WINDOWS\system32\drivers\str.sys`

- svchost.exe PID: 880

```
vol -f .\99-BlackEnergy\temp_extract_dir\CYBERDEF-567078-20230213-171333.raw windows.handles --pid 880
```

These handles provide valuable insights into the resources a process interacts with during its operation, which can reveal anomalies or suspicious activity.

![](../../../zimage/Pasted%20image%2020250801164642.png)

This file is located within the `system32\drivers` directory, a common location for legitimate system drivers. The file name, `str.sys`, stands out as unusual, as it does not conform to standard naming conventions for system driver files. Malicious actors often plant files in this directory to achieve kernel-level access or persistence. Driver files like this are commonly associated with advanced threats such as rootkits, which use such files to hide their activities, intercept system calls, or control processes and network traffic.

Q7: What is the name of the injected DLL file loaded from the recent process?

Answer: `msxml3r.dll`

```
vol -f .\99-BlackEnergy\temp_extract_dir\CYBERDEF-567078-20230213-171333.raw windows.ldrmodules --pid 880
```

This plugin examines the loaded modules (DLLs) within a specific process and categorizes them into three key lists: `InLoad`, `InInit`, and `InMem`. These lists correspond to whether a DLL is visible in the process’s load list, initialization list, or memory mapping. Injected DLLs often bypass normal loading mechanisms, making them invisible in one or more of these categories.

![](../../../zimage/Pasted%20image%2020250801170119.png)

In the results, a notable anomaly is observed: the DLL file `msxml3r.dll` is loaded by `svchost.exe`but is marked as `False` in the `InLoad`, `InInit`, and `InMem` columns.

=> DLL injection.

`DLL injection` is a common technique used by attackers to execute malicious code within the context of a legitimate process.

Q8: What is the base address of the injected DLL?

Answer: `0x980000`

![](../../../zimage/Pasted%20image%2020250801165707.png)

---
## Summary

```ad-summary
By all evidences, attacker conducts DLL injection (`msxml3r.dll`) into `svchost.exe` for privileged escalation. Moreover, it runs (0x340) `str.sys` on `C:\WINDOWS\system32\drivers` associated to `rootkit.exe` for defense evasion.
```
