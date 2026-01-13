## Scenario

> An alert from the Intrusion Detection System (IDS) flagged suspicious lateral movement activity involving PsExec. This indicates potential unauthorized access and movement across the network. As a SOC Analyst, your task is to investigate the provided PCAP file to trace the attacker’s activities. Identify their entry point, the machines targeted, the extent of the breach, and any critical indicators that reveal their tactics and objectives within the compromised environment.

---
## Questions and Answers

Q1: To effectively trace the attacker's activities within our network, can you identify the IP address of the machine from which the attacker initially gained access?

- Go to conservations on Statistics

Q2: To fully understand the extent of the breach, can you determine the machine's hostname to which the attacker first pivoted?

Q3: Knowing the username of the account the attacker used for authentication will give us insights into the extent of the breach. What is the username utilized by the attacker for authentication?

Q4: After figuring out how the attacker moved within our network, we need to know what they did on the target machine. What's the name of the service executable the attacker set up on the target?

```
ip.addr==10.0.0.130
```

![](../../../zimage/Pasted%20image%2020250718203231.png)

Q5: We need to know how the attacker installed the service on the compromised machine to understand the attacker's lateral movement tactics. This can help identify other affected systems. Which network share was used by PsExec to install the service on the target machine?

![](../../../zimage/Pasted%20image%2020250718204313.png)

Q6: We must identify the network share used to communicate between the two machines. Which network share did PsExec use for communication?

![](../../../zimage/Pasted%20image%2020250718204449.png)

Q7: Now that we have a clearer picture of the attacker's activities on the compromised machine, it's important to identify any further lateral movement. What is the hostname of the second machine the attacker targeted to pivot within our network?

```
ntlmssp.challenge.target_name
```

![](../../../zimage/Pasted%20image%2020250718205021.png)

---
