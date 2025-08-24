- Tags: #volatility3 #HxD 
## Scenario

> A memory image was acquired from a suspected compromised Windows workstation. The system belonged to a user flagged for potentially malicious activities, including unauthorized access attempts and unusual browsing patterns. The security team observed network activity to external IPs associated with encrypted communication services.

> Your task is to analyze the provided memory dump to uncover details about the processes involved, identify active connections at the time of the compromise, and trace the usage patterns of specific applications.

## Questions & Answers
Q1: What time was the RAM image acquired according to the suspect system?

Answer: `2021-04-30 17:52`

```
windows.info
```

![](../../../zimage/Pasted%20image%2020250805232427.png)

Q2: What is the SHA256 hash value of the RAM image?

Answer: `9db01b1e7b19a3b2113bfb65e860fffd7a1630bdf2b18613d206ebf2aa0ea172`

```
Get-FileHash .\20210430-Win10Home-20H2-64bit-memdump.mem -Algorithm SHA256
```

Q3: What is the process ID of **brave.exe**?

Answer: `4856`

```
windows.pslist
```

![](../../../zimage/Pasted%20image%2020250805232612.png)

Q4: How many established network connections were there at the time of acquisition?

Answer: `10`

```
vol -f "20210430-Win10Home-20H2-64bit-memdump.mem" windows.netscan | Select-String "ESTABLISHED"
```

![](../../../zimage/Pasted%20image%2020250805233733.png)

Q5: Which domain name does Chrome have an established network connection with?

Answer: `protonmail.ch`

![](../../../zimage/Pasted%20image%2020250805233717.png)

Q6: What is the MD5 hash value of the process executable for PID **6988**?

Answer: `0b493d8e26f03ccd2060e0be85f430af`

```
vol -f "20210430-Win10Home-20H2-64bit-memdump.mem" windows.pslist --pid 6988 --dump
```

![](../../../zimage/Pasted%20image%2020250806000333.png)

- `pslist --dump` : Dump memory of the only process executable file that is still running. 
- `dumpfiles` : File objects on RAM is not maybe intergity.
- `memmap --dump` : Memory files contain not only EXEs, but also DLLs loaded.

Q7: Can you identify the word that begins at offset **0x45BE876** and is 6 bytes long?

Answer: `hacker`

![](../../../zimage/Pasted%20image%2020250806003343.png)

Q8: What is the creation date and time of the parent process of **powershell.exe**?

Answer: `2021-04-30 17:39`

![](../../../zimage/Pasted%20image%2020250806003602.png)

Q9: What is the full path and name of the last file opened in notepad?

Answer: `C:\Users\JOHNDO~1\AppData\Local\Temp\7zO4FB31F24\accountNum`

![](../../../zimage/Pasted%20image%2020250806003849.png)

Q10: How long did the suspect use **Brave** browser? (In Hours)

Answer: `4`

To determine how long the Brave browser was used, the `UserAssist` registry key was analyzed. The `UserAssist` key is a valuable resource in forensic investigations, as it tracks applications executed by the user through the Windows Explorer shell. This key stores metadata about application usage, including execution timestamps and the duration the application was active, making it critical for reconstructing a timeline of user activity.

```
vol -f "20210430-Win10Home-20H2-64bit-memdump.mem" windows.registry.userassist | Select-String "brave"
```

![](../../../zimage/Pasted%20image%2020250806121323.png)

```
* 0xa80333cda000        \??\C:\Users\John Doe\ntuser.dat
ntuser.dat\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{CEBFF5CD-ACE2-4F4F-9178-9926F41749EA}\Count   2021-04-30 17:52:18.000000 UTC  Value
Brave   N/A     9       22      4:01:54.328000  2021-04-30 17:48:45.000000 UTC
```

---