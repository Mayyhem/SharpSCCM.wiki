# Command Line
`SharpSCCM.exe <server> <sitecode> [command] [options]`

All commands and subcommands have a help page that is automatically generated using the System.CommandLine library. Help pages can be accessed by entering any SharpSCCM command followed by `-h`, `--help`, `/h`, `/?`, or `-?`. Required positional arguments are shown within angle brackets and options are shown within square brackets. SharpSCCM supports command line tab completion with dotnet-suggest. For more information, see https://github.com/dotnet/command-line-api/blob/main/docs/Features-overview.md.

### Required Arguments
The `server` and `sitecode` arguments **must** be supplied, except when running the `local` subcommand.

# Subcommands
<code>add &nbsp; &nbsp; &nbsp;Add objects to other objects (e.g., add device to collection)</code>

<code>get &nbsp; &nbsp; &nbsp;Query certain objects and display their contents</code>

<code>invoke &nbsp; Execute actions on the server</code>

<code>local &nbsp; &nbsp;Interact with the local workstation/server</code>

<code>new &nbsp; &nbsp; &nbsp;Create new objects on the server</code>

<code>remove &nbsp; Delete objects from the server</code>

# Examples
### Local client information
Get the primary Management Point and Site Code for the local host

 &nbsp; &nbsp;`SharpSCCM.exe local siteinfo`

Query the local system root/ccm WMI repository for the system's unique identifier (SmsId)

 &nbsp; &nbsp;`SharpSCCM.exe local class-instances CCM_Client



### 

