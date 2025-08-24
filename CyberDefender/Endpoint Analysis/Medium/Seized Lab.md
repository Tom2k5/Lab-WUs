- Tags: #volatility-linux #rootkit #volatilityv2-profile

Using Volatility to investigate a Linux compromise, uncovering attacker techniques like persistence, rootkits, and network backdoors, while reinforcing skills in threat hunting and incident response.
## Scenario

> Using Volatility, utilize your memory analysis skills as a security blue team analyst to investigate the provided Linux memory snapshots and figure out attack details.

> **Instructions:** Use the [latest version of Volatility](https://github.com/volatilityfoundation/volatility), place the attached Volatility profile "**Centos7.3.10.1062.zip**" in the following path: _volatility/volatility/plugins/overlays/linux_.

## Questions & Answers
Q1: What is the CentOS version installed on the machine?

Answer: `7.7.1908`

![](../../../zimage/Pasted%20image%2020250801222624.png)

Q2: There is a command containing a strange message in the bash history. Will you be able to read it?

Answer: `shkCTF{l3ts_st4rt_th3_1nv3st_75cc55476f3dfe1629ac60}`

```
PS D:\Tools\volatility> python vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_bash
```

- `linux_bash`: Show command history.

![](../../../zimage/Pasted%20image%2020250802105854.png)

Q3: What is the PID of the suspicious process?

Answer: `2854`

```
PS D:\Tools\volatility> python vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_pstree
```

![](../../../zimage/Pasted%20image%2020250802113918.png)

Q4: The attacker downloaded a backdoor to gain persistence. What is the hidden message in this backdoor?

Answer: `shkCTF{th4t_w4s_4_dumb_b4ckd00r_86033c19e3f39315c00dca}`

![](../../../zimage/Pasted%20image%2020250802105854.png)

![](../../../zimage/Pasted%20image%2020250802125515.png)

![](../../../zimage/Pasted%20image%2020250802202633.png)

=> Bind shell as attacker meant to establish a binding server on compromised machine.

Q5: What are the attacker's IP address and the local port on the targeted machine?

Answer: `192.168.49.1:12345`

```
python vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_netstat -p 2854
```

![](../../../zimage/Pasted%20image%2020250802123901.png)

Q6: What is the first command that the attacker executed?

Answer: `python -c import pty; pty.spawn("/bin/bash")`

```
python vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_psaux
```

![](../../../zimage/Pasted%20image%2020250802125115.png)

After gaining bind shell, attacker connected to compromised machine, then upgraded the shell to a fully interactive one.

Q7: After changing the user password, we found that the attacker still has access. Can you find out how?

Answer: `shkCTF{rc.l0c4l_1s_funny_be2472cfaeed467ec9cab5b5a38e5fa0}`

One of the most concerning aspects of a security breach is an attacker’s ability to maintain access even after initial remediation efforts, such as changing the user password. This persistence suggests that the attacker has either created a new privileged account, modified authentication mechanisms, or installed a backdoor allowing continued access. In Linux environments, SSH key-based authentication is a common method attackers use to establish persistence. By adding their own public key to the victim’s `~/.ssh/authorized_keys` file, they can bypass password authentication and gain access at any time. To investigate this persistence mechanism, we begin by analyzing the attacker’s activities based on their process execution history. From previous forensic findings, we identified that the attacker used Vim at some point, suggesting file modifications.

![](../../../zimage/Pasted%20image%2020250802125115.png)

```
python vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_dump_map -p 3196
```

![](../../../zimage/Pasted%20image%2020250802210600.png)

![](../../../zimage/Pasted%20image%2020250802135859.png)

Q8: What is the name of the rootkit that the attacker used?

Answer: `sysemptyrect`

Rootkits are among the most stealthy forms of malware, designed to operate at the kernel level to provide attackers with deep system control while evading detection. These malicious programs manipulate core operating system components, often by hooking system calls, which allows them to intercept and modify requests made by applications to the kernel. By altering how system functions execute, rootkits can hide processes, files, network connections, and even their own presence from security tools, making them extremely difficult to detect using conventional antivirus software. 

One of the primary techniques used by rootkits to achieve stealth is `syscall hooking`, which involves modifying the system call table to redirect legitimate functions to malicious ones. System calls (syscalls) act as intermediaries between user-space applications and the kernel, handling tasks such as file access, network operations, and process management. If a rootkit replaces an entry in the syscall table, it can manipulate these interactions—allowing it to hide processes, intercept authentication mechanisms, or even install additional payloads without triggering security alerts.

To detect any syscall hooks, we use Volatility’s **`linux_check_syscall`** plugin, which analyzes the system call table and highlights any inconsistencies.

```
PS D:\Tools\volatility> python vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_check_syscall | Select-String -Pattern "HOOKED"
```

![](../../../zimage/Pasted%20image%2020250802144615.png)

The output reveals a hooked system call at address `0xffffffffc0a12470`, labeled `sysemptyrect/syscall_callback`. This result indicates that a kernel function has been modified to redirect execution through a callback function.

```ad-note
Volatility points that this address is hesitating between 2 system calls. One of them is hooked, being replaced.
```

Q9: The rootkit uses crc65 encryption. What is the key?

Answer: `1337tibbartibbar`

Rootkits often employ encryption to protect their communication channels, obfuscate their code, and conceal critical information from forensic analysis. One of the common methods used for this purpose is Cyclic Redundancy Check (CRC)-based encryption, a lightweight algorithm primarily used for integrity checks but sometimes adapted for obfuscation in malware development. In this case, the rootkit utilizes `crc65` encryption, an uncommon but custom implementation of a CRC-based obfuscation method designed to encode sensitive strings such as backdoor credentials, hidden process names, or network traffic.

```
PS D:\Tools\volatility> python .\vol.py -f "C:\Users\DELL\Downloads\92-Seized\temp_extract_dir\dump.mem" --profile=LinuxCentos7_3_10_1062x64 linux_lsmod -P
```

- `linux_lsmod` plugin with the `-P` flag lists all loaded kernel modules along with their parameters, allowing us to examine hidden values passed during module initialization.

Kernel modules can accept parameters that control their behavior, and in the case of rootkits, these parameters may include encryption keys, obfuscation settings, or command-and-control (C2) addresses.

![](../../../zimage/Pasted%20image%2020250802152722.png)

---
