- Tags: #FTK-imager #linux #wtmp #linux-auth-log #apache-log #file-system-recovery
## Scenario

> A soc analyst has been called to analyze a compromised Linux web server. Figure out how the threat actor gained access, what modifications were applied to the system, and what persistent techniques were utilized. (e.g. backdoors, users, sessions, etc).

## Questions & Answers

Q1: What is the system timezone?

Answer: `Europe/Brussels`

- On `/etc/timezone`

![](../../../zimage/Pasted%20image%2020250814092729.png)

Q2: Who was the last user to log in to the system?

Answer: `mail`

- On `/var/log/wtmp`: store last log, logon activity.

```
utmpdump wtmp
```

![](../../../zimage/Pasted%20image%2020250814101051.png)

Q3: What was the source port the user 'mail' connected from?

Answer: `57708`

- On `/var/log/auth.log` : store authentication activity.

![](../../../zimage/Pasted%20image%2020250814101603.png)

Q4: How long was the last session for user 'mail'? (Minutes only)

Answer: `1`

Q5: Which server service did the last user use to log in to the system?

Answer: `sshd`

Q6: What type of authentication attack was performed against the target machine?

Answer: `Brute-force`

![](../../../zimage/Pasted%20image%2020250814120307.png)

Q7: How many IP addresses are listed in the '/var/log/lastlog' file?

Answer: `2`

- On `/var/log/lastlog`

```
strings lastlog | grep -E "\b([0-9]{1,3}\.){3}[0-9]{1,3}\b"
```

![](../../../zimage/Pasted%20image%2020250814123030.png)

Q8: How many users have a login shell?

Answer: `5`

- On `/etc/passwd`

![](../../../zimage/Pasted%20image%2020250814123903.png)

Q9: What is the password of the mail user?

Answer: `forensics`

```
mail:$6$zLaoLV8N$BNxYZUxvXiZwb3UjBhCxnxd9Mb02DDUF.GfMj1kbLB.s/quBVtMM4QjfOvmZvfqeh7BuLXaRvRSfpQgNI5prE.:18174:0:99999:7:::
```

![](../../../zimage/Pasted%20image%2020250814180120.png)

Q10: Which user account was created by the attacker?

Answer: `php`

![](../../../zimage/Pasted%20image%2020250814132144.png)

Q11: How many user groups exist on the machine?

Answer: `58`

- On `/etc/group`

![](../../../zimage/Pasted%20image%2020250814124830.png)

Q12: How many users have sudo access?

Answer: `2`

![](../../../zimage/Pasted%20image%2020250814125828.png)

Q13: What is the home directory of the PHP user?

Answer: `/usr/php`

- On `/var/log/auth.log`

![](../../../zimage/Pasted%20image%2020250814132144.png)

Q14: What command did the attacker use to gain root privilege? (Answer contains two spaces).

Answer: `sudo su -`

- On `/var/log/auth.log`

Q15: Which file did the user 'root' delete?

Answer: `37292.c`

 On`/root/.bash_history`

![](../../../zimage/Pasted%20image%2020250814132837.png)

Q16:  Recover the deleted file, open it and extract the exploit author name.

Answer: `rebel`

- As the previous question, `37292.c` is in `/tmp`.

![](../../../zimage/Pasted%20image%2020250814172134.png)

![](../../../zimage/Pasted%20image%2020250814172219.png)

Q17: What is the content management system (CMS) installed on the machine?

Answer: `drupal`

![](../../../zimage/Pasted%20image%2020250814173328.png)

Q18: What is the version of the CMS installed on the machine?

Answer: `7.26`

There are two websites on `/var/www/html/` , one was intergated with Drupal CMS.

![](../../../zimage/Pasted%20image%2020250814174035.png)

Q19: Which port was listening to receive the attacker's reverse shell?

Answer: `4444`

- On access.log, attacker seems to leverage php reverse shell.

![](../../../zimage/Pasted%20image%2020250814181855.png)

- Decode:

![](../../../zimage/Pasted%20image%2020250814181941.png)

---
