## Scenario

On September 28, 2025, the SOC team detected suspicious network activity from an administrator's workstation, including connections to an unknown external IP address and unauthorized security tool modifications. The user reported opening what appeared to be a legitimate document received via email earlier that day, after which their security software was mysteriously disabled.

Initial triage reveals evidence of file creation in unusual locations and system configuration changes, suggesting a multi-stage attack with potential data exfiltration occurring hours after the initial compromise.

You have been provided with a disk triage of the compromised host. Your mission is to reconstruct the complete attack chain, identify all malicious components, and determine the full scope of the compromise.

---
## Timeline

#### Initial Access
- Nạn nhân truy cập `https://hotelx.rf.gd/` chứa malware - `invoice82962.js` từ Thunderbird mail.

```
https://hotelx.rf.gd/
```

![](../../../zimage/Pasted%20image%2020251211133405.png)

#### Execution
Malware javascript tạo powershell script tải các executable:
- `invoice82962.js` ->  `C:\Public\Scripts\*****.ps1` ->  `venumentrada.txt` + `runpe.txt`.
- `venumentrada.txt` biến đổi `runpe.txt` -> `swchost.exe`.

`swchost.exe` 
- Tạo `C:\Users\Administrator\AppData\Roaming\host\swchost.exe` nhằm mạo danh legitimate process -> Sử dụng thực thi payload.

#### Privileged Escalation
- Administrator bị dính phishing.

#### Defense Evasion
- `swchost.exe` set value cho registry ở dưới nhằm loại bỏ windows defender hoàn toàn.
- EventID 13:
```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection\DisableBehaviorMonitoring
DWORD (0x00000001)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection\DisableOnAccessProtection
DWORD (0x00000001)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Real-Time Protection\DisableScanOnRealtimeEnable
DWORD (0x00000001)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Spynet\DisableBlockAtFirstSeen
DWORD (0x00000001)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Spynet\SpynetReporting
DWORD (0x00000000)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Spynet\SubmitSamplesConsent
DWORD (0x00000002)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\MpEngine\MpEnablePus
DWORD (0x00000000)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\UX Configuration\Notification_Suppress
DWORD (0x00000001)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender Security Center\Notifications\DisableNotifications
DWORD (0x00000001)
```

```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKLM\SOFTWARE\Policies\Microsoft\Windows Defender Security Center\Notifications\DisableEnhancedNotifications
DWORD (0x00000001)
```

#### Command and Control
Event 3:
- `swchost.exe` kết nối C2 server - `3.122.239.15`.

#### Persistence
- Event 13:
```
C:\Users\Administrator\AppData\Roaming\host\swchost.exe
HKU\S-1-5-21-403280985-4081385913-4248903659-500\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce\svchostAS
"C:\Users\Public\Scripts\swchost.exe"
```
Attacker set value registry `RunOnce` nhằm persistence mỗi khi đăng nhập.

- Event 1: 
	- `swchost.exe` -> `wscript.exe KOoNLZeCGlnQ.vbs`: Duy trì sự hiện diện malware.
	
- `swchost.exe` dùng `RtlSetProcessIsCritical` Windows API function để đánh dấu là process quan trọng hệ thống nhằm phát cảnh báo nếu bị terminate.

#### Collection
- Event 1:
	- `swchost.exe` -> `Flfs6heTV2lb.exe` : executable collect toàn bộ directory hệ thống rồi zip lại thành `data.zip` phục vụ exfiltration.