- Tags: #wireshark #smb #NTLM-Authentication #RPC #Named-Pipes
## Scenario

> In September 2020, your SOC detected suspicious activity from a user device, flagged by unusual SMB protocol usage. Initial analysis indicates a possible compromise of a privileged account and remote access tool usage by an attacker.

> Your task is to examine network traffic in the provided PCAP files to identify key indicators of compromise (IOCs) and gain insights into the attacker’s methods, persistence tactics, and goals. Construct a timeline to better understand the progression of the attack by addressing the following questions.

## SMB and NTLM Authentication

**SMB session setup associated with NTLM authentication:**

![](../../../zimage/Pasted%20image%2020250823091646.png)

- (1): Client wants to access resources on SMB server, it starts SMB session.
- (2): Server responds to client with SMB version, the information about encryption and security features such as authentication methods (NTLM, Kerberos).
- (3): After pre-connection (Request/Response), client will choose the authentication method mentioned by (2).
	- **NTLM Authentication:** The server will challenge the client with a nonce value, and the client must respond with NTLM Repsonse.
	- **Kerberos:** The client requests a ticket from a Key Distribution Center (KDC), which verifies the client’s identity and issues a ticket to present to the SMB server.
- (4) **Negotiate Message:** The client sends a message to the server indicating its capabilities, including the SMB version and NTLM version it supports.
- (5) **Challenge Message:** The server responds with a challenge message, which includes a random value (Server Challenge called nonce) and expects the client to prove its identity by encrypting this challenge.

![](../../../zimage/Pasted%20image%2020250823101236.png)

- (6) **Authenticate Message:** The client responds by encrypting the challenge using a hash of its password, typically found in the `NTLMSSP_AUTH` in the Wireshark capture. This message contains the username and other session details.
	- NTLM Response = Encrypt(ServerChallenge, NT hash-derived keys) - NT hash encrypts Server Challenge.
	- Server will decrypt with NT hash from SAM, then compare NTLM Challenge.

![](../../../zimage/Pasted%20image%2020250823102149.png)

- **Validation:** The server compares the client’s response with its own expected result. If they match, the client is authenticated and gains access to the requested resource. If not, access is denied.

**SMB session setup associated with NTLM authentication on wireshark:**

![](../../../zimage/Pasted%20image%2020250823092912.png)

---
## Log Handling - RPC 

RPC allows remote services to manage system functions like log handling, file access, and other critical operations. Each RPC function is identified by an operation number (opnum), which specifies the requested action.

**Event Log Clearing via RPC** Clearing event logs is a common tactic used by attackers to evade detection by erasing records of their malicious actions. In RPC, the command for clearing event logs has an operation number of 0 (opnum == 0). An attacker attempting to clear the logs triggers this RPC call, leaving behind a traceable packet in network traffic.

**Key RPC Operations for Analysis**:

- **Opnum 0 - ClearEventLog**: Most significant for investigations, as this action indicates an attempt to erase event logs. By identifying the timestamp of this call, we can mark when the attacker tried to cover their tracks.
- **Opnum 7 - ReadEventLog**: Useful for checking if the attacker accessed logs before clearing them. Attackers may review logs to verify if their actions were recorded.
- **Opnum 1 - BackupEventLog**: Relevant if there’s an attempt to back up logs, possibly indicating that the attacker wanted to review or manipulate logs offline.
- **Opnum 4 and 5 - GetNumberOfEventLogRecords and GetOldestEventLogRecord**: Important for detecting reconnaissance activity, where attackers may be assessing the logs’ size and content before further actions.

---
## Named Pipes

**Named Pipes** are a method of inter-process communication (IPC) that allows different processes (programs or services) on the same machine, or across a network, to communicate with each other in a secure, structured way. They act as "virtual" files that one process can write to and another process can read from, enabling data exchange between the two.

