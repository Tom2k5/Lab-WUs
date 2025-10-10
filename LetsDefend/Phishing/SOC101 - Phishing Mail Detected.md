## Description

![](../../zimage/Pasted%20image%2020250918175559.png)

- EventID : 34
- Event Time : Dec, 05, 2020, 10:33 PM
- Rule : SOC101 - Phishing Mail Detected
- Level : Security Analyst
- SMTP Address : 112.85.42.180
- Source Address : `admin@netflix-payments.com`
- Destination Address : `emily@letsdefend.io`
- E-mail Subject : Netflix Deals!
- Device Action : Allowed

---
## Analysis

- SMTP Address:

![](../../zimage/Pasted%20image%2020250918180046.png)

- Email Subject:

![](../../zimage/Pasted%20image%2020250918180306.png)

![](../../zimage/Pasted%20image%2020250918180318.png)

- Endpoint:

![](../../zimage/Pasted%20image%2020250918181741.png)

Victim has accessed the link - `http://places.hayatistanbul.net/wp-content/themes/Netflix`

---
## Appendix

- IOCs:
	- Email: `admin@netflix-payments.com`
	- URL: `http://bit[.]ly/3ecXem52`
	- URL: `http://places.hayatistanbul.net/wp-content/themes/Netflix`
