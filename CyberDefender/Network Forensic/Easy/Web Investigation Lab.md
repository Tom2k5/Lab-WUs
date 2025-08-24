- Tags: #wireshark #tshark

---
## Scenario

> You are a cybersecurity analyst working in the Security Operations Center (SOC) of BookWorld, an expansive online bookstore renowned for its vast selection of literature. BookWorld prides itself on providing a seamless and secure shopping experience for book enthusiasts around the globe. Recently, you've been tasked with reinforcing the company's cybersecurity posture, monitoring network traffic, and ensuring that the digital environment remains safe from threats.  
Late one evening, an automated alert is triggered by an unusual spike in database queries and server resource usage, indicating potential malicious activity. This anomaly raises concerns about the integrity of BookWorld's customer data and internal systems, prompting an immediate and thorough investigation.  
As the lead analyst in this case, you are required to analyze the network traffic to uncover the nature of the suspicious activity. Your objectives include identifying the attack vector, assessing the scope of any potential data breach, and determining if the attacker gained further access to BookWorld's internal systems.

---
## Questions & Answers

Q1: By knowing the attacker's IP, we can analyze all logs and actions related to that IP and determine the extent of the attack, the duration of the attack, and the techniques used. Can you provide the attacker's IP?

Answer: 111.224.250.131

- Firstly, on the Conversations, `111[.]224[.]250[.]131` is suspicious because of the enormous amount of packets.

![](../../../zimage/Pasted%20image%2020250721100402.png)

- Scrutinize the ip address:

```
ip.addr==111.224.250.131
```

![](../../../zimage/Pasted%20image%2020250721100349.png)

-> User-Agent: SQLmap.

Q2: If the geographical origin of an IP address is known to be from a region that has no business or expected traffic with our network, this can be an indicator of a targeted attack. Can you determine the origin city of the attacker?

Answer: Shijiazhuang

![](../../../zimage/Pasted%20image%2020250721101044.png)

Q3: Identifying the exploited script allows security teams to understand exactly which vulnerability was used in the attack. This knowledge is critical for finding the appropriate patch or workaround to close the security gap and prevent future exploitation. Can you provide the vulnerable PHP script name?

Answer: search.php

![](../../../zimage/Pasted%20image%2020250721112130.png)

Q4: Establishing the timeline of an attack, starting from the initial exploitation attempt, what is the complete request URI of the first SQLi attempt by the attacker?

Answer: /search.php?search=book and 1=1; -- -

![](../../../zimage/Pasted%20image%2020250721115150.png)

Q5: Can you provide the complete request URI that was used to read the web server's available databases?

Answer: `/search.php?search=book' UNION ALL SELECT NULL,CONCAT(0x7178766271,JSON_ARRAYAGG(CONCAT_WS(0x7a76676a636b,schema_name)),0x7176706a71) FROM INFORMATION_SCHEMA.SCHEMATA-- -`

```
http.user-agent
```

![](../../../zimage/Pasted%20image%2020250721164348.png)

```
tshark -r WebInvestigation.pcap -Y 'http.request' -T fields -e http.request.uri | grep "/search.php?" > url.txt
```

```
while IFS= read -r line; do
  python3 -c "import urllib.parse; print(urllib.parse.unquote('''$line'''))"
done < url.txt | > decodeUrl.txt
```

![](../../../zimage/Pasted%20image%2020250721164549.png)

- INFORMATION_SCHEMA.SCHEMATA table contains a lot of things about database, such as name of databases,...

Q6: Assessing the impact of the breach and data access is crucial, including the potential harm to the organization's reputation. What's the table name containing the website users data?

Answer: customers
 
![](../../../zimage/Pasted%20image%2020250721164817.png)

Q7: The website directories hidden from the public could serve as an unauthorized access point or contain sensitive functionalities not intended for public access. Can you provide the name of the directory discovered by the attacker?

Answer: /admin/

```
tshark -r WebInvestigation.pcap -Y 'http.request' -T fields -e http.request.uri
```

![](../../../zimage/Pasted%20image%2020250721165251.png)

Q8: Knowing which credentials were used allows us to determine the extent of account compromise. What are the credentials used by the attacker for logging in?

Answer: admin:admin123!

- To logging in -> Have to access `login.php`

![](../../../zimage/Pasted%20image%2020250721165251.png)

- Attackers seem to bruteforce `login.php`, then login admin account successfully.

![](../../../zimage/Pasted%20image%2020250721192626.png)

![](../../../zimage/Pasted%20image%2020250721192329.png)


Q9: We need to determine if the attacker gained further access or control of our web server. What's the name of the malicious script uploaded by the attacker?

Answer: NVri2vhp.php

- When upload something -> use POST method.
- Attackers mean to post reverse shell on `index.php` to connect back, then upload malicious script.

![](../../../zimage/Pasted%20image%2020250721192800.png)

