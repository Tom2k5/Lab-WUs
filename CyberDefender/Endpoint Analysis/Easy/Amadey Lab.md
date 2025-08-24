- **Tags:** #memory-forensic #volatilityv3

---
## Questions & Answers

Q1: In the memory dump analysis, determining the root of the malicious activity is essential for comprehending the extent of the intrusion. What is the name of the parent process that triggered this malicious behavior?
- Answer: `lssass.exe` -> masquerade `lsass.exe`.

```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.pslist
```
- `lssass.exe` -> PID: 2748, PPID: 2524.

![](../../../zimage/Screenshot%202025-07-17%20214829.png)

Q2: Once the rogue process is identified, its exact location on the device can reveal more about its nature and source. Where is this process housed on the workstation?
- Answer: `C:\Users\0XSH3R~1\AppData\Local\Temp\925e7e99c5\lssass.exe`

```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.dlllist --pid 2748
```

![](../../../zimage/Screenshot%202025-07-17%20214805.png)

Q3: Persistent external communications suggest the malware's attempts to reach out C2C server. Can you identify the Command and Control (C2C) server IP that the process interacts with?
- Answer: 41.75.84.12

```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.netscan | column -t
```

![](../../../zimage/Pasted%20image%2020250717220130.png)

Q4: Following the malware link with the C2C, the malware is likely fetching additional tools or modules. How many distinct files is it trying to bring onto the compromised workstation?
- Answer: 2

```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.memmap --pid 2748 --dump
```

```
strings pid.2748.dump | grep "GET /"
```

![](../../../zimage/Pasted%20image%2020250717222259.png)

Q5: Identifying the storage points of these additional components is critical for containment and cleanup. What is the full path of the file downloaded and used by the malware in its malicious activity?
- Answer: `C:\Users\0xSh3rl0ck\AppData\Roaming\116711e5a2ab05\clip64.dll`

**C1:**
```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.cmdline | grep "clip64.dll"
```

![](../../../zimage/Pasted%20image%2020250717223816.png)

**C2:**
```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.filescan | grep "clip64.dll"
```

![](../../../zimage/Pasted%20image%2020250717224712.png)

Q6: Once retrieved, the malware aims to activate its additional components. Which child process is initiated by the malware to execute these files?
- Answer: `rundll32.exe`

```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.pstree --pid 2748
```

![](../../../zimage/Pasted%20image%2020250717224127.png)

Q7: Understanding the full range of Amadey's persistence mechanisms can help in an effective mitigation. Apart from the locations already spotlighted, where else might the malware be ensuring its consistent presence?
- Answer: `C:\Windows\System32\Tasks\lssass.exe`

```
python3 vol.py -f /home/ubuntu/Desktop/'Start here'/Artifacts/'Windows 7 x64-Snapshot4.vmem' windows.filescan | grep "lssass.exe"
```

![](../../../zimage/Pasted%20image%2020250717224827.png)

---
# Note
- Each process dump contains IP, downloaded file, many own process-related things.
- `filescan` can show all directory of process and other files, folders.
- `dlllist` shows directory of process and images loaded.
- `cmdline` (command line) shows the arguments used by process.