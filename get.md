# Using the "get" Command Group
This documentation was last updated on 2/13/23 by Chris Thompson (@_Mayyhem). Please refer to the output of the `--help` option for each command for the most up-to-date usage information.

### Description
A group of commands that fetch objects from a management point via WMI or HTTP(S)

### Usage
```
SharpSCCM get [command] [options]

Options:
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect
                                              to (default: the current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1) (default: the site code of the
                                              client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Subcommands
```
  application                   Get information on applications from a management point via WMI
  classes                       Get a list of WMI classes from a management point
  class-instances               Get information on WMI class instances from a management point
  class-properties              Get all properties of a specified WMI class from a management point
  collection                    Get information on collections from a management point via WMI
  collection-member             Get the members of a specified collection from a management point via WMI
  collection-rule               Get the rules that are evaluated to add members to a collection from a management point
  deployment                    Get information on deployments from a management point via WMI
  device                        Get information on devices from a management point via WMI
  primary-user                  Get information on primary users set for devices from a management point via WMI
  naa, secrets                  Request the machine policy from a management point via HTTP to obtain credentials for
                                network access accounts, collection variables, and task sequences
  site-push-settings            Get automatic client push installation settings from a management point via WMI
  software                      Query a management point for distribution point content locations
  user                          Get information on users from a management point via WMI
```

---

# get application

### Description
Get information on applications from a management point via WMI

### Requirements
Permitted security roles:
  - Full Administrator
  - Application Administrator
  - Application Author
  - Application Deployment Manager
  - Operating System Deployment Manager
  - Operations Administrator
  - Read-only Analyst

### Usage
```
  SharpSCCM get application [options]

