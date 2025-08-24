- Tags: #volatility3 
## Scenario

> As a member of the Security Blue team, your assignment is to analyze a memory dump using Redline and Volatility tools. Your goal is to trace the steps taken by the attacker on the compromised machine and determine how they managed to bypass the Network Intrusion Detection System (NIDS). Your investigation will identify the specific malware family employed in the attack and its characteristics. Additionally, your task is to identify and mitigate any traces or footprints left by the attacker.

## Questions & Answers

Q1: What is the name of the suspicious process?

Answer: `oneetx.exe`

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.pstree
```

![](../../../zimage/Pasted%20image%2020250725002518.png)

- `oneetx.exe` resides in `\temp` folder and is the parent process of `rundll32.exe`, which is utilized to run `DLLs` for malevolent purposes.

Q2: What is the child process name of the suspicious process?

Answer: `rundll32.exe`

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.pstree --pid 5896
```

![](../../../zimage/Pasted%20image%2020250725003145.png)

Q3: What is the memory protection applied to the suspicious process memory region?

Answer: `PAGE_EXECUTE_READWRITE`

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.malfind --pid 5896
```

![](../../../zimage/Pasted%20image%2020250725003958.png)

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.vadinfo --pid 5896
```

![](../../../zimage/Pasted%20image%2020250725133930.png)

- Memory protections are attributes assigned to different memory regions to define how they can be accessed or manipulated.
	- `PAGE_READONLY`, which restricts memory access to reading.
	- `PAGE_READWRITE`, which allows reading and writing.
	- `PAGE_EXECUTE_READWRITE` allows memory to be both written to and executed directly, which is an indicator of malicious code injection (e.g., shellcode). While it can be legitimately used by JIT compilers or debugging tools, finding this permission in unexpected locations is typically suspicious in forensics.
	- `PAGE_EXECUTE_WRITECOPY` is tied to Windows’ copy-on-write mechanism for shared executable memory (e.g., DLL sections). When only read and execute operation, memory will be shared. While write operation creates a private copy for the process, limiting widespread modification. However, attackers could abuse it by secretly patching DLLs, although it is generally less common and less overtly suspicious than read-write-execute permissions.

- `Code injection` is a technique commonly employed by attackers to insert and execute malicious code within the memory space of legitimate processes. Attackers might allocate memory with executable permissions, write their code to this space, and then execute it, effectively hijacking a legitimate process.

Q4: What is the name of the process responsible for the VPN connection?

Answer: `outline.exe`

- VPNs (Virtual Private Networks) enable secure, encrypted communication between a device and a remote network, often involving multiple processes working together. These processes typically establish a secure tunnel for data transmission and manage the underlying network protocols.
- During the memory analysis, the process tree output identified a process named `tun2socks.exe`. This process is associated with VPN functionalities and is often used as a utility for translating SOCKS proxy traffic into IP packets. However, `tun2socks.exe` is not an independent process. It operates under the control of its parent process, which orchestrates the VPN connection. Further inspection of the process tree reveals that the parent process of `tun2socks.exe` is `outline.exe`.

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.netscan
```

![](../../../zimage/Pasted%20image%2020250725113858.png)

This process is associated with VPN functionalities and is often used as a utility for translating SOCKS proxy traffic into IP packets.  `tun2socks.exe` operates under the control of its parent process, which orchestrates the VPN connection. The parent process of `tun2socks.exe` is `outline.exe`.

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.pstree
```

![](../../../zimage/Pasted%20image%2020250725114723.png)

Q5: What is the attacker's IP address?

Answer: `77.91.124.20`

```
vol -f .\106-RedLine\temp_extract_dir\MemoryDump.mem windows.netscan
```

![](../../../zimage/Pasted%20image%2020250725114920.png)

Q6: What is the full URL of the PHP file that the attacker visited?

Answer: `http://77.91.124.20/store/games/index.php`

```
strings \106-RedLine\temp_extract_dir\MemoryDump.mem | grep "77.91.124.20"
```

![](../../../zimage/Pasted%20image%2020250725115134.png)

Q7: What is the full path of the malicious executable?

Answer: `C:\Users\Tammam\AppData\Local\Temp\c3912af058\oneetx.exe`

![](../../../zimage/Pasted%20image%2020250725015950.png)

---
## Summary

### Defense Evasion
- Malicious executable `oneetx.exe` run under `svchost.exe`, is also the parent process of `rundll32.exe`, which can be leveraged to proxy execution of malicious code.
Reference: [System Binary Proxy Execution: Rundll32, Sub-technique T1218.011 - Enterprise | MITRE ATT&CK®](https://attack.mitre.org/techniques/T1218/011/)

- `PAGE_EXECUTE_READWRITE` allows code injection within the memory space of legitimate process for evading process-based defenses
Reference: [Process Injection, Technique T1055 - Enterprise | MITRE ATT&CK®](https://attack.mitre.org/techniques/T1055/)

### Privileged Escalation
- `PAGE_EXECUTE_READWRITE` allows code injection within the memory space of legitimate process for elevated privileges. 
Reference: [Process Injection, Technique T1055 - Enterprise | MITRE ATT&CK®](https://attack.mitre.org/techniques/T1055/)

### Command and Control
- Process communicates C&C server using application layer protocols associated with web traffic to avoid detection/network filtering by blending in with existing traffic.
Reference: [Application Layer Protocol: Web Protocols, Sub-technique T1071.001 - Enterprise | MITRE ATT&CK®](https://attack.mitre.org/techniques/T1071/001/)
