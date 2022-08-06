# Credential Gathering

### Network Access Accounts

Dump and decrypt Network Access Account credentials from the local SCCM client machine

Requirements:
- High integrity (i.e., Administrator/SYSTEM) context on an SCCM client
- Network Access Account(s) is configured for the site

Usage:
 &nbsp; &nbsp;`SharpSCCM.exe <server> <sitecode> local naa wmi`

