# Using the "get" Command Group
This documentation was last updated on 10/26/23 by Chris Thompson (@_Mayyhem). Please refer to the output of the `--help` option for each command for the most up-to-date usage information.

### Description
A group of commands that fetch objects from SMS Providers via WMI, management points via HTTP(S), or domain controllers via LDAP

### Usage
```
SharpSCCM get [command] [options]

Options:
  -sc, --site-code <site-code>                The three character site code (e.g., PS1) (default: the site code of the
                                              client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  --no-banner                                 Do not display banner in command output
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
  resource-id                   Get the resourceID for a username or device from an SMS Provider via WMI
  naa, secrets                  Request the machine policy from a management point via HTTP to obtain credentials for network access accounts, collection variables, and task sequences
  site-info                     Get information about the site, including the site server name, from a domain controller via LDAP
  site-push-settings            Get automatic client push installation settings from a management point via WMI
  software                      Query a management point for distribution point content locations
  users                         Get information on users from a management point via WMI
```

---

# get applications

### Description
Get information on applications from an SMS Provider via WMI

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
  -c, --count                              Returns the number of rows that match the specified criteria
  -n, --name <name>                        A string to search for in application names (returns all
                                           applications where the name contains the provided string
  -o, --order-by <order-by>                An ORDER BY clause to set the order of data returned by the query
                                           (e.g., "ResourceID DESC") (default: ascending (ASC) order)
  -p, --properties <properties>            Specify this option for each property to query (e.g., "-p CI_ID
                                           -p LocalizedDisplayName"
  -sms, --sms-provider <sms-provider>      The IP address, FQDN, or NetBIOS name of the SMS Provider to
                                           connect to (default: the current management point of the client
                                           running SharpSCCM)
  -v, --verbose                            Display all class properties and their values
  -w, --where-condition <where-condition>  A WHERE condition to narrow the scope of data returned by the
                                           query (e.g., "LocalizedDisplayName='app0'" or
                                           "LocalizedDisplayName LIKE '%app%'")
  -z, --dry-run                            Display the resulting WQL query but do not connect to the
                                           specified server and execute it
  -sc, --site-code <site-code>             The three character site code (e.g., PS1) (default: the site code
                                           of the client running SharpSCCM)
  --debug                                  Print debug messages for troubleshooting
  --no-banner                              Do not display banner in command output
  -?, -h, --help                           Show help and usage information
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
Get information on devices from a management point via WMI
  
### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
SharpSCCM get devices [options]

Options:
  -c, --count                                 Returns the number of rows that match the
                                              specified criteria
  -n, --name <name>                           A string to search for in device names (returns
                                              all devices where the device name contains the
                                              provided string)
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data
                                              returned by the query (e.g., "Name DESC")
                                              (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query
                                              (e.g., "-p Name -p LastLogonUserName"
  -u, --last-user <last-user>                 Get information on devices where a specific user
                                              was the last to log in (matches exact string
                                              provided) (note: output reflects the last user
                                              logon at the point in time the last heartbeat DDR
                                              and hardware inventory was sent to the management
                                              point and may not be accurate)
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
Query the current management point for the NetBIOS name and timestamp of last logon for devices where the name of the last user to log on contains "cave.johnson":
```
.\SharpSCCM.exe get devices -p LastLogonTimestamp -p LastLogonUserName -p NetbiosName -u cave.johnson

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT ResourceId,LastLogonTimestamp,LastLogonUserName,NetbiosName FROM SMS_R_System WHERE LastLogonUserName='cave.johnson'
-----------------------------------
SMS_R_System
-----------------------------------
LastLogonTimestamp: 20230206211324.000000+***
LastLogonUserName: cave.johnson
NetbiosName: CAVE-JOHNSON-PC
-----------------------------------
[+] Completed execution in 00:00:01.4308741
```

---

# get primary-users
### Description
Get information on primary users set for devices from a management point via WMI
  
### Requirements
Permitted security roles:
  - Full Administrator
  - Application Administrator
  - Application Deployment Manager
  - Operations Administrator
  - Read-only Analyst

### Usage
```
SharpSCCM get primary-users [options]

Options:
  -c, --count                                 Returns the number of rows that match the
                                              specified criteria
  -d, --device <device>                       A specific device to search for (returns the
                                              primary user for the device matching the exact
                                              string provided)
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data
                                              returned by the query (e.g., "ResourceID DESC")
                                              (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query
                                              (e.g., "-p ResourceName -p UniqueUserName"
  -u, --user <user>                           A specific user to search for (returns all devices
                                              where the primary user name contains the provided
                                              string)
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data
                                              returned by the query (e.g.,
                                              "UniqueUserName='APERTURE\cave.johnson'" or
                                              "UniqueUserName LIKE '%cave.johnson%'")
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
Query the current management point for devices where the name of the primary user contains "cave.johnson":
```
.\SharpSCCM.exe get primary-users -u cave.johnson

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT * FROM SMS_UserMachineRelationship WHERE UniqueUserName LIKE '%cave.johnson%'
-----------------------------------
SMS_UserMachineRelationship
-----------------------------------
CreationTime: 20230201182053.447000+000
IsActive: True
RelationshipResourceID: 25165825
ResourceClientType: 1
ResourceID: 16777274
ResourceName: CAVE-JOHNSON-PC
Sources: 4, 9
Types:
UniqueUserName: APERTURE\cave.johnson
-----------------------------------
[+] Completed execution in 00:00:02.8525435
```

Query the current management point for the primary user for the `CAVE-JOHNSON-PC` device:
```
.\SharpSCCM.exe get primary-users -d CAVE-JOHNSON-PC

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT * FROM SMS_UserMachineRelationship WHERE ResourceName='CAVE-JOHNSON-PC'
-----------------------------------
SMS_UserMachineRelationship
-----------------------------------
CreationTime: 20230201182053.447000+000
IsActive: True
RelationshipResourceID: 25165825
ResourceClientType: 1
ResourceID: 16777274
ResourceName: CAVE-JOHNSON-PC
Sources: 4, 9
Types:
UniqueUserName: APERTURE\cave.johnson
-----------------------------------
[+] Completed execution in 00:00:01.0245433
```

---

# get naa / get secrets

### Description
Request the machine policy from a management point via HTTP to obtain credentials for network access accounts, collection variables, and task sequences
  
### Requirements
- Domain computer account credentials
    OR
- Local Administrators group membership on a client

### Usage
```
SharpSCCM get secrets [options]

Options:
  -c, --certificate <certificate>             The encoded X509 certificate blob to use that corresponds to a previously
                                              registered device
  -i, --client-id <client-id>                 The SMS client GUID to use that corresponds to a previously registered
                                              device and certificate
  -o, --output-file <output-file>             The path where the policy XML will be written to
  -p, --password <password>                   The password for the specified computer account
  -r, --register-client <register-client>     The name of the device to register as a new client (required when user is
                                              not a local administrator)
  -u, --username <username>                   The name of the computer account to register the new device record with,
                                              including the trailing "$"
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect to
                                              (default: the current management point of the client running SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1) (default: the site code of the
                                              client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```

### Examples
Use the local computer's self-signed SMS certificate to request policies containing encrypted secrets from the current management point:
```
.\SharpSCCM.exe get secrets

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: CM1.corp.contoso.com
[+] Site code: CHQ
[+] Obtained SMS Signing Certificate from local computer certificates store
[+] Obtained SMS Encryption Certificate from local computer certificates store
[+] Connecting to \\127.0.0.1\root\CCM
[+] Obtained SmsId from local host: GUID:258359A4-228E-410C-B55D-22679F2BBBBC
[+] Obtaining Full Machine policy assignment from CM1.corp.contoso.com CHQ
[+] Found 47 policy assignments
[+] Found policy containing secrets:
      ID: {82eb86df-7150-4f30-857f-05e812457af2}
      Flags: RequiresAuth, Secret, IntranetOnly, PersistWholePolicy
      URL: http://<mp>/SMS_MP/.sms_pol?{82eb86df-7150-4f30-857f-05e812457af2}.5_00
[+] Adding authentication headers to download request:
      ClientToken: GUID:258359A4-228E-410C-B55D-22679F2BBBBC;2023-02-14T03:27:52Z;2
      ClientTokenSignature: 27EC986B9A5D1D4FD39106B47685574C0662591063701CBF67D49A74D01E8F379FD085A49ED8113B78A93CDA73B9E60852DE84734201CDA5D5D69C71ED93F91DBF48BACEB38BFB400A58F6792C65AA47599F5D508DB0531C0AD0B5ED516EBCBB6D29EDD9E12EFE4973CA524BDFEBAAA38947A7B710791FFD5253BE281E274B9D8E48E20162E834ACEE576CC19D2722D615904F45B42517D7A7BB0F4D7C558A6CEF948F22E2E717F17EAB2B0BA634307FFF019BA8A97B80F8E93752922A9F53F0A731FB3C82A113FC5116B5E47CCA373D9E1BA53B07D6CE9B68DAFFF9301D6D5B2C95D8AA86D78967C93FF39976300F4393F47C0DBE8FFCF14117EC32D3911248
[+] Received encoded response from server for policy {82eb86df-7150-4f30-857f-05e812457af2}
[+] Successfully decoded and decrypted secret policy
[+] Found policy containing secrets:
      ID: CHQ20002-CHQ0000A-6F6BCC28
      Flags: RequiresAuth, Secret, IntranetOnly, PersistWholePolicy
      URL: http://<mp>/SMS_MP/.sms_pol?CHQ20002-CHQ0000A-6F6BCC28.2_00
[+] Adding authentication headers to download request:
      ClientToken: GUID:258359A4-228E-410C-B55D-22679F2BBBBC;2023-02-14T03:27:52Z;2
      ClientTokenSignature: 27EC986B9A5D1D4FD39106B47685574C0662591063701CBF67D49A74D01E8F379FD085A49ED8113B78A93CDA73B9E60852DE84734201CDA5D5D69C71ED93F91DBF48BACEB38BFB400A58F6792C65AA47599F5D508DB0531C0AD0B5ED516EBCBB6D29EDD9E12EFE4973CA524BDFEBAAA38947A7B710791FFD5253BE281E274B9D8E48E20162E834ACEE576CC19D2722D615904F45B42517D7A7BB0F4D7C558A6CEF948F22E2E717F17EAB2B0BA634307FFF019BA8A97B80F8E93752922A9F53F0A731FB3C82A113FC5116B5E47CCA373D9E1BA53B07D6CE9B68DAFFF9301D6D5B2C95D8AA86D78967C93FF39976300F4393F47C0DBE8FFCF14117EC32D3911248
[+] Received encoded response from server for policy CHQ20002-CHQ0000A-6F6BCC28
[+] Successfully decoded and decrypted secret policy
[+] Found policy containing secrets:
      ID: {CHQ0001B}
      Flags: RequiresAuth, Secret, PersistWholePolicy, Compressed
      URL: http://<mp>/SMS_MP/.sms_pol?{CHQ0001B}.2_00
[+] Adding authentication headers to download request:
      ClientToken: GUID:258359A4-228E-410C-B55D-22679F2BBBBC;2023-02-14T03:27:52Z;2
      ClientTokenSignature: 27EC986B9A5D1D4FD39106B47685574C0662591063701CBF67D49A74D01E8F379FD085A49ED8113B78A93CDA73B9E60852DE84734201CDA5D5D69C71ED93F91DBF48BACEB38BFB400A58F6792C65AA47599F5D508DB0531C0AD0B5ED516EBCBB6D29EDD9E12EFE4973CA524BDFEBAAA38947A7B710791FFD5253BE281E274B9D8E48E20162E834ACEE576CC19D2722D615904F45B42517D7A7BB0F4D7C558A6CEF948F22E2E717F17EAB2B0BA634307FFF019BA8A97B80F8E93752922A9F53F0A731FB3C82A113FC5116B5E47CCA373D9E1BA53B07D6CE9B68DAFFF9301D6D5B2C95D8AA86D78967C93FF39976300F4393F47C0DBE8FFCF14117EC32D3911248
[+] Received encoded response from server for policy {CHQ0001B}
[+] Successfully decoded and decrypted secret policy
[+] Encrypted secrets:

NetworkAccessUsername: 8913000064D249305B8266227218CBE376B67FE685ED1D715E7C6489983A5A3DE9D914FF79B43B024131BFDE140000001E00000020000000036600000000000046E17A720BE9885BB2526FC8BF1CB2ED7C76C72B47C301296CFD47689195FFCA6E0068002E00

NetworkAccessPassword: 891300001CC39415D7C320C3E5C70389C8B1F460A13E883C1FE90371C3F7A0C7D06C29F2799B83130B29469E1400000012000000180000000366000000000000BA15CC07915838C59300839D5D82951E82C884DC74BF0A880000

NetworkAccessUsername: 8913000064D249305B8266227218CBE376B67FE685ED1D715E7C6489983A5A3DE9D914FF79B43B024131BFDE140000001E00000020000000036600000000000046E17A720BE9885BB2526FC8BF1CB2ED7C76C72B47C301296CFD47689195FFCA6E0068002E00

NetworkAccessPassword: 891300001CC39415D7C320C3E5C70389C8B1F460A13E883C1FE90371C3F7A0C7D06C29F2799B83130B29469E1400000012000000180000000366000000000000BA15CC07915838C59300839D5D82951E82C884DC74BF0A880000

NetworkAccessUsername: 891300007320B8D45650FD2FBF64407F306FAEBB2A766571413FF7DE2C8BA3CF6BAD67D5B1A27F8FC72183CD14000000160000001800000003660000000000008708F190A4EB060B4E4DA7BD221FA6A68C202A321C478588000000000000

NetworkAccessPassword: 891300004B1D3E6F731C2C756A95843455E38C233C13AFAC476E1B5376F1CA9546CD4F2C9835C60D0F70367314000000120000001800000003660000000000003F18FFBB53990E56B47EE9A62DC7B0BE530E99B0472513347200

TS_Sequence: 891300009865493696F8E94365C5D66FF222CCC52C14320A7D27B37A4F2D9D8E7E2CA4718FEF21F7E4C7AC0714000000480A0000500A0000036600000000000073607D4D2DC9A64DB141B17361518218CE59F7699F4C6B2D003348EFB500E1F50D1191CB4912543CF9E21F27AEEC5D8453007AFA7C455C9F8D25813E7F4B37FB115729E30DB3E96CA69A0AFE99DE86DBC2622D5DF2FAEE462D109FA5DA188F819682842DFF01781C563CD8342010CB23F632C7622B6E0660C15F703B8D7DF3A6FBD65ACD2FA4E48977F82AA7263B170138ED91E6C6443B2C8E85DE7BC476B3C0F5B8C2A98AE08E2C2E2DF0103747F4F3FA253A2F19A93CFA16D810ECA54667A160D592F9650F8DFD810DE823AAB3AEA0C6FC25BC7B24A71B3B5F830A9874220DB879F76350AACFD6957207F63B4B9943AE33B138D9D7B537531A68382CE9A5DBA6AD5990DC23500D11843F7C8774557F2A80650B316B94F46BC10AAAA8FDA8E9CE435868B04721DBFD73B24358F7E38A1C0226F0C10F63F5A887A229C82D9F714CE3AC0680DF8E2FE3D77AB0E70B3B44A3A7AEA546D1187B505BCDE8235CC21C6B86E72861CE84BBE236C3C89E0C8AFF60C31AC527B8226E5CAE174F460A1FCBAE83ABB99AD617890BBF4D4D3D6364632B5C927CF66AD51015E96EE28914BC765C8551F81D5412430AFFA9353BDE3E2744F35DA5530B7BB8A76BC4EBAD300C7B97DBE8DFB64C255C195E93AB446C453070E0345C77DE61CE0601D1A64FE293BE6179A344B25744AFEE40F5B64E8D3C6E9D65E61F3A4E8C8E68264A8E2821526291DC70AC21A73FFC60A363F9FB3B2C1B40620CF4470D6CF69AE969EE911BB9015CC2ABB20375F4F7875BABCB421725BC312B4FF0CE73D268F2BA96430E3BF53E55BF5C4B7CB4335E5DB7E2B4E015BE7FFE64B8798478D6B210B92D20CB937294BBE3CB09121208E0A55E32DA6020658AEE74E6D89A00261A260D4827E91FCC0D7FD982BF538A72A974213FF915F4C632E2B168D2AD1DE5A64E3CB4D339E4390816C2D1611F2734AE255F4BDA7DE993C3EECCEDD31CD343C91F633867F16953A029EDC0462C14A45D591F1C024F747E2893358E3AF85C9B3926E73486E16596B3E7CCC55EE19664281A29281B0A6DA9A57F5B313A691246EBDF209BF569E88CD3AFD1BA37F63920D55564281B07FFF027E0E9604EB63B31688CC8816249AB00B2397A72F57E40E7F951333123D0BE955B76B0906950950FFAF242DA7A2FD2369FF8DBD899E77D4B2ED4105BA613A8C6C040CBEAC97EE1E5AA257D5F7746C9DF0B342029D282A7C0915E08B5F45199AFFCC5FBD7D626BE8D774105D9C05091604C69F9EAAB74E1940F5F66FF90BB4F290DD45BC9FCB7B5678735D2B0922F250F4285E124B92424FC76FC0274C5CC18EBF1F85861DB671889480A4B44E70314EF801B4E5E4034A26C3C12C15285CF3F998D1E2FB8BE2727478E41D9567DABEFF519BE120775C937A40A487A6529BADBEC41AFB4532AF54E1FB97AE39BBB2430E2684AFA7F5F46975DAAD7D5C175F64A4BF2A3426E4FD17EDDA033029273278169B4DC6445974305989FF59522F635CA4C85826C2BEE25361F93FE9C92BE2DC709A5EB5677E54D04139B10534084E98D32C345FAA1E1CCE0BDFC7CD109CE8245D4125997ABEFE650EF5424875571E307C2CBB283224E4873685BFA25C7487DE9A5309B730B9396CD7B7A4223F679B868E1F4B91A374DBBD3AE343057467181594950BC9C3C490501E6187B628087C182F7E5CD789CA63F7B741E616200D0E9DAD462358AE1D235AC7BCED4040EAF40AE6510A564C230A4A70F0135EF5DFB301F3A41ABF5A4E50451EA49261ABAA79EE7CB673E52A31C3E2ADD2BA41EBC74AE952EB46D0548EAC6A1CB26DB89358CD2D2070ACB0CDADEC50C3B469D2141FDD8A512ECB112A2B19600A397F7363C87EAB79B9184415414D23EE24AA368CFC81018F9B8D96BB7C31EDF0DC5B182ACC3D7BAD9159347646E4A5744C65860E6D6F498C5C6BA0CB3DEBD9FD7303FBFE6C939357F271B614A1BA798C8E970778E2B8F8769323F255CA8A65E9F2EA8E3D3E0BD0DE02FE0D39D3540788680981F8AA2031E3268D059250F808CAFF79B47F391E7D45C0A59CFD37F9B87AC18EB99D273C740E2E22F14425446ECD0230C3008035815B61E46E335B0CA3E0D8E5412C7F03B1FC7F55C0A0ED4EF57F10C589C52452E491B8C2036C334259709F91E1C2C3FEFDCCBA28EAADD88EE5E54D1B9BCEC59ADC85B0E630404E8C12B8C7944C01B648D60295E5F682BC04482E07B381547E6916DBC446DF3E7797000C8ADCC9ABA57846FBA8038EFF15B203A56AE4E1098AA6C04F84E7E36368A7CDEDE35272F010AFB643479E9982AF700AA4B16FB8812D759E45A3E1914EDBEF72DF1F74BDB0C9B5497F149E047B73BC7EC42BE173017C45F01BFB64133D3F2FF47BC620CDB5F0BD8AD6C03920ECC76596FC4A7A6EB6BA462EAF781C75992B2DB1C89EA05527B9222126DFEFE06E79BE77485BE7E90CE7731B674B939AD1CFD0A489C2CFF3DD64FE73FA02ADC32303183DD122141B909DA29F363C22022A7050FD63E3CDC16A518FF3728906394A5EE9E32330A47BF69B69E59FC1CFF3DF50D0861A58E465EB594F80DC9D301CA119347368E0889646C3A892ED5E8B970BA1268FF92D7444A8B4B05C830E8857ADC138AB3B3B2C043417F8773B78DB5B19DFE1A2AA9D63867B58CAF1C9020820B3AC181FBD93F6708FFD03440A5E25B5CF292B63B57693C139B84FD48CA8C15360BA9E570296508F07C045C4B6752DC77771DEDC62ACC3DC307FB03C0B321B97319A1D14FDC668EE9F7E9032CF9BB127F19E3631246B881D73E60DD9E0671BD2FDE1AEF0C277BA382235955FB8B8CF53B2E849006D1D0474C84647DBB1304E9761306C430CD895AB4CF1508FA714A677066AE4959F456257E512083EB2A4E314161E7D7EE20926AAE67C613D68E512C742CA26A576EBA083C75CA5BD4BE321ED28C987CC194613D7ADCC518F30DBA8BC7E4D30C4C6A1FCAAF289DCCBED55DD42198C48E980CA6548AA1F3321698B92C68E4243489389F34D93D9EFFCE6D4FBA91040BE1C1766DD36EB7B5661E53A79828D0105D05A19EC198EAFB32DC34F6A8C7755F7B08CB65D995E925FFE2E64DB90AAEE773FAF2BB7FF000FADC4A973F8076AB141799AB4488066FE9D4C5E425AC01299CF13849EB41A63F3E10C5AA01D92689F8AAF1B407C716B03DC0540067B3150D871A2FC3D0AFD18D80AC1817B4E1C1DD5CF747DA25C5B1AFE761707F2D990D5CAF867DDBB2AAFAA396F2DA5E524D4E813E3032312592C7DAA03C6864FE2ACCC9EEF257CB85F90DC1D772DFE08100FE29066D79B5374A4A60BB956851CB6598A93842B089D324DAFFA94BDD5C0EC0E4B1A743E6ED8E1CDD8D135F4FB80341A781BB2E210895B3784F687F6FAA114853A00BFFD3C89D10735CFBA85C9B0AEF104ADB9CD3F05E89C66F45AD7009BCE5A97784E8E441E2B832694D11092698EECA6AC1870FB3CBAE5BCD3D674F8D1A3B7634E0D847FEE6683A2594CFBF71377D7C7A2DFC9691BFFE5768E103A0CE541255A22DD6448126C7548F3FB1775761035DDB1FADF28B1981F36F79102116B265665484FCF15F4F3589C1E0DF6B694E6C8BAA57B01F60DB7CE35112073B81FEDF98841ABC194681FB6619BA7A0E10D948104E2AD3C5D5601E47A6ED220EE95BB162E4D7A94EDCDD2E582346F522B82F371A2DDB0202C9F74F1AC848DB536E66A028A4466A76630FFDB6C323B8EE7872

TS_Sequence: 891300009865493696F8E94365C5D66FF222CCC52C14320A7D27B37A4F2D9D8E7E2CA4718FEF21F7E4C7AC0714000000480A0000500A0000036600000000000073607D4D2DC9A64DB141B17361518218CE59F7699F4C6B2D003348EFB500E1F50D1191CB4912543CF9E21F27AEEC5D8453007AFA7C455C9F8D25813E7F4B37FB115729E30DB3E96CA69A0AFE99DE86DBC2622D5DF2FAEE462D109FA5DA188F819682842DFF01781C563CD8342010CB23F632C7622B6E0660C15F703B8D7DF3A6FBD65ACD2FA4E48977F82AA7263B170138ED91E6C6443B2C8E85DE7BC476B3C0F5B8C2A98AE08E2C2E2DF0103747F4F3FA253A2F19A93CFA16D810ECA54667A160D592F9650F8DFD810DE823AAB3AEA0C6FC25BC7B24A71B3B5F830A9874220DB879F76350AACFD6957207F63B4B9943AE33B138D9D7B537531A68382CE9A5DBA6AD5990DC23500D11843F7C8774557F2A80650B316B94F46BC10AAAA8FDA8E9CE435868B04721DBFD73B24358F7E38A1C0226F0C10F63F5A887A229C82D9F714CE3AC0680DF8E2FE3D77AB0E70B3B44A3A7AEA546D1187B505BCDE8235CC21C6B86E72861CE84BBE236C3C89E0C8AFF60C31AC527B8226E5CAE174F460A1FCBAE83ABB99AD617890BBF4D4D3D6364632B5C927CF66AD51015E96EE28914BC765C8551F81D5412430AFFA9353BDE3E2744F35DA5530B7BB8A76BC4EBAD300C7B97DBE8DFB64C255C195E93AB446C453070E0345C77DE61CE0601D1A64FE293BE6179A344B25744AFEE40F5B64E8D3C6E9D65E61F3A4E8C8E68264A8E2821526291DC70AC21A73FFC60A363F9FB3B2C1B40620CF4470D6CF69AE969EE911BB9015CC2ABB20375F4F7875BABCB421725BC312B4FF0CE73D268F2BA96430E3BF53E55BF5C4B7CB4335E5DB7E2B4E015BE7FFE64B8798478D6B210B92D20CB937294BBE3CB09121208E0A55E32DA6020658AEE74E6D89A00261A260D4827E91FCC0D7FD982BF538A72A974213FF915F4C632E2B168D2AD1DE5A64E3CB4D339E4390816C2D1611F2734AE255F4BDA7DE993C3EECCEDD31CD343C91F633867F16953A029EDC0462C14A45D591F1C024F747E2893358E3AF85C9B3926E73486E16596B3E7CCC55EE19664281A29281B0A6DA9A57F5B313A691246EBDF209BF569E88CD3AFD1BA37F63920D55564281B07FFF027E0E9604EB63B31688CC8816249AB00B2397A72F57E40E7F951333123D0BE955B76B0906950950FFAF242DA7A2FD2369FF8DBD899E77D4B2ED4105BA613A8C6C040CBEAC97EE1E5AA257D5F7746C9DF0B342029D282A7C0915E08B5F45199AFFCC5FBD7D626BE8D774105D9C05091604C69F9EAAB74E1940F5F66FF90BB4F290DD45BC9FCB7B5678735D2B0922F250F4285E124B92424FC76FC0274C5CC18EBF1F85861DB671889480A4B44E70314EF801B4E5E4034A26C3C12C15285CF3F998D1E2FB8BE2727478E41D9567DABEFF519BE120775C937A40A487A6529BADBEC41AFB4532AF54E1FB97AE39BBB2430E2684AFA7F5F46975DAAD7D5C175F64A4BF2A3426E4FD17EDDA033029273278169B4DC6445974305989FF59522F635CA4C85826C2BEE25361F93FE9C92BE2DC709A5EB5677E54D04139B10534084E98D32C345FAA1E1CCE0BDFC7CD109CE8245D4125997ABEFE650EF5424875571E307C2CBB283224E4873685BFA25C7487DE9A5309B730B9396CD7B7A4223F679B868E1F4B91A374DBBD3AE343057467181594950BC9C3C490501E6187B628087C182F7E5CD789CA63F7B741E616200D0E9DAD462358AE1D235AC7BCED4040EAF40AE6510A564C230A4A70F0135EF5DFB301F3A41ABF5A4E50451EA49261ABAA79EE7CB673E52A31C3E2ADD2BA41EBC74AE952EB46D0548EAC6A1CB26DB89358CD2D2070ACB0CDADEC50C3B469D2141FDD8A512ECB112A2B19600A397F7363C87EAB79B9184415414D23EE24AA368CFC81018F9B8D96BB7C31EDF0DC5B182ACC3D7BAD9159347646E4A5744C65860E6D6F498C5C6BA0CB3DEBD9FD7303FBFE6C939357F271B614A1BA798C8E970778E2B8F8769323F255CA8A65E9F2EA8E3D3E0BD0DE02FE0D39D3540788680981F8AA2031E3268D059250F808CAFF79B47F391E7D45C0A59CFD37F9B87AC18EB99D273C740E2E22F14425446ECD0230C3008035815B61E46E335B0CA3E0D8E5412C7F03B1FC7F55C0A0ED4EF57F10C589C52452E491B8C2036C334259709F91E1C2C3FEFDCCBA28EAADD88EE5E54D1B9BCEC59ADC85B0E630404E8C12B8C7944C01B648D60295E5F682BC04482E07B381547E6916DBC446DF3E7797000C8ADCC9ABA57846FBA8038EFF15B203A56AE4E1098AA6C04F84E7E36368A7CDEDE35272F010AFB643479E9982AF700AA4B16FB8812D759E45A3E1914EDBEF72DF1F74BDB0C9B5497F149E047B73BC7EC42BE173017C45F01BFB64133D3F2FF47BC620CDB5F0BD8AD6C03920ECC76596FC4A7A6EB6BA462EAF781C75992B2DB1C89EA05527B9222126DFEFE06E79BE77485BE7E90CE7731B674B939AD1CFD0A489C2CFF3DD64FE73FA02ADC32303183DD122141B909DA29F363C22022A7050FD63E3CDC16A518FF3728906394A5EE9E32330A47BF69B69E59FC1CFF3DF50D0861A58E465EB594F80DC9D301CA119347368E0889646C3A892ED5E8B970BA1268FF92D7444A8B4B05C830E8857ADC138AB3B3B2C043417F8773B78DB5B19DFE1A2AA9D63867B58CAF1C9020820B3AC181FBD93F6708FFD03440A5E25B5CF292B63B57693C139B84FD48CA8C15360BA9E570296508F07C045C4B6752DC77771DEDC62ACC3DC307FB03C0B321B97319A1D14FDC668EE9F7E9032CF9BB127F19E3631246B881D73E60DD9E0671BD2FDE1AEF0C277BA382235955FB8B8CF53B2E849006D1D0474C84647DBB1304E9761306C430CD895AB4CF1508FA714A677066AE4959F456257E512083EB2A4E314161E7D7EE20926AAE67C613D68E512C742CA26A576EBA083C75CA5BD4BE321ED28C987CC194613D7ADCC518F30DBA8BC7E4D30C4C6A1FCAAF289DCCBED55DD42198C48E980CA6548AA1F3321698B92C68E4243489389F34D93D9EFFCE6D4FBA91040BE1C1766DD36EB7B5661E53A79828D0105D05A19EC198EAFB32DC34F6A8C7755F7B08CB65D995E925FFE2E64DB90AAEE773FAF2BB7FF000FADC4A973F8076AB141799AB4488066FE9D4C5E425AC01299CF13849EB41A63F3E10C5AA01D92689F8AAF1B407C716B03DC0540067B3150D871A2FC3D0AFD18D80AC1817B4E1C1DD5CF747DA25C5B1AFE761707F2D990D5CAF867DDBB2AAFAA396F2DA5E524D4E813E3032312592C7DAA03C6864FE2ACCC9EEF257CB85F90DC1D772DFE08100FE29066D79B5374A4A60BB956851CB6598A93842B089D324DAFFA94BDD5C0EC0E4B1A743E6ED8E1CDD8D135F4FB80341A781BB2E210895B3784F687F6FAA114853A00BFFD3C89D10735CFBA85C9B0AEF104ADB9CD3F05E89C66F45AD7009BCE5A97784E8E441E2B832694D11092698EECA6AC1870FB3CBAE5BCD3D674F8D1A3B7634E0D847FEE6683A2594CFBF71377D7C7A2DFC9691BFFE5768E103A0CE541255A22DD6448126C7548F3FB1775761035DDB1FADF28B1981F36F79102116B265665484FCF15F4F3589C1E0DF6B694E6C8BAA57B01F60DB7CE35112073B81FEDF98841ABC194681FB6619BA7A0E10D948104E2AD3C5D5601E47A6ED220EE95BB162E4D7A94EDCDD2E582346F522B82F371A2DDB0202C9F74F1AC848DB536E66A028A4466A76630FFDB6C323B8EE7872

[+] Encrypted hex strings can be decrypted offline using the "DeobfuscateSecretString.exe <string>" command
[+] Completed execution in 00:00:01.1159610
```

Use known machine account credentials to create a new device record and request policies containing encrypted secrets from the current management point:
```
.\SharpSCCM.exe get secrets -r newdevice -u chell$ -p P@ssw0rd

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Created "ConfigMgr Client Messaging" certificate in memory for device registration and signing/encrypting subsequent messages
[+] Reusable Base64-encoded certificate:

    308209D20201033082098E06092A864886F70D010701A082097F0482097B308209773082059006092A864886F70D010701A08205810482057D3082057930820575060B2A864886F70D010C0A0102A08204EE308204EA301C060A2A864886F70D010C0103300E0408DCDE374D63DC7FBE020207D0048204C87E12B78C1B97F16A7A1D6FDFAC47EFBB6BDAACA1B3AA7AA80B3BE132A39DB94228C6A0FC53205D2D2775C910FA0CBDD69E651F95C73957264E31C1F590B03F038F5509CFE64F7671C5BA21978D15BF909428E755F4B3E6A54315820354995D09637CF07EAB35E1D9EEC3B14D1F777D326DA2E755C723AFF685093D3D439EF4D122484698FD2ED110CCA38635F04DE8A0035FB7B62E7100D7DCD5AAF30E6E399BC41F8AC0BED44A273F574F06C379E49475F199969D16C42FCAE9427C9916814E4998683EE9B7BDE2A775855DE1CDAE5140972F61E64A7C44A6CC3B9B62AEB3477B39C8DBCBB0F6BA1F34F39C4C750EFE1BD0A0B2D048399C2E3738FC86DFC946920124C845F087DA685CE8CA419B41BCFA3167E4A0B9A83EE384D539A41853B8EB049077A362555D6D9ECB5963CE2963943BB7FC15DD3FDBBA3D103E492F687A9D5AB96195FCD383202DC25B25E1AEEF1EE8EAA4343D169E69D79C8EB312EEBCFEC5F237C481C1D6BF7FF3B181F2F5A4FB9E009B7EF0B5A11C16B364DCF64AD0D0BCA92E957C2643E33946776A762D2A5EA4F579CD8212CABA094E807293564710A7932C01E4E7A16B7CA00A355727FDE4019D68B6FBF00BACDE72AAE7639ACEDC91CBA525CDB414B6E174B4204BDBC66ED7A85FECC7CECF2B053B2A879F41D5C500EC449C2B729BD0175B818200BBD325B26843FC689C8F1F4DFA23DA603C6B139640EF37D12D6106245B9BD658507911A726E8ED1912094D4BADB4F0E7B43BAA5E8A8571C627A9A5351FAE8358CBE4B247425A03835091B5B9BEC6500FB5B1A635F9675FC4DFAB22D7D10EE73FCA1F3EBF2F8457C687A2A6206E381E3F43B129D95043AB612EFC5DD7839BC28FA74DE9E8DE073908768BA401614C1A767AE9C56BAED2937E4FF6A6457E4B256B2B7073F2A30D8597BA464A2B89A9C5D75E5E6906F0FF1234E8DED8D276EB4B309B2E99C0C76F35A70D1745B48DEB037A30A3D44FCB0BC9E6C6006BC86B570EEF119F56054BA36C5C5AA6B637956CF323B6AFF5EAFE08CB7FF33903DB1507EB6EBD9777E1AA3801F4B04CB2D9ED0F1A0348BBB994F8BE3DF73DCD17BB1B5784374196BE342C5433A20A05407CF3A14C385098E1C61F17DDFFD492F2C68FE2FCD38A516C6CBB35F6F3301D3736C7A23CB1DD8D384C7900F22C068CA4A7A0CEC3FD753F0C5095BFA510288C0EA3282FC2DF009D19D532C1543F76F77F2CAED7BAA01A367F15DBBCBCD0324FCFF5375B8B63D0E83D62CEAAA3FD55CD6020BA6363985A7539A084E6D721F343C0B4AC1DDE140D0AEA0CF23FD105C1EE39CD299ABBBAE313DAD71CAA1177F585E3D3ED09FB91A3DAFC883B54A84480F3BF49B470039C1B0284AC2D1699B38952284E79BAA6B08480F2E34E7649E6D8D582EE0C88CBE0675C9F24E4026718BEC3776B02AD2AE437343D165E227578662B3EE900E42496251A43FD2C289B530F93B094A88CD4A422CF0B1A8A9804E1CAC4E66F9681C7B464D626480A8B2032F96A66225E2707BCAFF5556A86B40EE41D855E2F1298712EDB4B46DD1F1B86809654ED414FA0591E881E7D97E587547515B69589FF2C440C83AB5B5149919F8B01CC13858246FA75C36D90C383BAE2999C8D26658D5BBDC543C72D84A42A581470EFDB207D8C312B488950D9655EF27E49030B93247EE6822089F6FA459EB9C4928E56745CE68776AB7DD42D9D3945B555BF3174301306092A864886F70D0109153106040401000000305D06092B060104018237110131501E4E004D006900630072006F0073006F0066007400200053006F0066007400770061007200650020004B00650079002000530074006F0072006100670065002000500072006F00760069006400650072308203DF06092A864886F70D010706A08203D0308203CC020100308203C506092A864886F70D010701301C060A2A864886F70D010C0103300E04083A469A884FDC2CCB020207D080820398E11109C598A28355317856DDBC90A42554E65958A055A4E6EFBBA7B0CBA415A44CDD5B0E3CB1CBBB6A1B3AA4FB70EA915E5721C86F36F6D642EFA4444F0849D24B1C7383A8CE03700DF01C6B60F1D8258B2B91AFF69C5C3C0B85F39E1E8793316B4F3209F8F72A4B68A7EECF9F31CAE88101FF91DD9464876FDAF97342294117ED24B2D38C74BCCB4886469CED3D2DAE84C40FDAFA2772FBDAFA4B5A7920494060BB5F8A30B270C6D9E73A1A269717F5FC307A19698FF57488BD3018D537C0AF0E744E3AB6F077EA9977961B83E6E1310064F1E5A0BDA0CC2ECC252604F4EB459D2218C871C271CA672EACB46DA070A2B01EB1E7D33E097A6714B8BA714429298099B6B4BADBC5DAF0277372B416DFA8F44D3EF5BA3E6D4E79EC86E53B8D252A016DD290DAE8379D8BE3826BD029B0A8076716AE1106BFF6987952C3385782E608DB58F8FA3F4FF63D2629584CD4154C36E3D58A491C28A37B13DD140D49B59436C21ADC0DFE9BFDECA9A070332254276194589CB0D55592E971C966B949DEB7B51DA7AD184B70C98BAFA618272B761BBC524F1FE5AF4B55D1881C971DADD613A266DD8A58BEBBE6019CB55DD49671D74D4E894AB10F61F3CFD25E5F1432DFD492598916AF223436E9E64CE42887F72BF99C7760A682A2A546019A6E996D38E91FA5D7B3CE7C198967F8D8F2464A66597DA39AA63E98D80CA35FC2C6E5DF23A7EE2AB8B2EDA70A1E2FD66DEC07EC36DDF2F65651A0030BFBC611FB7A0A797D5FED3A57CF7FA445FCE4D414200CAEF50B1611318E83209748BB1A440B878CF083178E9FDB4F68C47AAA20458ACD36AC27323AA28203083926D8FDFBECFC223877DE7EFBDEEE5F2CC32940489A41FF4B30EC1255EA769FC0F0DC87A92CDC41E1C686D8B0A48F024E4F2BD2C8EE62662600D5EF9EED6454A36A7A45C1F8E19EB82F6F4322CFDAF599268370D176B5A0371A3D4AA54636F8D1FDC5628D108E59BB16677FB692836F0520C8A66F3C30F7C7C814C91DD335A2D01D0B64EACB8394C079B21333F38CD7D57FFD3DD281D63527AC97CAC8C329C1103B352DE1C158AA6931CFFCB044B735DF94440B748B8EE97DAE258270BEC7CC6437F6EF835F425BE9B927EEB295A5909E91E9E704D1720B919F94DA3D9F34D3BF64BF89476E9E84973C81E960F54679523F1E052D7972262A534032A2C13C99244883D768DED73D8AF2EF9D18DD03621E2385BE5A1C2B7636DC4C340BAB14A264B0CDEFB7C9E5649830E6197D87BD8EF8A68762F53CA019C9CEC0F7FF2B3FA74B3D303B301F300706052B0E03021A04140FB6780B919446B100CE2756E8DBFAEA91B226D70414BB76E2720F0DBA1C569A4CBDFF61EC04D6E952F7020207D0

[+] Discovering local properties for client registration request
[+] Modifying client registration request properties:
      FQDN: newdevice
      NetBIOS name: newdevice
      Authenticating as: chell$
      Site code: PS1
[+] Sending HTTP registration request to ATLAS.APERTURE.SCI:80
[+] Received unique SMS client GUID for new device:

    GUID:001B2EE1-AE95-4146-AE7B-5928F1E4F396

[+] Obtaining Full Machine policy assignment from ATLAS.APERTURE.SCI PS1
[+] Found 43 policy assignments
[+] Found policy containing secrets:
      ID: {476d6ebb-a33a-4c88-8f72-1899d8c7a41a}
      Flags: RequiresAuth, Secret, IntranetOnly, PersistWholePolicy
      URL: http://<mp>/SMS_MP/.sms_pol?{476d6ebb-a33a-4c88-8f72-1899d8c7a41a}.2_00
[+] Adding authentication headers to download request:
      ClientToken: GUID:001B2EE1-AE95-4146-AE7B-5928F1E4F396;2023-02-14T03:14:17Z;2
      ClientTokenSignature: 7D76BC7F7283542537552724EF5F3A4A344D9A8B6D42D0562AE800B4C7587E463192B3F960CB9A72933C4382CE26EE1D70463C7750618B290F1700271D22CD444A5A478B6D58E37F6B4362199DD32CC9B1E002E7D7A7A28E37FEE5A882B0F848DE5BABDB1472E9C773E4B377ECEF6AA3529DDEDBE90382192291598C9435090BD33C70CA40C306BC6DA807B362FF0E77B2FA2BFF71653DAC48B8CC7B2C6E980C86C1DF14396A72FDBDCBC1AA249EB47322170A02B80075360619DB074AEF59E5B63B96B937A7602DE43AA54E626B42FE7BE2BB972FDA7FFA809DA082ADC550FA59B8F603F4FDB817CF45684DA82B639C7CCD31E263AC1570FE6BC49C683AFF7B
[+] Received encoded response from server for policy {476d6ebb-a33a-4c88-8f72-1899d8c7a41a}
[+] Successfully decoded and decrypted secret policy
[+] Encrypted secrets:

NetworkAccessUsername: 891300001AB010C62C5552206B4A7E3C1EFB9A02CE6C44995ED85E1F865C435A4F565916CC1325040532032D140000002E000000300000000366000000000000767FFDADBF747124E8AEA4756C063BBD6F62693394D2B9618E67A1E64580126C0F799BB7FAFC54ED265475DCDC65FE307C534D532053

NetworkAccessPassword: 89130000EC0960EAB206912DEE19915706CC742ACF06703B81FC410F4EDAB3D488051C826677E9CAA0A93C7A140000001200000018000000036600000000000043621A84451F6CA42A2E3EB00D7EC8BB503AC52767BF0857E801

NetworkAccessUsername: 891300001AB010C62C5552206B4A7E3C1EFB9A02CE6C44995ED85E1F865C435A4F565916CC1325040532032D140000002E000000300000000366000000000000767FFDADBF747124E8AEA4756C063BBD6F62693394D2B9618E67A1E64580126C0F799BB7FAFC54ED265475DCDC65FE307C534D532053

NetworkAccessPassword: 89130000EC0960EAB206912DEE19915706CC742ACF06703B81FC410F4EDAB3D488051C826677E9CAA0A93C7A140000001200000018000000036600000000000043621A84451F6CA42A2E3EB00D7EC8BB503AC52767BF0857E801

[+] Encrypted hex strings can be decrypted offline using the "DeobfuscateSecretString.exe <string>" command
[+] Completed execution in 00:00:08.6990235
```

---

# get site-push-settings
### Description
Get automatic client push installation settings from a management point via WMI

### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
SharpSCCM get site-push-settings [options]

Options:
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect
                                              to (default: the current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1) (default: the site code of the
                                              client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  -?, -h, --help                              Show help and usage information
```
### Examples
Get automatic client push installation settings from a management point via WMI:
```
.\SharpSCCM.exe get site-push-settings

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Fallback to NTLM is enabled
[+] Install client software on the following computers:
      Workstations and Servers (excluding domain controllers)
[+] Automatic site-wide client push installation is not enabled
[+] Discovered client push installation account: APERTURE\cave.johnson
[+] The client installed flag is not automatically cleared on inactive clients, preventing automatic reinstallation
[+] Completed execution in 00:00:01.8961712
```

---

# get users
### Description
Get information on users from a management point via WMI
  
### Requirements
Permitted security roles:
  - Any (SMS Admins local group)

### Usage
```
SharpSCCM get users [options]

Options:
  -c, --count                                 Returns the number of rows that match the specified criteria
  -n, --name <name>                           A user to search for (returns all users with names containing the
                                              provided string)
  -o, --order-by <order-by>                   An ORDER BY clause to set the order of data returned by the query (e.g.,
                                              "UniqueUserName DESC") (default: ascending (ASC) order)
  -p, --properties <properties>               Specify this option for each property to query (e.g., "-p Name -p
                                              UniqueUserName"
  -v, --verbose                               Display all class properties and their values
  -w, --where-condition <where-condition>     A WHERE condition to narrow the scope of data returned by the query,
                                              including escaped backslashes (e.g.,
                                              "UniqueUserName='APERTURE\\cave.johnson'" or "UniqueUserName LIKE
                                              '%cave.johnson%'")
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
Query the current management point for users where the name of the user contains "cave":
```
.\SharpSCCM.exe get users -n cave

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |

[+] Querying the local WMI repository for the current management point and site code
[+] Connecting to \\127.0.0.1\root\CCM
[+] Current management point: ATLAS.APERTURE.SCI
[+] Site code: PS1
[+] Connecting to \\ATLAS.APERTURE.SCI\root\SMS\site_PS1
[+] Executing WQL query: SELECT * FROM SMS_R_User WHERE UniqueUserName LIKE '%cave%'
-----------------------------------
SMS_R_User
-----------------------------------
AADTenantID:
AADUserID:
ADObjectCreationTime: 20230103144431.000000+***
AgentName: SMS_AD_USER_DISCOVERY_AGENT, SMS_AD_SECURITY_GROUP_DISCOVERY_AGENT
AgentSite: PS1, PS1
AgentTime: 20230124231501.000000+***, 20230202181130.000000+***
CloudUserId:
CreationDate: 20230124231504.853000+***
DistinguishedName: CN=Cave Johnson,CN=Users,DC=APERTURE,DC=SCI
FullDomainName: APERTURE.SCI
FullUserName: Cave Johnson
Mail:
Name: APERTURE\cave.johnson (Cave Johnson)
NetworkOperatingSystem: Windows NT
ObjectGUID: Can't display UInt8 as a String
PrimaryGroupID: 513
ResourceId: 2063597575
ResourceType: 4
SecurityGroupName: APERTURE\Domain Users
SID: S-1-5-21-3371398565-414029199-3966136581-1103
UniqueUserName: APERTURE\cave.johnson
UserAccountControl: 66048
UserContainerName: APERTURE\USERS
UserGroupName: APERTURE\Domain Users
UserName: cave.johnson
UserOUName:
UserPrincipalName: cave.johnson@APERTURE.SCI
WindowsNTDomain: APERTURE
-----------------------------------
[+] Completed execution in 00:00:00.8389530
```

---

# get site-info
### Description
Get information about the site, including the site server name, from a domain controller via LDAP
  
### Requirements
Permitted security roles:
  - DOMAIN\Authenticated Users

### Usage
```
  SharpSCCM_merged get site-info [options]

Options:
  -d, --domain <domain>                       The FQDN of the Active Directory domain to get information from (e.g.,
                                              "aperture.local")
  -mp, --management-point <management-point>  The IP address, FQDN, or NetBIOS name of the management point to connect
                                              to (default: the current management point of the client running
                                              SharpSCCM)
  -sc, --site-code <site-code>                The three character site code (e.g., PS1) (default: the site code of the
                                              client running SharpSCCM)
  --debug                                     Print debug messages for troubleshooting
  --no-banner                                 Do not display banner in command output
  -?, -h, --help                              Show help and usage information
```
### Examples
Query LDAP for principals with Full Control of the System Management container (likely site servers):
```
.\SharpSCCM_merged.exe get site-info -d mayyhem.local

  _______ _     _ _______  ______  _____  _______ _______ _______ _______
  |______ |_____| |_____| |_____/ |_____] |______ |       |       |  |  |
  ______| |     | |     | |    \_ |       ______| |______ |______ |  |  |    @_Mayyhem

[!] Found 2 computer account(s) with GenericAll permission on the System Management container:

      MAYYHEM\SITE-SERVER$
      MAYYHEM\CAS$

[+] These systems are likely to be ConfigMgr site servers
[+] Completed execution in 00:00:00.2967762
```