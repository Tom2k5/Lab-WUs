- Tags: #Email-Header-Analyzer #URLhaus #virustotal #MalwareBazaar #VMRay #email-analysis #outlook
## Scenario

> As a cybersecurity analyst at an educational institution, you receive an alert about a phishing email targeting faculty members. The email appears to be from a trusted contact and claims a $625,000 purchase, providing a link to download an invoice.  

> Your task is to investigate the email using Threat Intel tools. Analyze the email headers and inspect the link for malicious content. Identify any Indicators of Compromise (IOCs) and document your findings to prevent potential fraud and educate faculty on phishing recognition.

## Questions & Answers

Q1: Identifying the sender's IP address with specific SPF and DKIM values helps trace the source of the phishing email. What is the sender's IP address that has an SPF value of softfail and a DKIM value of fail?

Answer: `18.208.22.104`

![](../../../zimage/Pasted%20image%2020250727001606.png)

**Sender Policy Framework (SPF)** and **DomainKeys Identified Mail (DKIM)** are email authentication protocols that enhance email security. SPF verifies that a mail server is authorized to send emails on behalf of a domain, while DKIM ensures the integrity of the email content by using cryptographic signatures.

The headers reveals that the sender's IP address is `18.208.22.104`, which has an SPF value of “softfail” and a DKIM value of “fail.” A “softfail” in SPF indicates that the sending server is not explicitly authorized but may still send emails on behalf of the domain. The DKIM failure suggests the email signature is missing or invalid, confirming the likelihood of spoofing.

Q2: Understanding the return path of an email is essential for tracing its origin. What is the return path specified in this email?

Answer: `erikajohana.lopez@uptc.edu.co`

![](../../../zimage/Pasted%20image%2020250727225510.png)

Q3: Identifying the source of malware is critical for effective threat mitigation and response. What is the IP address of the server hosting the malicious file related to malware distribution?

Answer: `18.208.22.104`

![](../../../zimage/Pasted%20image%2020250727225524.png)

Q4: Identifying malware that exploits system resources for cryptocurrency mining is critical for prioritizing threat mitigation efforts. The malicious URL can deliver several malware types. Which malware family is responsible for cryptocurrency mining?

Answer: `CoinMiner`

- On URLhaus:

![](../../../zimage/Pasted%20image%2020250727093946.png)

The URL provided in the phishing email delivers a variety of malware.

Q5: Identifying the specific URLs malware requests is key to disrupting its communication channels and reducing its impact. Based on the previous analysis of the `cryptocurrency` malware sample, what does this malware request the URL?

Answer: `http://ripley.studio/loader/uploads/Qanjttrbv.jpeg`

- SHA256 of CoinMiner:
```
453fb1c4b3b48361fa8a67dcedf1eaec39449cb5a146a7770c63d1dc0d7562f0
```

![](../../../zimage/Pasted%20image%2020250727103820.png)

Q6: Understanding the registry entries added to the auto-run key by malware is crucial for identifying its persistence mechanisms. Based on the `BitRAT` malware sample analysis, what is the executable's name in the first value added to the registry auto-run key?

Answer: `Jzwvix.exe`

- BitRAT (install.exe) on VMRay:

![](../../../zimage/Pasted%20image%2020250727110339.png)

![](../../../zimage/Pasted%20image%2020250727230531.png)

The BitRAT malware creates an entry at `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run` with the executable `Jzwwix.exe`. This ensures the malware remains active even after system reboots.

Q7: Identifying the SHA-256 hash of files downloaded from a malicious URL is essential for tracking and analyzing malware activity. Based on the BitRAT analysis, what is the SHA-256 hash of the file previously downloaded and added to the autorun keys?

Answer: `BF7628695C2DF7A3020034A065397592A1F8850E59F9A448B555BC1C8C639539`

![](../../../zimage/Pasted%20image%2020250727093946.png)

- BitRAT (install.exe):

![](../../../zimage/Pasted%20image%2020250727110802.png)

Q8: Analyzing the HTTP requests made by malware helps in identifying its communication patterns. What is the URL in the HTTP request used by the loader to retrieve the BitRAT malware?

Answer: `http://107.175.247.199/LOADER/SERVER.EXE`

- All `install.exe` files in variety of malwares: BitRAT, AsyncRAT, CoinMiner contacted URLs `http://107.175.247.199/LOADER/SERVER.EXE` to get BitRAT.

- CoinMiner (install.exe):

![](../../../zimage/Pasted%20image%2020250727103820.png)

- BitRAT (install.exe):

![](../../../zimage/Pasted%20image%2020250727110802.png)

- BitRAT (server.exe) on URLhaus and virustotal:

![](../../../zimage/Pasted%20image%2020250727111304.png)

![](../../../zimage/Pasted%20image%2020250727111316.png)

Q9: Introducing a delay in malware execution can help evade detection mechanisms. What is the delay (in seconds) caused by the PowerShell command according to the BitRAT analysis?

Answer: 50

![](../../../zimage/Pasted%20image%2020250727231748.png)

```
"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -enc UwB0AGEAcgB0AC0AUwBsAGUAZQBwACAALQBTAGUAYwBvAG4AZABzACAANQAwAA==
```

![](../../../zimage/Pasted%20image%2020250727151749.png)

Q10: Tracking the command and control (C2) domains used by malware is essential for detecting and blocking malicious activities. What is the C2 domain used by the `BitRAT` malware?

Answer: `gh9st.mywire.org`

- BitRAT (server.exe) on Virustotal:

![](../../../zimage/Pasted%20image%2020250727111316.png)

Q11: Understanding how malware exfiltrates data is essential for detecting and preventing data breaches. According to the `AsyncRAT` analysis, what is the Telegram Bot ID used by this malware?

Answer: `bot5610920260`

- AsyncRAT (install.exe):
```
SHA256: 5ca468704e7ccb8e1b37c0f7595c54df4e2f4035345b6e442e8bd4e11c58f791
```

![](../../../zimage/Pasted%20image%2020250727161757.png)

Reference: [bitrat | 5ca468704e7ccb8e1b37c0f7595c54df4e2f4035345b6e442e8bd4e11c58f791 | Triage](https://tria.ge/221025-mz5tpscdf8/behavioral2)