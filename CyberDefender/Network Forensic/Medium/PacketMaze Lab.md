- Tags: #wireshark #MAC-lookup
## Scenario

> A company's internal server has been flagged for unusual network activity, with multiple outbound connections to an unknown external IP. Initial analysis suggests possible data exfiltration. Investigate the provided network logs to determine the source and method of compromise.

## Questions & Answers

Q1: What is the FTP password?

Answer: `AfricaCTF2021`

![](../../../zimage/Pasted%20image%2020250731105133.png)

```
ip.addr==192.168.1.20
```

![](../../../zimage/Pasted%20image%2020250731105840.png)

![](../../../zimage/Pasted%20image%2020250731105856.png)

Q2: What is the IPv6 address of the DNS server used by `192.168.1.26`?

Answer: `fe80::c80b:adff:feaa:1db7`

![](../../../zimage/Pasted%20image%2020250731111519.png)

Q3: What domain is the user looking up in packet `15174`?

Answer: `www.7-zip.org`

![](../../../zimage/Pasted%20image%2020250731112402.png)

Q4: How many UDP packets were sent from `192.168.1.26` to `24.39.217.246`?

Answer: `10`

![](../../../zimage/Pasted%20image%2020250731113454.png)

Q5: What is the MAC address of the system under investigation in the PCAP file?

Answer: `c8:09:a8:57:47:93`

![](../../../zimage/Pasted%20image%2020250731115507.png)

Q6: What was the camera model name used to take picture `20210429_152157.jpg`?

Answer: `LM-Q725K`

![](../../../zimage/Pasted%20image%2020250731115805.png)

![](../../../zimage/Pasted%20image%2020250731115821.png)

Q7: What is the ephemeral public key provided by the server during the TLS handshake in the session with the session ID: `da4a0000342e4b73459d7360b4bea971cc303ac18d29b99067e46d16cc07f4ff`?

Answer: `04edcc123af7b13e90ce101a31c2f996f471a7c8f48a1b81d765085f548059a550f3f4f62ca1f0e8f74d727053074a37bceb2cbdc7ce2a8994dcd76dd6834eefc5438c3b6da929321f3a1366bd14c877cc83e5d0731b7f80a6b80916efd4a23a4d`

![](../../../zimage/Pasted%20image%2020250731120230.png)

Q8: What is the first `TLS 1.3` client random that was used to establish a connection with `protonmail.com`?

Answer: `24e92513b97a0348f733d16996929a79be21b0b1400cd7e2862a732ce7775b70`

```
tls.handshake.version==0x0303 and tls.handshake.extensions_server_name==protonmail.com
```

![](../../../zimage/Pasted%20image%2020250731130934.png)

Q9: Which country is the manufacturer of the `FTP server’s MAC` address registered in?

Answer: `United States`

![](../../../zimage/Pasted%20image%2020250731131527.png)

![](../../../zimage/Pasted%20image%2020250731131511.png)

Q10: What time was a `non-standard folder` created on the FTP server on the 20th of April?

Answer: `17:53`

```
ftp-data
```

![](../../../zimage/Pasted%20image%2020250731133101.png)

```
tcp.stream eq 11
```

![](../../../zimage/Pasted%20image%2020250731132904.png)

Q11: What URL was visited by the user and connected to the IP address `104.21.89.171`?

Answer: `http://dfir.science/`

![](../../../zimage/Pasted%20image%2020250731133317.png)

![](../../../zimage/Pasted%20image%2020250731133334.png)

---