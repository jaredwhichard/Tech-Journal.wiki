# Analyze and Exploit ZeroLogon: CVE-2020-1472
For this project, I will be analyzing and exploiting CVE-2020-1472, an extremely powerful Windows domain controller exploit that can grant privilege escalation all the way to domain admin access. ZeroLogon was initially discovered by the research at [Secura](https://www.secura.com/blog/zero-logon) and registered at the highest security risk. The vulnerability takes advantage of some weak cryptography in the Netlogon Remote protocol where forcing 8 bytes of 0's will allow the attacker to change the Domain Admins password. This can be done without authorization due to Netlogon sessions being unencrypted. 
The vulnerability has since been patched by Windows and is now detected by Windows Defender.

