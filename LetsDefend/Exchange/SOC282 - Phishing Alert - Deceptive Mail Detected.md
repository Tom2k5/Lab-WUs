## Description

![](../../zimage/Pasted%20image%2020250919230047.png)

- SMTP Address : `103.80.134.63`
- Source Address : `free@coffeeshooop.com`
- Destination Address : `Felix@letsdefend.io`
- E-mail Subject : Free Coffee Voucher
- Device Action : Allowed

---
## Analysis

- Email:

![](../../zimage/Pasted%20image%2020250919231114.png)

After clicking `Redeem` button, receive `free-coffee.zip` attachment from a link.

- File Attachment:

![](../../zimage/Pasted%20image%2020250919231132.png)

- On browser history:

![](../../zimage/Pasted%20image%2020250919233457.png)

Victim has accessed the malicious link.

---
## Appendix

- IOCs:
	- URL: `hxxps[:]//download[.]cyberlearn[.]academy/download/download?url=https://files-ld.s3.us-east-2.amazonaws.com/59cbd215-76ea-434d-93ca-4d6aec3bac98-free-coffee[.]zip`
	- Email Sender: `free@coffeeshooop.com`
	- SMTP Address : `103.80.134.63`