Options:
  -c, --count                                 Returns the number of rows that match the specified criteria
  -n, --name <name>                           A string to search for in application names (returns all applications
                                              where the name contains the provided string
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data returned by the query (e.g.,
                                              "ResourceID DESC") (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query (e.g., "-p CI_ID -p
                                              LocalizedDisplayName"
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data returned by the query
                                              (e.g., "LocalizedDisplayName='app0'" or "LocalizedDisplayName LIKE
                                              '%app%'")
  -z, --dry-run                               Display the resulting WQL query but do not connect to the specified
                                              server and execute it
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect
                                              to (default: the current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1) (default: the site code of the
                                              client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Examples
Query the current management point for applications with names containing "app01":
```
.\SharpSCCM.exe get application -n app01

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT CI_ID,CI_UniqueID,CreatedBy,DateCreated,ExecutionContext,DateLastModified,IsDeployed,IsEnabled,IsHidden,LastModifiedBy,LocalizedDisplayName,NumberOfDevicesWithApp,NumberOfDevicesWithFailure,NumberOfUsersWithApp,NumberOfUsersWithFailure,SourceSite FROM SMS_Application WHERE LocalizedDisplayName='app01'
-----------------------------------
SMS_Application
-----------------------------------
CI_ID: 16777961
CI_UniqueID: ScopeId_48DB7509-611A-4CA7-985A-E9EF6621930B/Application_c22a8f88-4235-4526-aa4e-15c60883454a/1
CreatedBy: APERTURE\cave.johnson
DateCreated: 20230214013344.000000+000
DateLastModified: 20230214013344.000000+000
ExecutionContext: 0
IsDeployed: False
IsEnabled: True
IsHidden: True
LastModifiedBy: APERTURE\cave.johnson
LocalizedDisplayName: app01
NumberOfDevicesWithApp: 0
NumberOfDevicesWithFailure: 0
NumberOfUsersWithApp: 0
NumberOfUsersWithFailure: 0
SourceSite: PS1
-----------------------------------
[+] Completed execution in 00:00:01.7312188
```

---

# get classes

### Description
Get a list of WMI classes from a management point

### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
  SharpSCCM get classes [options]

Options:
  -n, --wmi-namespace <wmi-namespace>         The WMI namespace to query (default:
                                              "root\SMS\site_<site-code>")
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the
                                              management point to connect to (default: the
                                              current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1)
                                              (default: the site code of the client running
                                              SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Examples
Query the current management point for a list of classes in the default location, `root\SMS\site_<sitecode>`:
```
.\SharpSCCM.exe get classes

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT * FROM meta_class
__AbsoluteTimerInstruction
__ACE
__AggregateEvent
__ClassCreationEvent
__ClassDeletionEvent
<...SNIP...>
SMS_AAD_Application
SMS_AAD_Application_Ex
SMS_AAD_Discovery_Settings
SMS_AAD_Sync_Settings
SMS_AAD_Tenant
SMS_AAD_Tenant_Ex
SMS_AAD_Tenant_Ex_Property
SMS_ActionAccountResult
SMS_ADDomain
SMS_ADForest
SMS_ADForestDiscoveryStatus
SMS_Admin
<...SNIP...>
[+] Completed execution in 00:00:03.3732989
```

---

# get class-instances

### Description
Get information on WMI class instances from a management point

### Requirements
Permitted security roles:
  - ACLs are applied at the object class and instance level

### Usage
```
  SharpSCCM get class-instances <wmi-class> [options]

Arguments:
  <wmi-class>  The WMI class to query (e.g., "SMS_R_System")

Options:
  -c, --count                                 Returns the number of rows that match the
                                              specified criteria
  -n, --wmi-namespace <wmi-namespace>         The WMI namespace to query (default:
                                              "root\SMS\site_<site-code>")
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data
                                              returned by the query (e.g., "Name DESC")
                                              (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query
                                              (e.g., "-p Name -p LastLogonUserName"
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data
                                              returned by the query (e.g.,
                                              "LastLogonUserName='cave.johnson'" or
                                              "LastLogonUserName LIKE '%cave%'")
  -z, --dry-run                               Display the resulting WQL query but do not connect
                                              to the specified server and execute it
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the
                                              management point to connect to (default: the
                                              current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1)
                                              (default: the site code of the client running
                                              SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```
### Examples
Query the current management point for the `Name` and `LastLogonUserName` properties for instances of the `SMS_R_System` class where `LastLogonUserName` contains "cave":
```
.\SharpSCCM.exe get class-instances SMS_R_System -p "Name" -p "LastLogonUserName" -w "LastLogonUserName LIKE '%cave%'"

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT ResourceId,Name,LastLogonUserName FROM SMS_R_System WHERE LastLogonUserName LIKE '%cave%'
-----------------------------------
SMS_R_System
-----------------------------------
LastLogonUserName: cave.johnson
Name: CAVE-JOHNSON-PC
-----------------------------------
[+] Completed execution in 00:00:01.4897583
```

---

# get class-properties

### Description
Get all properties of a specified WMI class from a management point

### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
  SharpSCCM get class-properties <wmi-class> [options]

Arguments:
  <wmi-class>  The WMI class to query (e.g., "SMS_R_System")

Options:
  -n, --wmi-namespace <wmi-namespace>         The WMI namespace to query (default:
                                              "root\SMS\site_<site-code>")
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the
                                              management point to connect to (default: the
                                              current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1)
                                              (default: the site code of the client running
                                              SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Examples
Query the current management point for the property names for the `SMS_Admin` class.
```
.\SharpSCCM.exe get class-properties SMS_Admin

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
-----------------------------------
SMS_Admin
-----------------------------------
AccountType (UInt32)
AdminID (UInt32)
AdminSid (String)
Categories (String)
CategoryNames (String)
CollectionNames (String)
CreatedBy (String)
CreatedDate (DateTime)
DisplayName (String)
DistinguishedName (String)
ExtendedData (Object)
IsCovered (Boolean)
IsDeleted (Boolean)
IsGroup (Boolean)
LastModifiedBy (String)
LastModifiedDate (DateTime)
LogonName (String)
Permissions (Object)
RoleNames (String)
Roles (String)
SKey (String)
SourceSite (String)
-----------------------------------
[+] Completed execution in 00:00:00.6585959
```

---

# get collection
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get collection-member
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get collection-rule
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get deployment
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get device
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get primary-user
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get naa / get secrets
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get site-push-settings
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get software
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```

---

# get user
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```