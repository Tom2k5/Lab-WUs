- **Tags:** #ALEAPP #android
## Scenario

> We're currently in the midst of a murder investigation, and we've obtained the victim's phone as a key piece of evidence. After conducting interviews with witnesses and those in the victim's inner circle, your objective is to meticulously analyze the information we've gathered and diligently trace the evidence to piece together the sequence of events leading up to the incident.

- `Android Logs, Events, and Protobuf Parser (ALEAPP)`, a forensic tool designed specifically for parsing Android file systems. ALEAPP is capable of analyzing Android artifacts such as application data, user activities, and system logs. This tool is particularly useful in reconstructing a device’s state and understanding the behavior of its user. By directing ALEAPP to the extracted file system of the victim's phone, we configured it to extract and process data from all available modules, including accounts, notifications, app interactions, and installed applications.

---
## Questions and Answers

Q1: Based on the accounts of the witnesses and individuals close to the victim, it has become clear that the victim was interested in trading. This has led him to invest all of his money and acquire debt. Can you identify the `SHA256` of the trading application the victim primarily used on his phone?
- Answer: 4f168a772350f283a1c49e78c1548d7c2c6c05106d8b9feb825fdc3466e9df3c

![](../../../zimage/Pasted%20image%2020250718161154.png)

![](../../../zimage/Pasted%20image%2020250718161947.png)

![](../../../zimage/Pasted%20image%2020250718162000.png)

![](../../../zimage/Pasted%20image%2020250718162121.png)

Q2: According to the testimony of the victim's best friend, he said, "`While we were together, my friend got several calls he avoided. He said he owed the caller a lot of money but couldn't repay now`". How much does the victim owe this person?
- Answer: 250000

![](../../../zimage/Pasted%20image%2020250718162310.png)
Phone number: `+201172137258`

Q3: What is the name of the person to whom the victim owes money?
- Answer: Shady Wahab

According to the number given, we can find the name.

![](../../../zimage/Pasted%20image%2020250718162557.png)

Q4: Based on the statement from the victim's family, they said that on `September 20, 2023`, he departed from his residence without informing anyone of his destination. Where was the victim located at that moment?
- Answer: The Nile Ritz-Carlton

![](../../../zimage/Pasted%20image%2020250718164553.png)

![](../../../zimage/Pasted%20image%2020250718164530.png)

Q5: The detective continued his investigation by questioning the hotel lobby. She informed him that the victim had reserved the room for 10 days and had a flight scheduled thereafter. The investigator believes that the victim may have stored his ticket information on his phone. Look for where the victim intended to travel.
-  Answer: Las Vegas

- There is a `Plane Ticket.png` image in `external.db`, but cannot access it.
- Go to Discord Chats:

![](../../../zimage/Pasted%20image%2020250718170434.png)

![](../../../zimage/Pasted%20image%2020250718170414.png)

Q6: After examining the victim's Discord conversations, we discovered he had arranged to meet a friend at a specific location. Can you determine where this meeting was supposed to occur?
- Answer: The Mob Museum

Likewise the question above, we will find the location.