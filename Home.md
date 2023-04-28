# Introduction
SharpSCCM is a post-exploitation tool designed to leverage Microsoft Endpoint Configuration Manager (a.k.a. ConfigMgr, formerly SCCM) for credential gathering and lateral movement without requiring access to the SCCM administration console GUI. 

# Features
- User hunting and lateral movement [functions ported from PowerSCCM](https://enigma0x3.net/2016/02/29/offensive-operations-with-powersccm/)
- [Requesting NTLM authentication from SCCM clients](https://posts.specterops.io/relaying-ntlm-authentication-from-sccm-clients-7dccb8f92867) for lateral movement
- [Credential gathering (Network Access Accounts)](https://posts.specterops.io/the-phantom-credentials-of-sccm-why-the-naa-wont-die-332ac7aa1ab9) by Duane Michael [@subat0mik](https://twitter.com/subat0mik)
- [Requesting and Unobfuscating NAAs](https://blog.xpnsec.com/unobfuscating-network-access-accounts/) by Adam Chester [@\_xpn\_](https://twitter.com/_xpn_)
- Functionality to abuse newly discovered attack primitives for [coercing NTLM authentication from SCCM servers](https://posts.specterops.io/coercing-ntlm-authentication-from-sccm-e6e23ea8260a) in sites where automatic site-wide client push installation is enabled, which can allow [takeover of SCCM](https://posts.specterops.io/sccm-site-takeover-via-automatic-client-push-installation-f567ec80d5b1).

This tool can be used to demonstrate the impact of configuring SCCM without the [recommended security settings](https://docs.microsoft.com/en-us/mem/configmgr/core/clients/deploy/plan/security-and-privacy-for-clients).

SharpSCCM works from any Windows machine running the SCCM client software and leverages Windows Management Instrumentation (WMI) and the ConfigMgr Client Messaging SDK to communicate with SCCM management points.

# Development
Microsoft's [Windows and Office 365 deployment lab kit](https://docs.microsoft.com/en-us/microsoft-365/enterprise/modern-desktop-deployment-and-management-lab?view=o365-worldwide) can deploy a fully operational SCCM lab in Hyper-V in less than an hour. You only need the following systems to begin testing SharpSCCM functionality:
- CM1: Configuration Manager Primary Site Server, Management Point, and Site Database Server
- GW1: Configuration Manager Client
- DC1: Domain Controller

For debugging, I share a directory in GW1 that is accessible from my host running Visual Studio, execute the Visual Studio Remote Debugger on GW1, configure a post-build job to copy the solution files to the share on GW1, and configure Visual Studio to remote debug on GW1. 

# Research
Research is ongoing to add SharpSCCM features to:
- execute SharpSCCM actions in environments that require PKI certificates
- escalate privileges from local administrator on site servers to SCCM Full Administrator

# Supporters
The time I'm able to spend researching, developing, and improving SharpSCCM would not be possible without [SpecterOps's](https://www.specterops.io/) sponsorship of the project as part of their commitment to transparency and support for open-source development. I'm immensely grateful for their guidance and support.

# Contributions
The following people have contributed to this project:
- Duane Michael ([@subat0mik](https://twitter.com/subat0mik))
- Evan McBroom ([@EvanMcBroom](https://twitter.com/mcbroom_evan))
- Diego Lomellini ([@DiLomSec1](https://twitter.com/DiLomSec1))

Some features were built based on the work of the following people:
- Matt Nelson ([@enigma0x3](https://twitter.com/enigma0x3))
- Will Schroeder ([@harmj0y](https://twitter.com/harmj0y))
- Benjamin Delpy ([@gentilkiwi](https://twitter.com/gentilkiwi))
- Adam Chester ([@_xpn_](https://twitter.com/_xpn_))
- [guervild](https://github.com/guervild)

Special thanks to others who submitted PRs/fixes:
- John Lambert ([@JohnLaTwC](https://twitter.com/JohnLaTwC))

If you're interested in collaborating, please hit me up on Twitter ([@_Mayyhem](https://twitter.com/_Mayyhem)) or the [BloodHoundGang Slack](http://bloodhoundgang.herokuapp.com/)!



