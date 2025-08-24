- Tags: #FTK-imager #Shellbags #prefetch #SAM #mimikatz

## Scenario

> John Doe was accused of doing illegal activities. A disk image of his laptop was taken. Your task as a soc analyst is to analyze the image and understand what happened under the hood.

## Questions & Answers

Q1: What is the MD5 hash value of the suspect disk?

Answer: `9471e69c95d8909ae60ddff30d50ffa1`

![](../../../zimage/Pasted%20image%2020250812165156.png)

Q2: What phrase did the suspect search for on 2021-04-29 18:17:38 UTC? (three words, two spaces in between)

Answer: `password cracking lists`

- Location: `C:\Users\<USERNAME>\AppData\Local\Google\Chrome\User Data\Default\History`

![](../../../zimage/Pasted%20image%2020250812204024.png)

Q3: What is the IPv4 address of the FTP server the suspect connected to?

Answer: `192.168.1.20`

- Location: `C:\Users\<USERNAME>\AppData\Roaming\FileZilla\recentservers.xml`

![](../../../zimage/Pasted%20image%2020250812205611.png)

Q4: What date and time was a password list deleted in UTC? (YYYY-MM-DD HH:MM:SS UTC)

Answer: `2021-04-29 18:22`

- On `Recycle Bin`

![](../../../zimage/Pasted%20image%2020250812211837.png)

Q5: How many times was Tor Browser ran on the suspect's computer? (number only)

Answer: `0`

- Solution 1: Use PECmd to extract run times.

![](../../../zimage/Pasted%20image%2020250812215651.png)

- Solution 2: Use PECmd to extract all execution files, then extract run times by Timeline Explorer.

```
.\PECmd.exe -d "C:\Users\DELL\Downloads\66-Africanfalls\Prefetch" --csv PrefetchCSV
```

![](../../../zimage/Pasted%20image%2020250812223445.png)

- The result only shows the run counts of `TorBrowser Installer`, not its program.

Q6: What is the suspect's email address?

Answer: `dreammaker82@protonmail.com`

- Location: `C:\Users\<USERNAME>\AppData\Local\Google\Chrome\User Data\Default\History`

![](../../../zimage/Pasted%20image%2020250812224920.png)

Q7: What is the FQDN did the suspect port scan?

Answer: `dfir.science`

- Location: `C:\Users\<username>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`

![](../../../zimage/Pasted%20image%2020250812231813.png)

Q8: What country was picture "20210429_152043.jpg" allegedly taken in?

Answer: `zambia`

![](../../../zimage/Pasted%20image%2020250812233018.png)

![](../../../zimage/Pasted%20image%2020250812233033.png)

![](../../../zimage/Pasted%20image%2020250812233006.png)

Q9: What is the parent folder name picture "20210429_151535.jpg" was in before the suspect copy it to "contact" folder on his desktop?

Answer: `Camera`

The investigation starts by extracting metadata from "20210429_151535.jpg", confirming that the image was taken with an LG Electronics device, specifically the LG-Q725K model. This information is critical as it indicates that the file likely originated from a mobile phone or an external storage device before being transferred to the suspect’s computer.

[![](https://download.cyberdefenders.org/BlueYard/writeups/lab_images/AfricanFalls/20.png)](https://download.cyberdefenders.org/BlueYard/writeups/lab_images/AfricanFalls/20.png)
To track the original storage location of the image before it was copied, `ShellBags Explorer` is used to analyze `ShellBags`. `ShellBags` are an essential forensic artifact in Windows that track user interactions with folders, particularly those accessed through Windows Explorer. These registry-based records retain details such as folder paths, timestamps of interactions, and device storage locations, making them valuable in tracking file movements, external device usage, and user activity. Using `ShellBags Explorer` , we can reconstruct the file system hierarchy, identifying where files were originally located before being moved or copied.

The analysis of ShellBags records reveals that the suspect accessed an external storage device labeled as "LG Q7" under the `Internal storage/DCIM/Camera` directory.

![](../../../zimage/Pasted%20image%2020250813000957.png)

Q10: A Windows password hashes for an account are below. What is the user's password? `Anon:1001:aad3b435b51404eeaad3b435b51404ee:3DE1A36F6DDB8E036DFD75E8E20C4AF4:::`

Answer: `AFR1CA!`

Q11: What is the user "John Doe's" Windows login password?

Answer: `ctf2021`

- Location: 
	- `C:\\Windows\System32\SYSTEM` to decrypt hashes on SAM on Windows.
	- `C:\\Windows\System32\SAM` to extract hashes from Windows.

![](../../../zimage/Pasted%20image%2020250813160208.png)

- Mimikatz:
```
lsadump::sam /system:"C:\Users\DELL\Downloads\66-Africanfalls\SYSTEM" /sam:"C:\Users\DELL\Downloads\66-Africanfalls\SAM"
```

![](../../../zimage/Pasted%20image%2020250813162240.png)

---
