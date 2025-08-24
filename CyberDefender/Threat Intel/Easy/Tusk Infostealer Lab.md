- Tags: #threat-intelligence-report
## Scenario

> A blockchain development company detected unusual activity when an employee was redirected to an unfamiliar website while accessing a DAO management platform. Soon after, multiple cryptocurrency wallets linked to the organization were drained. Investigators suspect a malicious tool was used to steal credentials and exfiltrate funds.

> Your task is to analyze the provided intelligence to uncover the attack methods, identify indicators of compromise, and track the threat actor’s infrastructure.

---
## Questions & Answers

![](../../../zimage/Pasted%20image%2020250722214703.png)

- Reference: [Tusk campaign uses infostealers and clippers for financial gain | Securelist](https://securelist.com/tusk-infostealers-campaign/113367/)

Q1: In **KB**, what is the size of the malicious file?

Answer: 921.36

Q2: **What word** do the threat actors use in log messages to describe their victims, based on the name of an ancient hunted creature?

Answer: Mammoth

![](../../../zimage/Pasted%20image%2020250722220804.png)

Q3: The threat actor set up a malicious website to mimic a platform designed for creating and managing decentralized autonomous organizations (DAOs) on the MultiversX blockchain (peerme.io). What is the name of the malicious website the attacker created to simulate this platform?

Answer: tidyme.io

- On the first sub-campaign (Tidyme)

![](../../../zimage/Pasted%20image%2020250722222042.png)

Q4: Which cloud storage service did the campaign operators use to host malware samples for both macOS and Windows OS versions?

Answer: Dropbox

Q5: The malicious executable contains a configuration file that includes base64-encoded URLs and a password used for archived data decompression, enabling the download of second-stage payloads. What is the password for decompression found in this configuration file?

Answer: newfile2024

Q6: What is the name of the function responsible for retrieving the field archive from the configuration file?

Answer: downloadAndExtractArchive

Q7: In the third sub-campaign carried out by the operators, the attacker mimicked an AI translator project. What is the name of the legitimate translator, and what is the name of the malicious translator created by the attackers?

Answer: Yous.ai, voico.io

Q8: The downloader is tasked with delivering additional malware samples to the victim’s machine, primarily infostealers like StealC and Danabot. What are the IP addresses of the **StealC C2 servers** used in the campaign?

Answer: 46.8.238.240,23.94.225.177

Q9: What is the address of the Ethereum cryptocurrency wallet used in this campaign?

Answer: 0xaf0362e215Ff4e004F30e785e822F7E20b99723A