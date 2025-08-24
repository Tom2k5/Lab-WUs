- Tags: #volatility3 #volatility2 #SAM #ShimCache
## Scenario

> A SOC analyst took a memory dump from a machine infected with a meterpreter malware. As a Digital Forensicators, your job is to analyze the dump, extract the available indicators of compromise (IOCs) and answer the provided questions.

## Questions & Answers

Q1: What is the SHA1 hash of Triage-Memory.mem (memory dump)?

```
Get-FileHash .\Triage-Memory.mem -Algorithm SHA1
```

Answer: `C95E8CC8C946F95A109EA8E47A6800DE10A27ABD`

Q2: What volatility profile is the most appropriate for this machine? (ex: Win10x86_14393)

Answer: `Win7SP1x64`

```
python vol.py -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" imageinfo
```

![](../../../zimage/Pasted%20image%2020250809214238.png)

- KDBG : 0xf800029f80a
- Profile : Win7SP1x64

Q3: What was the process ID of notepad.exe?

Answer: `3032`

```
python vol.py -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" --profile=Win7SP1x64 -g 0xf800029f80a pslist
```

![](../../../zimage/Pasted%20image%2020250809215254.png)

Q4: Name the child process of wscript.exe.
 
Answer: `UWkpjFjDzM.exe`

![](../../../zimage/Pasted%20image%2020250809215604.png)

- PID: 3496

Q5: What was the IP address of the machine at the time the RAM dump was created?

Answer: `10.0.0.101`

![](../../../zimage/Pasted%20image%2020250809220221.png)

Q6: Based on the answer regarding the infected PID, can you determine the IP of the attacker?

Answer: `10.0.0.106`

![](../../../zimage/Pasted%20image%2020250809220225.png)

Q7: How many processes are associated with VCRUNTIME140.dll?

Answer: `5`

![](../../../zimage/Pasted%20image%2020250809221748.png)

![](../../../zimage/Pasted%20image%2020250809221759.png)

![](../../../zimage/Pasted%20image%2020250809221813.png)

![](../../../zimage/Pasted%20image%2020250809221902.png)

![](../../../zimage/Pasted%20image%2020250809221833.png)

Q8: After dumping the infected process, what is its md5 hash?

Answer: `690ea20bc3bdfb328e23005d9a80c290`

```
python vol.py -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" --profile=Win7SP1x64 -g 0xf800029f80a procdump -p 3496 --dump-dir="C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir"
```

![](../../../zimage/Pasted%20image%2020250809225034.png)

![](../../../zimage/Pasted%20image%2020250809225517.png)

Q9: What is the LM hash of Bob's account?

Answer: `aad3b435b51404eeaad3b435b51404ee`

```
vol -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" windows.registry.hashdump
```

![](../../../zimage/Pasted%20image%2020250809232309.png)

Q10: What memory protection constants does the VAD node at 0xfffffa800577ba10 have?

Answer: `PAGE_READONLY`

![](../../../zimage/Pasted%20image%2020250809233912.png)

```
vol -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" windows.vadinfo | Select-String "0xfffffa800577ba10" > C:\Users\DELL\Downloads\65-DumpMe\test.txt
```

![](../../../zimage/Pasted%20image%2020250809235918.png)

Q11: What memory protection did the VAD starting at 0x00000000033c0000 and ending at 0x00000000033dffff have?

Answer: `PAGE_NOACCESS`

```
vol -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" windows.vadinfo | Select-String "0x33c0000" > C:\Users\DELL\Downloads\65-DumpMe\test.txt
```

![](../../../zimage/Pasted%20image%2020250810000833.png)

Q12: There was a VBS script that ran on the machine. What is the name of the script? (submit without file extension)

Answer: `vhjReUDEuumrX`

```
vol -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" windows.cmdline | Select-String "VBS"
```

![](../../../zimage/Pasted%20image%2020250810001231.png)

Q13: An application was run at 2019-03-07 23:06:58 UTC. What is the name of the program? (Include extension)

Answer: `Skype.exe`

```
vol -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" windows.shimcachemem | Select-String "2019-03-07 23:06:58"
```

![](../../../zimage/Pasted%20image%2020250810002922.png)

Q14: What was written in `notepad.exe` at the time when the memory dump was captured?

Answer: `flag<REDBULL_IS_LIFE>`

```
vol -f "C:\Users\DELL\Downloads\65-DumpMe\temp_extract_dir\Triage-Memory.mem" windows.memmap --pid 3032 --dump
```

```
strings .\pid.3032.dmp | Select-String -Pattern "<([^>]*_[A-Za-z0-9]{4})>"
```

![](../../../zimage/Pasted%20image%2020250810013623.png)

Q15: What is the short name of the file at file record 59045?

Answer: `EMPLOY~1.XLS`

![](../../../zimage/Pasted%20image%2020250810021333.png)

- MFT record stores metadata about file, directory.
- Long name: `EmployeeInformation.xlsx`

Q16: This box was exploited and is running meterpreter. What was the infected PID?

Answer: `3496`

![](../../../zimage/Pasted%20image%2020250809215604.png)

![](../../../zimage/Pasted%20image%2020250810022616.png)

---