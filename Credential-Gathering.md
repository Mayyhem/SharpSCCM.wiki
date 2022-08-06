# local naa

### Description
Dump and decrypt Network Access Account (NAA) credentials from the local SCCM client machine

### Requirements
- High integrity (i.e., Administrator/SYSTEM) context on an SCCM client
- A Network Access Account(s) is configured for the site

### Example Usage

Dump NAA via WMI and decrypt with DPAPI master key

 &nbsp; &nbsp;`SharpSCCM.exe <server> <sitecode> local naa wmi`

### Example Output

