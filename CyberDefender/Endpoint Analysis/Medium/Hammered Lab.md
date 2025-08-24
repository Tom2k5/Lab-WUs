- Tags: #linux #grep #log-analysis #apache-log #auth-log #linux-auth-log #kern-log #term-log #daemon-log
## Scenario

> This challenge takes you into virtual systems and confusing log data. In this challenge, as a SOC Analyst figure out what happened to this webserver honeypot using the logs from a possibly compromised server.

Thanks, [th3c0rt3x](https://cyberdefenders.org/accounts/profile/th3c0rt3x) for reviewing the challenge.

## Questions & Answers

Q1: Which service did the attackers use to gain access to the system?

Answer: ssh

- auth.log

Q2: What is the operating system version of the targeted system?

Answer: 4.2.4-1ubuntu3

- kern.log

![](../../../zimage/Pasted%20image%2020250817084819.png)

Q3: What is the name of the compromised account?

Answer: root

```
cat auth.log | grep -E "Failed password" | grep -oP '(?<=Failed password for )(user )?\S+' | sort | uniq -c
```

![](../../../zimage/Pasted%20image%2020250817111443.png)

Q4: How many attackers, represented by unique IP addresses, were able to successfully access the system after initial failed attempts?

Answer: 6

![](../../../zimage/Pasted%20image%2020250817095944.png)

```
cat auth.log | grep -E "Failed password for root" | grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b" | sort | uniq > failed_ip.txt

cat auth.log | grep -E "Accepted password for root" | grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b" | sort > success_ip.txt
```

```
comm -12 failed_ip.txt success_ip.txt | sort | uniq
```

![](../../../zimage/Pasted%20image%2020250817102307.png)

```
cat auth.log | grep -E "Failed password for root" | grep -oE "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b" | sort | uniq -c
```

![](../../../zimage/Pasted%20image%2020250817102325.png)

- With the high number of failed attempts, we can filter the needed ip addresses of attacker. Other addresses are perhaps legitimate.

```
121.11.66.70
122.226.202.12
219.150.161.20
222.169.224.197
222.66.204.246
61.168.227.12
```

Q5: Which attacker's IP address successfully logged into the system the most number of times?

Answer: 219.150.161.20

- Attacker's IP:
```
121.11.66.70
122.226.202.12
219.150.161.20
222.169.224.197
222.66.204.246
61.168.227.12
```

- Filter ip addresses that successfully logged into the system the most number of times, then correlate with ip above.

![](../../../zimage/Pasted%20image%2020250817122241.png)

Q6: How many requests were sent to the Apache Server?

Answer: 365

```
cat www-access.log | wc -l
```

Q7: How many rules have been added to the firewall?

Answer: 6

```
cat auth.log | grep -E "iptables"
```

![](../../../zimage/Pasted%20image%2020250817130330.png)


Q8: One of the downloaded files on the target system is a scanning tool. What is the name of the tool?

Answer: nmap

- `/var/log/apt/term.log`

![](../../../zimage/Pasted%20image%2020250817133758.png)

Q9: When was the last login from the attacker with IP 219.150.161.20? Format: MM/DD/YYYY HH:MM:SS AM 04/19/2010 05:56:05 AM

Answer: 2010-04-19 05:56

```
cat auth.log | grep -E "Accepted password" | grep "219.150.161.20"
```

![](../../../zimage/Pasted%20image%2020250817140006.png)

Q10: The database showed two warning messages. Please provide the most critical and potentially dangerous one.

Answer: mysql.user contains 2 root accounts without password!

- `/log/daemon.log`

![](../../../zimage/Pasted%20image%2020250817141651.png)

Q11: Multiple accounts were created on the target system. Which account was created on **April 26** at **04:43:15**?

Answer: wind3str0y

![](../../../zimage/Pasted%20image%2020250817141930.png)

Q12: Few attackers were using a proxy to run their scans. What is the corresponding user-agent used by this proxy?

Answer: pxyscand/2.1

```
"CONNECT 72.51.18.254:6677 HTTP/1.0" 301 - "-" "pxyscand/2.1"
```

![](../../../zimage/Pasted%20image%2020250817143124.png)

---
