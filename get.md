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
  applications                  Get information on applications from a management point via WMI
  classes                       Get a list of WMI classes from a management point
  class-instances               Get information on WMI class instances from a management point
  class-properties              Get all properties of a specified WMI class from a management point
  collections                   Get information on collections from a management point via WMI
  collection-members            Get the members of a specified collection from a management point via WMI
  collection-rules              Get the rules that are evaluated to add members to a collection from a management point
  deployments                   Get information on deployments from a management point via WMI
  devices                       Get information on devices from a management point via WMI
  primary-users                 Get information on primary users set for devices from a management point via WMI
  naa, secrets                  Request the machine policy from a management point via HTTP to obtain credentials for
                                network access accounts, collection variables, and task sequences
  site-push-settings            Get automatic client push installation settings from a management point via WMI
  software                      Query a management point for distribution point content locations
  users                         Get information on users from a management point via WMI
```

---

# get applications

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
  SharpSCCM get applications [options]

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
.\SharpSCCM.exe get applications -n app01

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
Query the current management point for the property names for the `SMS_Admin` class:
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

# get collections

### Description
Get information on collections from a management point via WMI

### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
  SharpSCCM get collections [options]

Options:
  -c, --count                                 Returns the number of rows that match the
                                              specified criteria
  -i, --id <id>                               A string to search for in collection CollectionIDs
                                              (returns all collections where the CollectionID
                                              contains the provided string)
  -n, --name <name>                           A string to search for in collection names
                                              (returns all collections where the collections
                                              name contains the provided string)
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data
                                              returned by the query (e.g., "Name DESC")
                                              (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query
                                              (e.g., "-p Name -p MemberCount"
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data
                                              returned by the query (e.g., "Name='collection0'"
                                              or "Name LIKE '%collection%'")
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
Query the current management point for the collection with the CollectionID "PS100058":
```
.\SharpSCCM.exe get collections -i PS100058

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT CollectionID,CollectionType,IsBuiltIn,LastMemberChangeTime,LastRefreshTime,LimitToCollectionName,MemberClassName,MemberCount,Name FROM SMS_Collection WHERE CollectionID LIKE '%PS100058%'
-----------------------------------
SMS_Collection
-----------------------------------
CollectionID: PS100058
CollectionType: 1
IsBuiltIn: False
LastMemberChangeTime: 20230131132018.000000+***
LastRefreshTime: 20230131132018.000000+***
LimitToCollectionName: All Users
MemberClassName: SMS_CM_RES_COLL_PS100058
MemberCount: 7
Name: user_be8dcf93-fcc6-4715-9e66-9828efe60cab
-----------------------------------
[+] Completed execution in 00:00:01.2059392
```

---

# get collection-members

### Description
Get the members of a specified collection from a management point via WMI

### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
  SharpSCCM get collection-members [options]

Options:
  -c, --count                                 Returns the number of rows that match the
                                              specified criteria
  -d, --device <device>                       The name of the device to get collection
                                              membership for (returns all collection members
                                              where the name contains the provided string)
  -i, --collection-id <collection-id>         The CollectionID of the collection to get members
                                              for
  -n, --collection-name <collection-name>     The name of the collection to get members for
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data
                                              returned by the query (e.g., "Name DESC")
                                              (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query
                                              (e.g., "-p Name -p IsActive"
  -r, --resource-id <resource-id>             The unique ResourceID of the device or user to get
                                              applicable rules for
  -u, --user <user>                           The UniqueUserName of the user to get collection
                                              membership for (e.g., "APERTURE\cave.johnson")
                                              (returns all collection members where the name
                                              contains the provided string)
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data
                                              returned by the query (e.g., "IsActive='True'" or
                                              "Name LIKE '%cave-johnson%'")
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
Query the current management point for members of the collection named "USERS":
```
.\SharpSCCM.exe get collection-members -n USERS

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Found the USERS collection (PS10004B)
[+] Executing WQL query: SELECT CollectionID,ResourceID,ClientCertType,Domain,IsActive,IsApproved,IsAssigned,IsClient,Name,SiteCode,SMSID FROM SMS_FullCollectionMembership WHERE CollectionID='PS10004B'
-----------------------------------
SMS_FullCollectionMembership
-----------------------------------
ClientCertType:
CollectionID: PS10004B
Domain: APERTURE
IsActive:
IsApproved:
IsAssigned: False
IsClient: False
Name: APERTURE\clientinstall (Client Install)
ResourceID: 2063597570
SiteCode:
SMSID: APERTURE\clientinstall
-----------------------------------
[+] Completed execution in 00:00:02.4711624
```

---

# get collection-rules
### Description
Get the rules that are evaluated to add members to a collection from a management point via WMI

### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
SharpSCCM get collection-rules [options]

Options:
  -d, --device <device>                       The name of the device to get applicable rules for
  -i, --collection-id <collection-id>         The CollectionID of the collection to get
                                              applicable rules for
  -n, --collection-name <collection-name>     The name of the collection to get applicable rules
                                              for
  -u, --user <user>                           The UniqueUserName of the user to get applicable
                                              rules for (e.g., "APERTURE\cave.johnson")
  -r, --resource-id <resource-id>             The unique ResourceID of the device or user to get
                                              applicable rules for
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
Query the current management point for collection rules applicable to the device `CAVE-JOHNSON-PC`:
```
.\SharpSCCM.exe get collection-rules -d CAVE-JOHNSON-PC

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Found resource named CAVE-JOHNSON-PC with ResourceID 16777274
[+] Searching for matching collection rules
[+] Found 1 matching collection rule at depth 2 that references other collections
[+] Increasing search depth to 3 and looping through collection rules again to resolve any nested rules
[+] 2 loops remaining
[+] 1 loop remaining
-----------------------------------
CollectionID: SMS00001
Collection Name: All Systems
RuleName: All Systems
QueryID: 1
Query Expression: select * from sms_r_system
-----------------------------------
CollectionID: SMS00001
Collection Name: All Systems
RuleName: All Unknown Computers
QueryID: 2
Query Expression: select SMS_R_UNKNOWNSYSTEM.ResourceID,SMS_R_UNKNOWNSYSTEM.ResourceType,SMS_R_UNKNOWNSYSTEM.Name,SMS_R_UNKNOWNSYSTEM.Name,SMS_R_UNKNOWNSYSTEM.Name from SMS_R_UnknownSystem
-----------------------------------
CollectionID: SMS00001
Collection Name: All Systems
RuleName: All Provisioning Devices
QueryID: 3
Query Expression: select SMS_R_PROVISIONINGSYSTEM.ResourceID,SMS_R_PROVISIONINGSYSTEM.ResourceType,SMS_R_PROVISIONINGSYSTEM.Name,SMS_R_PROVISIONINGSYSTEM.Name,SMS_R_PROVISIONINGSYSTEM.Name from SMS_R_ProvisioningSystem
-----------------------------------
CollectionID: SMS000KM
Collection Name: Co-management Eligible Devices
RuleName: Co-management Eligible Devices
QueryID: 1
Query Expression: select s.* from sms_r_system AS s join sms_G_System_Operating_System AS o ON o.ResourceID = s.ResourceID where s.Client = 1 and s.Decommissioned = 0 and s.Obsolete = 0 and s.ClientType = 1 and s.ClientEdition in (0,7) and (o.ProductType = 1 or o.OperatingSystemSKU = 175) and o.BuildNumber >= 16299
-----------------------------------
CollectionID: SMSDM003
Collection Name: All Desktop and Server Clients
RuleName: All Client Systems
QueryID: 1
Query Expression: select SMS_R_System.ResourceID,SMS_R_System.ResourceType,SMS_R_System.Name,SMS_R_System.SMSUniqueIdentifier,SMS_R_System.ResourceDomainORWorkgroup,SMS_R_System.Client from SMS_R_System where (ClientType = 1) OR (SMS_R_System.AgentEdition0 = 5)
-----------------------------------
CollectionID: SMSDM003
Collection Name: All Desktop and Server Clients
RuleName: All Client Systems
QueryID: 1
Query Expression: select SMS_R_System.ResourceID,SMS_R_System.ResourceType,SMS_R_System.Name,SMS_R_System.SMSUniqueIdentifier,SMS_R_System.ResourceDomainORWorkgroup,SMS_R_System.Client from SMS_R_System where (ClientType = 1) OR (SMS_R_System.AgentEdition0 = 5)
-----------------------------------
CollectionID: PS10004C
Collection Name: DEVICES
RuleName: contains_contains_contains_justcave
IncludeCollectionID: PS10005C
-----------------------------------
CollectionID: PS10004C
Collection Name: DEVICES
RuleName: contains_contains_contains_justcave
QueryID: 5
Query Expression:select SMS_R_SYSTEM.ResourceID,SMS_R_SYSTEM.ResourceType,SMS_R_SYSTEM.Name,SMS_R_SYSTEM.SMSUniqueIdentifier,SMS_R_SYSTEM.ResourceDomainORWorkgroup,SMS_R_SYSTEM.Client from SMS_R_System
-----------------------------------
CollectionID: PS100054
Collection Name: justcave
RuleName: CAVE-JOHNSON-PC
ResourceClassName: SMS_R_System
ResourceID: 16777274
-----------------------------------
CollectionID: PS10005A
Collection Name: contains_justcave
RuleName: justcave
IncludeCollectionID: PS100054
-----------------------------------
CollectionID: PS10005B
Collection Name: contains_contains_justcave
RuleName: contains_justcave
IncludeCollectionID: PS10005A
-----------------------------------
CollectionID: PS10005C
Collection Name: contains_contains_contains_justcave
RuleName: contains_contains_justcave
IncludeCollectionID: PS10005B
-----------------------------------
[+] Completed execution in 00:00:44.4591760
```

---

# get deployments

### Description
Get information on deployments from a management point via WMI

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
SharpSCCM get deployments [options]

Options:
  -c, --count                                 Returns the number of rows that match the
                                              specified criteria
  -n, --name <name>                           A string to search for in deployment names
                                              (returns all deployments where the name contains
                                              the provided string)
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data
                                              returned by the query (e.g., "Name DESC")
                                              (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query
                                              (e.g., "-p Name -p MemberCount"
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data
                                              returned by the query (e.g., "Name='collection0'"
                                              or "Name LIKE '%collection%'")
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
Query the current management point for a list of all deployments:
```
.\SharpSCCM.exe get deployments

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT AssignmentID,ApplicationName,AssignedCI_UniqueID,AssignedCIs,AssignmentName,CollectionName,Enabled,EnforcementDeadline,LastModificationTime,LastModifiedBy,NotifyUser,SourceSite,TargetCollectionID,UserUIExperience FROM SMS_ApplicationAssignment
-----------------------------------
SMS_ApplicationAssignment
-----------------------------------
ApplicationName: app01
AssignedCI_UniqueID: ScopeId_48DB7509-611A-4CA7-985A-E9EF6621930B/Application_c22a8f88-4235-4526-aa4e-15c60883454a/1
AssignedCIs: 16777961
AssignmentName: app01_PS10004C_Install
CollectionName: DEVICES
Enabled: True
EnforcementDeadline: 20230213184800.000000+***
LastModificationTime: 20230214024856.000000+000
LastModifiedBy: APERTURE\cave.johnson
NotifyUser: False
SourceSite: PS1
TargetCollectionID: PS10004C
UserUIExperience: False
-----------------------------------
[+] Completed execution in 00:00:01.8626937
```

---

# get devices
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

# get primary-users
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

# get users
### Description
### Requirements
### Usage
```
```
### Examples
Explanation
```
```