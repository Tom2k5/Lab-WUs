- Tags: #volatility-linux  #wireshark #linux 
## Scenario

> Everyone has heard of targeted attacks. Detecting these can be challenging, responding to these can be even more challenging. This scenario will test your network and host-based analysis skills as a soc analyst to figure out the who, what, where, when, and how of this incident. There is sure to be something for all skill levels and the only thing you need to solve the challenge is some l337 S4uc3!

## SMPP
- SMPP (Short Message Peer-to-Peer) = giao thức chuẩn để gửi/nhận SMS qua nhà mạng.
- `Bind_receiver` trong SMPP là **thủ tục đăng ký** để client (ESME) báo cho SMSC (server) biết rằng nó chỉ muốn **nhận tin nhắn** (không gửi).  
	- `Bind_transmitter`: chỉ để gửi tin.
	- `Bind_receiver`: chỉ để nhận tin.
	- `Bind_transceiver`: vừa gửi vừa nhận.
- **System ID** chính là một dạng **username/identifier** mà phía client (ESME – External Short Message Entity) cung cấp khi muốn kết nối tới SMSC.

![](../../../zimage/Pasted%20image%2020250824155553.png)

- Client đang đóng vai trò làm kênh C&C server, với `SystemID: tdapi_sys_config_sysinfo` là một lệnh từ Metasploit.

![](../../../zimage/Pasted%20image%2020250824160007.png)

## Questions & Answers

**Q1: PCAP: Development.wse.local is a critical asset for the Wayne and Stark Enterprises, where the company stores new top-secret designs on weapons. Jon Smith has access to the website and we believe it may have been compromised, according to the IDS alert we received earlier today. First, determine the Public IP Address of the webserver?**

Answer: `74.204.41.73`

```
http
```

![](../../../zimage/Pasted%20image%2020250819151934.png)

- Private ipv4 of Web Server: 172.16.0.108.
- To find the public ip server, leverage `Host` field.

![](../../../zimage/Pasted%20image%2020250819151820.png)

**Q2: PCAP: Alright, now we need you to determine a starting point for the timeline that will be useful in mapping out the incident. Please determine the arrival time of frame 1 in the "GrrCON.pcapng" evidence file.**

Answer: `22:51:07 UTC`

![](../../../zimage/Pasted%20image%2020250819153954.png)

**Q3: PCAP: What version number of PHP is the development.wse.local server running?**

Answer: `5.3.2`

![](../../../zimage/Pasted%20image%2020250819155303.png)

- `X-Powered-By` là một **HTTP response header**, cho biết **công nghệ hoặc framework** mà web server đang dùng để xử lý request.

**Q4: PCAP: What version number of Apache is the development.wse.local web server using?**

Answer: `2.2.14`

![](../../../zimage/Pasted%20image%2020250819155303.png)

**Q5: IR: What is the common name of the malware reported by the IDS alert provided?**

Answer: `zeus`

![](../../../zimage/IR-Alert.png)

**Q6: PCAP: Please identify the Gateway IP address of the LAN because the infrastructure team reported a potential problem with the IDS server that could have corrupted the PCAP**

Answer: `172.16.0.1`

![](../../../zimage/Pasted%20image%2020250819161338.png)

![](../../../zimage/Pasted%20image%2020250819161322.png)

Q7: IR: According to the IDS alert, the Zeus bot attempted to ping an external website to verify connectivity. What was the IP address of the website pinged?

Answer: `74.125.225.112`

![](../../../zimage/IR-Alert%201.png)

**Q8: PCAP: It’s critical to the infrastructure team to identify the Zeus Bot CNC server IP address so they can block communication in the firewall as soon as possible. Please provide the IP address?**

Answer: `88.198.6.20`

- Compromised worksation: 172.16.0.109
- I have checked each ipv4 associated with 172.16.0.109

![](../../../zimage/Pasted%20image%2020250819162734.png)

```
ip.src==172.16.0.109 and ip.addr==88.198.6.20
```

![](../../../zimage/Pasted%20image%2020250819162905.png)

Compromised machine tried to download file `jpg.exe`  => Confirm C2 server.

**Q9: PCAP: The infrastructure team also requests that you identify the filename of the “.bin” configuration file that the Zeus bot downloaded right after the infection. Please provide the file name?**

Answer: `cf.bin`

![](../../../zimage/Pasted%20image%2020250819163301.png)

**Q10: PCAP: No other users accessed the development.wse.local WordPress site during the timeline of the incident and the reports indicate that an account successfully logged in from the external interface. Please provide the password they used to log in to the WordPress page around 6:59 PM EST?**

Answer: `wM812ugu`

```
ip.addr==172.16.0.108 and http
```

```
tcp.stream eq 159
```

![](../../../zimage/Pasted%20image%2020250819164607.png)

**Q11: PCAP: After reporting that the WordPress page was indeed accessed from an external connection, your boss comes to you in a rage over the potential loss of confidential top-secret documents. He calms down enough to admit that the design's page has a separate access code outside to ensure the security of their information. Before storming off he provided the password to the designs page “1qBeJ2Az” and told you to find a timestamp of the access time or you will be fired. Please provide the time of the accessed Designs page?**

