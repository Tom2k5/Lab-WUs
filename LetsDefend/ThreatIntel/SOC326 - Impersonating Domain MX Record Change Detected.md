## Description

![](../../zimage/Pasted%20image%2020250920094218.png)

- Source Address : `no-reply@cti-report.io`
- Destination Address : `soc@letsdefend.io`
- Subject : Impersonating Domain MX Record Change Detected
- Trigger Reason : The MX record of a suspicious domain was changed, suggesting potential phishing activity.
- Domain : `letsdefwnd[.]io`
- Mx_record : `mail.mailerhost[.]net`

---
## Analysis

- **Domain:**

![](../../zimage/Pasted%20image%2020250920095141.png)

- **On log management:**

![](../../zimage/Pasted%20image%2020250920095805.png)

Attacker has sent the mail.

- **The mail with `Congratulations! You'vs won a voucher` subject:**

![](../../zimage/Pasted%20image%2020250920100753.png)

Victim has accessed the link within the suspicious mail, it will refer to the URL: `http://letsdefwnd.io/`

![](../../zimage/Pasted%20image%2020250920100552.png)

- **The reputation of URL:**

![](../../zimage/Pasted%20image%2020250920101142.png)

Totally, victim got phished.

- **Hostname who received a email from suspicious domain:**

![](../../zimage/Pasted%20image%2020250920095416.png)

---