In Windows, named pipes are often used for communication between applications, services, and system components. Each named pipe has a specific path or name, usually formatted like `\\.\PIPE\name`, where `name` represents the specific function or service it provides access to. This name is unique, which is why they're called "named" pipes.

```ad-note
`Named Pipes` are usually used by `SMB`.
```

Here’s a list of commonly used named pipes in Windows environments, which attackers frequently exploit for various malicious purposes:

1. **\PIPE\svcctl** - **Service Control Manager (SCM)**
    - Manages system services remotely, allowing control over starting, stopping, and configuring services. Attackers may use this to manipulate services for persistence or remote command execution.
2. **\PIPE\samr** - **Security Account Manager (SAM)**
    - Provides access to the SAM database, which stores user credentials. Often used by attackers to enumerate accounts or retrieve password hashes.
3. **\PIPE\netlogon** - **Netlogon Service**
    - Used for authentication and domain trust operations. Attackers can exploit it to perform pass-the-hash attacks or gain unauthorized domain access.
4. **\PIPE\lsarpc** - **Local Security Authority Remote Procedure Call (LSARPC)**
    - Grants access to security policies and account privileges. Attackers might use this pipe to gather information on security configurations and user privileges.
5. **\PIPE\atsvc** - **AT Service / Task Scheduler**
    - Facilitates remote task scheduling, often abused by attackers to execute commands on a remote system at specified times. Commonly used for persistence, lateral movement, and privilege escalation.
6. **\PIPE\eventlog** - **Event Log Service**
    - Manages event logging. Attackers may interact with this to clear or manipulate event logs to hide their tracks after malicious actions.
7. **\PIPE\spoolss** - **Print Spooler Service**
    - Manages print jobs. Historically vulnerable (e.g., PrintNightmare), making it a target for remote code execution and lateral movement.
8. **\PIPE\wmi** - **Windows Management Instrumentation (WMI)**
    - Provides an interface for querying and managing system configurations. Attackers use WMI for remote system management, often for enumeration or remote command execution.
9. **\PIPE\browser** - **Browser Service**
    - Supports network browsing and domain controller location services. Attackers may use it to identify network hosts and domains.
10. **\PIPE\msrpc** - **Microsoft RPC Endpoint Mapper**
    - Acts as a gateway for RPC-based services. The pipe provides access to various RPC services, making it a high-value target for attackers to gain access to multiple functions.

