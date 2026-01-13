Hunt browser downloads, MFT records, and Prefetch to unmask the initial dropper and rebuild the attack timeline.
## Scenario

The SOC team was notified by the IT department regarding a potentially compromised workstation recently reassigned to a new government employee named Keela. Upon receiving the workstation, Keela reported unusually slow performance and suspected the system had not been properly cleaned before being handed over. The IT team initiated a routine cleanup but identified indicators of suspicious activity suggesting that the machine, and possibly the department’s website may have been previously compromised.

As a forensics investigator, you have been provided with a disk image of Keela’s workstation. Your task is to perform a comprehensive investigation to uncover any signs of malicious activity, reconstruct the timeline of events, and assess the scope and impact of the potential compromise.

## Questions

1. What is the full name of the previous user of this machine, before it was assigned to Keela?

=> Yanisara Denthongkul

- `[Root]\Windows\System32\config\SAM`

![](../../../zimage/Pasted%20image%2020251227093603.png)

2. The previous user downloaded an archive from a compromised internal website that led to the initial infection. When was this archive successfully downloaded?

=> 2025-08-10 11:11

- [WebKit/Chrome Timestamp Converter](https://www.epochconverter.com/webkit)
- C:\Users\yanis\Downloads\New_Guidelines_for_HR.zip

![](../../../zimage/Pasted%20image%2020251227100354.png)

3. What is the name of the file executed by the user that initiated the infection chain on this machine?

=> `C:\Users\yanis\Downloads\New_Guidelines_for_HR\Printing_Guideline.lnk`

- Registry Analysis - NTUSER.DAT

`ROOT\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist`

![](../../../zimage/Pasted%20image%2020251227103718.png)

4. Upon executing the file, an HTA script was executed remotely. What is the name of the temporary copy of this script created on this machine?

=> 