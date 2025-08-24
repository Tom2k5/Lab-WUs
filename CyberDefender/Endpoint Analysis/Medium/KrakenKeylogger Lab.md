- Tags: #KrakenKeylogger #Windows-Notification-Artifacts #db-browser-for-sqlite #LECmd #Timeline-Explorer #Installed-Application-Artifacts #lnk-file-Artifacts 
## Scenario

> An employee at a large company was assigned a task with a two-day deadline. Realizing that he could not complete the task in that timeframe, he sought help from someone else. After one day, he received a notification from that person who informed him that he had managed to finish the assignment and sent it to the employee as a test. However, the person also sent a message to the employee stating that if he wanted the completed assignment, he would have to pay $160.  
  
> The helper's demand for payment revealed that he was a threat actor. The company's digital forensics team was called in to investigate and identify the attacker, determine the extent of the attack, and assess potential data breaches. The team must analyze the employee's computer and communication logs to prevent similar attacks in the future. 

Reference: [CyberDefenders | Blue Team Training Platform](https://cyberdefenders.org/walkthroughs/krakenkeylogger/)
## Examining Windows 10 Notification Artifacts

**Notification artifacts in Windows 10** can provide a wealth of information about the activities that have occurred on a device.

These notification artifacts reside in various system files and registry entries, providing insights into the behavior of both users and applications on the device.
- **Location**: `C:\Users\$username\AppData\Local\Microsoft\Windows\Notifications`
- **File System Analysis**: Focus on the `wpndatabase.db` (notifications database) file to extract and review notification contents.
=> The extracted data, often in XML format, contains details about the app notifications, including sender information, message content, and timestamps.
- **Registry Analysis**: Look for entries related to notification settings in the `NTUSER.DAT` registry hive under `Software\Microsoft\Windows\CurrentVersion\PushNotifications`.

## Investigating Installed Application Information on Disk

**Installed applications** can provide clues about the functionality available to a user or potential attacker, including communication tools, data processing applications, or even malicious software. 

**Key artifacts related to installed applications:**
- **AppRepository Database**: Contains records of applications installed from the Windows Store, located at `C:\ProgramData\Microsoft\Windows\AppRepository`.  
- **Registry Keys**: Store information about applications installed manually or through other means.  
    - `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`: Offers details on most installed applications, including installation paths and dates. Forensic analysts can review this key to understand which applications have been installed system-wide.  
    - `HKEY_CURRENT_USER\Software\Microsoft\Installer\Products`: Focuses on applications installed for the current user. This key is particularly useful for identifying software that might not be readily visible in system-wide scans.  
- **Event Logs**: Log the installation of applications, providing timestamps and other relevant details.  
    - **Event ID 11707** in the **Application log** signals a successful application installation. Analyzing entries with this ID can help reconstruct the installation timeline of critical software components.   
    - **Event ID 11724** indicates application removal. This can be useful for determining if and when security software or other critical applications were uninstalled, potentially as part of malicious activity.
## Malware Analysis of .lnk Files

LNK files, known as shortcuts, have become a sophisticated tool for cybercriminals. This lesson delves into the use of LNK files in malware dissemination, emphasizing the extraction of embedded PowerShell commands.

LNK files are not just shortcuts but complex structures consisting of several components:
- **SHELL_LINK_HEADER**: Contains essential information for the file, including flags indicating which structures are present.  
- **LINKTARGET_IDLIST**: Specifies the target of the link.  
- **LINKINFO**: Provides location information about the link target.  
- **STRING_DATA**: Contains path and interface information for the link target.  
- **EXTRA_DATA**: Holds additional information, like environment variable paths.

## Questions & Answers

Q1: What is the the web messaging app the employee used to talk to the attacker?

Answer: `Telegram`

Access:
```
C:\Users\DELL\Downloads\119-KrakenKeyLogger\temp_extract_dir\challenge\Users\OMEN\AppData\Local\Microsoft\Windows\Notifications\wpndatabase.db
```

![](../../../zimage/Pasted%20image%2020250730222810.png)

Q2: What is the password for the protected ZIP file sent by the attacker to the employee?

Answer: `@1122d`

![](../../../zimage/Pasted%20image%2020250730222830.png)

Q3: What domain did the attacker use to download the second stage of the malware?

Answer: `masherofmasters.cyou`

LECmd.exe - a tool is used to parse `.lnk` file.

```
.\LECmd.exe -f "C:\Users\DELL\Downloads\119-KrakenKeyLogger\temp_extract_dir\challenge\Users\OMEN\Downloads\project templet test\our project templet test\templet.lnk"
```

![](../../../zimage/Pasted%20image%2020250730204636.png)

- Deobfuscating script:
```
def decode_url(obf_str):
    reversed_str = obf_str[::-1]
    decoded = ""
    i = 0
    while i < len(reversed_str):
        try:
            pair = reversed_str[i:i+2]
            decoded += pair[::-1]
            i += 2
        except:
            decoded += reversed_str[i]
            i += 1
    return decoded
print(decode_url("aht1.sen/hi/coucys.erstmaofershma//s:tpht"))
```

```
https://masherofmasters.cyou/chin/se1.hta
```

Q4: What is the name of the command that the attacker injected using one of the installed LOLAPPS on the machine to achieve persistence?

Answer: `jlhgfjhdflghjhuhuh`

![](../../../zimage/Pasted%20image%2020250730213256.png)

![](../../../zimage/Pasted%20image%2020250730212501.png)

Reference: [LOLAPPS](https://lolapps-project.github.io/)

Q5: What is the complete path of the malicious file that the attacker used to achieve persistence?

Answer: `C:\Users\OMEN\AppData\Local\Temp\templet.lnk`

![](../../../zimage/Pasted%20image%2020250730212501.png)

Q6: What is the name of the application the attacker utilized for data exfiltration?

Answer: `AnyDesk`

![](../../../zimage/Pasted%20image%2020250730221230.png)

- Access:
```
"C:\Users\DELL\Downloads\119-KrakenKeyLogger\temp_extract_dir\challenge\Users\OMEN\AppData\Roaming\AnyDesk\ad.trace"
```

![](../../../zimage/Pasted%20image%2020250730220835.png)

Q7: What is the IP address of the attacker?

Answer: `77.232.122.31`

![](../../../zimage/Pasted%20image%2020250730220835.png)

---
