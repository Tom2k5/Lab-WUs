- Tags: #volatilityv3 #volatilityv2 #outlook 
## Scenario

> Scenario: An employee reported that his machine started to act strangely after receiving a suspicious email for a security update. The incident response team captured a couple of memory dumps from the suspected machines for further inspection. Analyze the dumps and help the SOC analysts team figure out what happened!
## Questions & Answers
Q1: Machine:Target1 What email address tricked the front desk employee into installing a security update?

Answer: 

```
python .\vol.py -f "C:\Users\DELL\Downloads\88-Grrcon2015\temp_extract_dir\target1\Target1-1dd8701f.vmss" imageinfo
```

![](../../../zimage/Pasted%20image%2020250803234007.png)

```
python .\vol.py -f "C:\Users\DELL\Downloads\88-Grrcon2015\temp_extract_dir\target1\Target1-1dd8701f.vmss" --profile=Win7SP1x86_23418 -g 0x82765be pstree
```

![](../../../zimage/Pasted%20image%2020250803235328.png)

```
strings64 -a -nobanner 3196.dmp | Select-String -Pattern "Return-Path"
```

![](../../../zimage/Pasted%20image%2020250804002327.png)

