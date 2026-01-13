```
EventCode=7
| where _time >= strptime("2025-09-10 09:54:24", "%Y-%m-%d %H:%M:%S")
| table _time, Image, ImageLoaded, Hashes
| sort _time
```

![](../../zimage/Pasted%20image%2020251213224008.png)

![](../../zimage/Pasted%20image%2020251216180957.png)

- Time: 2025-09-10 09:55:20 -> 2025-09-10 09:55:21
```
Image="*\\install.exe"
| table _time, EventCode, Image, ParentImage, ImageLoaded, 	TargetFilename, SourceIp, DestinationIp
| sort _time
```

- Event 11:

![](../../zimage/Pasted%20image%2020251216180925.png)

- Event 3:

![](../../zimage/Pasted%20image%2020251216181117.png)

- Time: 2025-09-10 09:57:08 -> 2025-09-10 09:57:12
- python.exe

![](../../zimage/Pasted%20image%2020251216181652.png)

```
(EventCode=11 OR EventCode=1 OR EventCode=15 OR EventCode=7) AND (Image!="*\\updater.exe" AND Image!="*\\msedge.exe" AND Image!="*\\svchost.exe")
| where _time >= strptime("2025-09-10 09:55:20", "%Y-%m-%d %H:%M:%S")
| search Channel="Microsoft-Windows-Sysmon/Operational"
| table  _time, EventCode, Image, ParentImage, CommandLine, ParentCommandLine, ImageLoaded, TargetFilename, SourceIp, DestinationIp, host
| sort  _time
```