Answer: `23:04:04 UTC`

```
ip.addr==172.16.0.108 and http
```

![](../../../zimage/Pasted%20image%2020250819165251.png)

**Q12: PCAP: What is the source port number in the shellcode exploit? Dest Port was 31708 IDS Signature GPL SHELLCODE x86 inc ebx NOOP**

Answer: `39709`

```
udp.dstport==31708
```

![](../../../zimage/Pasted%20image%2020250819165918.png)

**Q13: PCAP: What was the Linux kernel version returned from the meterpreter sysinfo command run by the attacker?**

Answer: `2.6.32-38-server`

```
frame contains "sysinfo"
```

![](../../../zimage/Pasted%20image%2020250819170808.png)

![](../../../zimage/Pasted%20image%2020250819170724.png)

**Q14: PCAP: What is the value of the token passed in frame 3897?**

Answer: `b7aad621db97d56771d6316a6d0b71e9`

```
frame.number==3897
```

![](../../../zimage/Pasted%20image%2020250819191126.png)

**Q15: PCAP: What was the tool that was used to download a compressed file from the webserver?**

Answer: `wget`

```
ip.addr==172.16.0.108 and http
```

![](../../../zimage/Pasted%20image%2020250819192019.png)

**Q16: PCAP: What is the download file name the user launched the Zeus bot?**

Answer: `bt.exe`

```
ip.addr==88.198.6.20
```

![](../../../zimage/Pasted%20image%2020250819203035.png)

![](../../../zimage/Pasted%20image%2020250819203016.png)

**Q17: Memory: What is the full file path of the system shell spawned through the attacker's meterpreter session?**

Answer: `/bin/sh`

```
python vol.py -f "C:\Users\DELL\Downloads\83-grrcon2013\temp_extract_dir\webserver.vmss" --profile=LinuxLinuxDFIRwebsvrx64x64 linux_psaux
```

![](../../../zimage/Pasted%20image%2020250819225104.png)

```
sh -c /bin/sh
```
- Attack used Metasploit to spawn a shell.

**Q18: Memory: What is the Parent Process ID of the two 'sh' sessions?**

Answer: 1042

```
python vol.py -f "C:\Users\DELL\Downloads\83-grrcon2013\temp_extract_dir\webserver.vmss" --profile=LinuxLinuxDFIRwebsvrx64x64 linux_pstree
```

![](../../../zimage/Pasted%20image%2020250819225848.png)

**Q19: Memory: What is the latency_record_count for PID 1274?**

Answer: `0`

Volatility's `linux_volshell` plugin to directly examine the `task_struct` data structure in memory. The task_struct is the kernel's primary data structure for managing processes in Linux and contains all the information about a process, including its state, scheduling parameters, open files, and various counters including the `latency_record_count` we're looking for.

Looking at the process listing output, we can see that PID 1274 corresponds to an "sh" process running with user ID 33 (www-data), confirming this is one of the attacker's shell sessions. The plugin output shows that the physical memory offset for this process structure is 0xffff880006dd8000.

![](../../../zimage/Pasted%20image%2020250819233538.png)

```
python vol.py -f "C:\Users\DELL\Downloads\83-grrcon2013\temp_extract_dir\webserver.vmss" --profile=LinuxLinuxDFIRwebsvrx64x64 linux_volshell
```

```
>>> dt("task_struct",0xffff880006dd8000)
```

The `_latency_record_count_` is a Linux kernel metric that tracks how many times a process has experienced scheduling latency beyond a certain threshold. This counter is part of the kernel's performance monitoring subsystem and helps system administrators identify processes that might be experiencing scheduling delays due to high system load, resource contention, or other factors affecting system performance.

![](../../../zimage/Pasted%20image%2020250819233812.png)

![](../../../zimage/Pasted%20image%2020250824202013.png)

Q20: Memory: For the PID 1274, what is the first mapped file path?

Answer: `/bin/dash`

`Dash` would provide the attacker with a command-line interface to execute commands on the system, navigate the file system, and potentially download additional tools like the Zeus bot executable we identified earlier.

```
python vol.py -f "C:\Users\DELL\Downloads\83-grrcon2013\temp_extract_dir\webserver.vmss" --profile=LinuxLinuxDFIRwebsvrx64x64 linux_proc_maps -p 1274
```

![](../../../zimage/Pasted%20image%2020250819234219.png)

Q21: Memory:What is the md5hash of the receive.1105.3 file out of the per-process packet queue?

Answer: `184C8748CFCFE8C0E24D7D80CAC6E9BD` 

This plugin extracts the contents of per-process network packet queues from the memory dump, allowing us to examine the actual network data that processes were sending or receiving when the memory was captured. This can reveal sensitive information being exfiltrated, command and control communications, or other malicious network activity.

```
python vol.py -f "C:\Users\DELL\Downloads\83-grrcon2013\temp_extract_dir\webserver.vmss" --profile=LinuxLinuxDFIRwebsvrx64x64 linux_pkt_queues -D "C:\Users\DELL\Downloads\83-grrcon2013\temp_extract_dir\Ubuntu10-4"
```

![](../../../zimage/Pasted%20image%2020250820001343.png)

---
