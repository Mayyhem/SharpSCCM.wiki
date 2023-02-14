# Using the "new" Command Group
This documentation was last updated on 2/13/23 by Chris Thompson (@_Mayyhem). Please refer to the output of the `--help` option for each command for the most up-to-date usage information.

### Description
A group of commands that create new objects by contacting a management point via WMI or HTTP(S)

### Usage
```
  SharpSCCM new [command] [options]

Options:
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect
                                              to (default: the current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., "PS1") (default: the site code of
                                              the client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Subcommands
```
  application        Create an application by contacting a management point via WMI
  collection         Create a collection of devices or users by contacting a management point via WMI
  collection-member  Add a device to a collection by contacting a management point via WMI
  deployment         Create an assignment to deploy an application to a collection by contacting a management via WMI
  device             Create a new device record and obtain a reusable certificate for subsequent requests (experimental)
```

---

# new application

### Description
Create an application by contacting a management point via WMI

### Requirements
Permitted security roles:
  - Full Administrator
  - Application Administrator
  - Application Author
  - Operations Administrator

### Usage
```
  SharpSCCM new application [options]

Options:
  -n, --name <name> (REQUIRED)                The name of the new application
  -p, --path <path> (REQUIRED)                The local or UNC path of the binary/script the application will execute
                                              (e.g., "C:\Windows\System32\calc.exe",
                                              "\\site-server.domain.com\Sources$\my.exe
  -r, --run-as-user                           Execute the application in the context of the logged on user (default:
                                              SYSTEM)
  -s, --show                                  Show the application in the Configuration Manager console (default:
                                              hidden)
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect
                                              to (default: the current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., "PS1") (default: the site code of
                                              the client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Examples
Create a new hidden application with the name `app01` that launches `calc.exe`:
```
.\SharpSCCM.exe new application -n app01 -p calc.exe

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Creating new application: app01
[+] Application path: calc.exe
[+] Updated application to hide it from the Configuration Manager console
[+] Updated application to run as SYSTEM
[+] Successfully created application
[+] Completed execution in 00:00:22.8538193
```

---

# new deployment

### Description
Create an assignment to deploy an application to a collection by contacting a management via WMI

### Requirements
Permitted security roles:
  - Full Administrator
  - Application Administrator
  - Application Deployment Manager
  - Operations Administrator

### Usage
```
SharpSCCM new deployment [options]

Options:
  -a, --application-name <application-name>   The name of the application to deploy
  (REQUIRED)
  -c, --collection-name <collection-name>     The name of the collection to deploy the
                                              application to
  -i, --collection-id <collection-id>         The CollectionID of the collection to add the
                                              specified device or user to
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the
                                              management point to connect to (default: the
                                              current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., "PS1")
                                              (default: the site code of the client running
                                              SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Examples
Create a new deployment of the `app01` application to the `DEVICES` collection:
```
.\SharpSCCM.exe new deployment -a app01 -c DEVICES

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Creating new deployment of app01 to DEVICES (PS10004C)
[+] Found the app01 application
[+] Successfully created deployment of app01 to DEVICES (PS10004C)
[+] New deployment name: app01_PS10004C_Install
[+] Completed execution in 00:00:06.0505442
```