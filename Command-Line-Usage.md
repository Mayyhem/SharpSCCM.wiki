# Syntax
`SharpSCCM.exe [command] [options]`

All commands and subcommands have a help page that is automatically generated using the System.CommandLine library. Help pages can be accessed by entering any SharpSCCM command followed by `-h`, `--help`, `/h`, `/?`, or `-?`. Required positional arguments are shown within angle brackets and options are shown within square brackets. SharpSCCM supports command line tab completion with dotnet-suggest, but does not have it enabled by default to prevent writing of files to ~/AppData/Local/Temp/. For more information, see https://github.com/dotnet/command-line-api/blob/main/docs/Features-overview.md.

# Subcommands
```
  add     A group of commands that add objects to other objects (e.g., add device to collection)
  get     A group of commands that query certain objects and display their contents
  exec    A command to execute an application from a specified UNC path or request NTLM authentication from a client device
  invoke  A group of commands that execute actions on the server
  local   A group of commands to interact with the local workstation/server
  new     A group of commands that create new objects on the server
  remove  A group of commands that deletes objects from the server
```

# Required Arguments
The `server` and `sitecode` arguments are no longer required. By default, SharpSCCM will use the current management point of the client device it is executed from.

# [Credential Gathering](https://github.com/Mayyhem/SharpSCCM/wiki/Credential-Gathering)

# [Lateral Movement](https://github.com/Mayyhem/SharpSCCM/wiki/Lateral-Movement)

