## Description

![](../../zimage/Pasted%20image%2020250918212129.png)

- Source Address : 118.194.247.28
- Destination Address : 172.16.20.12
- Destination Hostname : WebServer1000
- Request URL : `GET /?douj=3034%20AND%201%3D1%20UNION%20ALL%20SELECT%201%2CNULL%2C%27%3Cscript%3Ealert%28%22XSS%22%29%3C%2Fscript%3E%27%2Ctable_name%20FROM%20information_schema.tables%20WHERE%202%3E1--%2F%2A%2A%2F%3B%20EXEC%20xp_cmdshell%28%27cat%20..%2F..%2F..%2Fetc%2Fpasswd%27%29%23 HTTP/1.1 200 865`
- URL decode: `GET /?douj=3034 AND 1=1 UNION ALL SELECT 1,NULL,'<script>alert("XSS")</script>',table_name FROM information_schema.tables WHERE 2>1--/**/; EXEC xp_cmdshell('cat ../../../etc/passwd')# HTTP/1.1 200 865`


---
## Alert

- The **WebServer1000** received a GET request from the IP address `118.194.247.28`. The requested URL was flagged as detection of SQL Injection, and led to the triggering of an alert.
- **Connection:** Internet -> Companu network.

## Collect Data

- Hostname: WebServer1000 - `172.16.20.12` - port 80.
- Attacker: `118.194.247.28`

![](../../zimage/Pasted%20image%2020250918214335.png)

## Analysis

- On log management:

![](../../zimage/Pasted%20image%2020250918213934.png)

- Attacker use sqlmap (User-Agent) to conduct SQL injection, then get 200 response code from Mar, 07, 2024, 12:51 PM to Mar, 07, 2024, 12:53 PM.