To find named pipes that were used we can filter with packets that contains `\PIPE\` so we can use the filter:

```
frame contains 5c:00:50:00:49:00:50:00:45
```

The sequence `5c:00:50:00:49:00:50:00:45` is the **hexadecimal representation of the Unicode string `\PIPE`**. Here’s a breakdown of what each pair of hexadecimal values represents:

- **5c:00**: The Unicode encoding for the character `\` (backslash).
- **50:00**: The Unicode encoding for the character `P`.
- **49:00**: The Unicode encoding for the character `I`.
- **50:00**: The Unicode encoding for the character `P`.
- **45:00**: The Unicode encoding for the character `E`.

In Unicode encoding, each character is represented by two bytes (also called 16-bit encoding). Here:

- The first byte represents the ASCII code of the character itself (for example, `5c` for `\`).
- The second byte, `00`, is a null byte added to each character to fit the Unicode 16-bit format.

So `5c:00:50:00:49:00:50:00:45` effectively spells out `\PIPE` in Unicode. This is commonly seen in protocols like SMB and RPC on Windows, where strings are often represented in Unicode with null bytes interleaved between characters.

 **Result:**

![|1797x77](https://cyberdefenders.org/media/uploads/2024/10/30/image-20241030162530-2.png)

The screenshot shows packets in Wireshark with the protocol labeled as **ISystemActivator**, containing `RemoteCreateInstance response` messages. This appears to be part of a `DCOM (Distributed Component Object Model)` operation in Windows, where `ISystemActivator` is a specific interface related to DCOM activation.

`ISystemActivator` is an `interface within DCOM` used by applications to remotely instantiate or activate objects on a different computer over the network. DCOM allows applications to request and execute services on a remote machine as if they were running locally. The `RemoteCreateInstance` function essentially initiates an object on a remote system, commonly used for actions like starting a service, creating a new instance of a process, or executing commands on remote systems.

- DCOM, SMB, and RPC protocols are interrelated, especially in Windows environments where services may use named pipes for inter-process communication.
- **Named pipes** such as `\PIPE\svcctl` (Service Control Manager) or `\PIPE\atsvc` (Task Scheduler) might be triggered or indirectly involved if the remotely created instance involves service management or task scheduling.
- For example, if an attacker uses DCOM and `ISystemActivator` to start a service remotely, the service itself might communicate over a named pipe like `\PIPE\svcctl`.

**The relation of Named Pipe + DCE/RPC:** 
```
TCP/445 → SMB → DCOM -> Named Pipe (\pipe\samr) → DCE/RPC → services
```

## Questions & Answers

Q1: The attacker’s activity showed extensive SMB protocol usage, indicating a potential pattern of significant data transfer or file access. What is the total number of bytes of the SMB protocol?

Answer: 4406

![](../../../zimage/Pasted%20image%2020250822221246.png)

![](../../../zimage/Pasted%20image%2020250822221337.png)

Q2: Authentication through SMB was a critical step in gaining access to the targeted system. Identifying the username used for this authentication will help determine if a privileged account was compromised.  
Which username was utilized for authentication via SMB?

Answer: Administrator

```
ntlmssp.auth.username
```

![](../../../zimage/Pasted%20image%2020250822205246.png)

Q3: During the attack, the adversary accessed certain files. Identifying which files were accessed can reveal the attacker's intent.  
What is the name of the file that was opened by the attacker?

Answer: eventlog

```
smb.file
```

![](../../../zimage/Pasted%20image%2020250822205630.png)

Q4: Clearing event logs is a common tactic to hide malicious actions and evade detection. Pinpointing the timestamp of this action is essential for building a timeline of the attacker’s behavior.  
What is the timestamp of the attempt to clear the event log? (24-hour UTC format)

Answer: 2020-09-23 16:50:16

```
dcerpc.opnum==0
```

![](../../../zimage/Pasted%20image%2020250822210440.png)

Q5: The attacker used "named pipes" for communication, suggesting they may have utilized Remote Procedure Calls (RPC) for lateral movement across the network. RPC allows one program to request services from another remotely, which could grant the attacker unauthorized access or control.  
What is the name of the service that communicated using this named pipe?

Answer: atsvc

```
frame contains 5c:00:50:00:49:00:50:00:45
```

![](../../../zimage/Pasted%20image%2020250822211232.png)

Q6: Measuring the duration of suspicious communication can reveal how long the attacker maintained unauthorized access, providing insights into the scope and persistence of the attack.  
What was the duration of communication between the identified addresses 172.16.66.1 and 172.16.66.36?

Answer: 11.7247

```
ip.addr == 172.16.66.1 && ip.addr == 172.16.66.36
```

![](../../../zimage/Pasted%20image%2020250822211548.png)

![](../../../zimage/Pasted%20image%2020250822211517.png)

Q7: The attacker used a non-standard username to set up requests, indicating an attempt to maintain covert access. Identifying this username is essential for understanding how persistence was established.  
Which username was used to set up these potentially suspicious requests?

Answer: backdoor

```
ntlmssp.auth.username
```

![](../../../zimage/Pasted%20image%2020250911082536.png)

Q8: The attacker leveraged a specific executable file to execute processes remotely on the compromised system. Recognizing this file name can assist in pinpointing the tools used in the attack.  
What is the name of the executable file utilized to execute processes remotely?

```
smb2.filename contains ".exe"
```

![](../../../zimage/Pasted%20image%2020250911082737.png)

Answer: PSEXESVC.exe