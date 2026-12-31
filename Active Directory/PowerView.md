# Powerview

- First import the `powerview` module

[PowerSploit/Recon at master · PowerShellMafia/PowerSploit](https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon)

```
import-module .\PowerView.ps1
```

# **Misc Functions**

`Get-DomainPolicy` shows settings from the domain’s policy, often the **Default Domain Policy**.

- `SystemAccess`: password rules and account lockout settings.
- `KerberosPolicy`: Kerberos ticket lifetime and renewal settings.
- `RegistryValues`: related policy registry settings.

```
PS C:\Tools> Get-DomainPolicy
Unicode        : @{Unicode=yes}
SystemAccess   : @{MinimumPasswordAge=1; MaximumPasswordAge=-1; MinimumPasswordLength=7; PasswordComplexity=0; PasswordHistorySize=24; 
                 LockoutBadCount=0; RequireLogonToChangePassword=0; ForceLogoffWhenHourExpire=0; ClearTextPassword=0; 
                 LSAAnonymousNameLookup=0}
KerberosPolicy : @{MaxTicketAge=10; MaxRenewAge=7; MaxServiceAge=600; MaxClockSkew=5; TicketValidateClient=1}
Version        : @{signature="$CHICAGO$"; Revision=1}
RegistryValues : @{MACHINE\System\CurrentControlSet\Control\Lsa\NoLMHash=System.Object[]}
Path           : \\INLANEFREIGHT.LOCAL\sysvol\INLANEFREIGHT.LOCAL\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}\MACHINE\Microsoft\Windows 
                 NT\SecEdit\GptTmpl.inf
GPOName        : {31B2F340-016D-11D2-945F-00C04FB984F9}
GPODisplayName : Default Domain Policy
```

`Export-PowerViewCSV` saves PowerView results to a **CSV file** that you can open in Excel or another spreadsheet app.

```
Get-DomainUser | Export-PowerViewCSV -Path C:\Tools\users.csv
```

`Resolve-IPAddress` looks up a computer name and shows its IP address(es).

```
PS C:\Tools> Resolve-IPAddress

ComputerName  IPAddress
------------  ---------
WS01          172.16.1.40
WS01          10.129.20.36
```

`ConvertTo-SID` looks up a user or group name and returns its **SID** (Security Identifier), Windows’ unique ID for that account.

```
PS C:\Tools> ConvertTo-SID 'INLANEFREIGHT\harry.jones'
S-1-5-21-2974783224-3764228556-2640795941-2040        
```

`Convert-ADName` changes an Active Directory name from one format to another.

```
PS C:\Tools> Convert-ADName -ObjectName 
S-1-5-21-2974783224-3764228556-2640795941-1893 INLANEFREIGHT\rita.grant
```

`ConvertFrom-UACValue` turns the numeric `userAccountControl` flags into readable names.

```
PS C:\Tools> 66080 | ConvertFrom-UACValue
Name                           Value       
----                           -----       
PASSWD_NOTREQD                 32          
NORMAL_ACCOUNT                 512         
DONT_EXPIRE_PASSWORD           65536
```

- Add `-ShowAll` to also list common flags that are off
- `+` marks the ones that are set.

```
PS C:\Tools> Get-DomainUser harry.jones  | ConvertFrom-UACValue -showall        Name                           Value                                    
----                           -----                                    
SCRIPT                         1                                        
ACCOUNTDISABLE                 2                                        
HOMEDIR_REQUIRED               8                                        
LOCKOUT                        16                                       
PASSWD_NOTREQD                 32+                                      
PASSWD_CANT_CHANGE             64                                       
ENCRYPTED_TEXT_PWD_ALLOWED     128                                      
TEMP_DUPLICATE_ACCOUNT         256                                      
NORMAL_ACCOUNT                 512+                                     
INTERDOMAIN_TRUST_ACCOUNT      2048                                     
WORKSTATION_TRUST_ACCOUNT      4096                                     
SERVER_TRUST_ACCOUNT           8192                                     
DONT_EXPIRE_PASSWORD           65536+                                   
MNS_LOGON_ACCOUNT              131072                                   
SMARTCARD_REQUIRED             262144                                   
TRUSTED_FOR_DELEGATION         524288                                   
NOT_DELEGATED                  1048576                                  
USE_DES_KEY_ONLY               2097152                                  
DONT_REQ_PREAUTH               4194304                                  
PASSWORD_EXPIRED               8388608                                  
TRUSTED_TO_AUTH_FOR_DELEGATION 16777216                                 
PARTIAL_SECRETS_ACCOUNT        67108864                                 
```

`Add-RemoteConnection` makes a temporary connection to a remote Windows share using supplied credentials. It doesn’t permanently map a drive.

```
Add-RemoteConnection -Path '\\WS01\C$' -Credential $cred
```

- How to create `$cred`

```
$username = Read-Host "Username"
$password = Read-Host "Password" -AsSecureString
$cred = New-Object System.Management.Automation.PSCredential($username, $password)
```

`Remove-RemoteConnection` disconnects a temporary remote share connection previously made with `Add-RemoteConnection`.

```
Remove-RemoteConnection -Path '\\WS01\C$'
```

`Invoke-UserImpersonation` temporarily makes the current PowerShell session use supplied credentials for **outgoing network connections**—similar to `runas /netonly`. Your local Windows identity stays the same.

```
Invoke-UserImpersonation -Credential $cred
```

To return to the original context, use:

```
Invoke-RevertToSelf
```

`Get-DomainSPNTicket` requests Kerberos service tickets for accounts with SPNs and formats them as hashes.

- For all domain users with an SPN, output tickets in Hashcat format:

```
Get-DomainUser -SPN | Get-DomainSPNTicket -OutputFormat Hashcat
```

- For one specific SPN:

```
Get-DomainSPNTicket -SPN 'HTTP/server.domain.local' -OutputFormat Hashcat
```

- `-OutputFormat` can be `Hashcat` or `John`.

`Invoke-Kerberoast` is used request tickets for accounts with SPNs in the current domain.

- To request tickets for accounts with SPNs in the current domain and format the results for Hashcat:

```
Invoke-Kerberoast -OutputFormat Hashcat
```

- To save the output to a file:

```
Invoke-Kerberoast -OutputFormat Hashcat | Out-File .\kerberoast.txt
```

`Get-PathAcl` shows **who has what permissions** on a file or folder path. It can check local paths or remote shares.

```
Get-PathAcl -Path '\\WS01\Share'
```

```
PS C:\Tools> Get-PathAcl C:\tools 

Path              : C:\tools
FileSystemRights  : Read
IdentityReference : Local System
IdentitySID       : S-1-5-18
AccessControlType : Allow

Path              : C:\tools
FileSystemRights  : Read
IdentityReference : BUILTIN\Administrators
IdentitySID       : S-1-5-32-544
AccessControlType : Allow

Path              : C:\tools
FileSystemRights  : Read
IdentityReference : BUILTIN\Users
IdentitySID       : S-1-5-32-545
AccessControlType : Allow

Path              : C:\tools
FileSystemRights  : AppendData/AddSubdirectory
IdentityReference : BUILTIN\Users
IdentitySID       : S-1-5-32-545
AccessControlType : Allow

Path              : C:\tools
FileSystemRights  : WriteData/AddFile
IdentityReference : BUILTIN\Users
IdentitySID       : S-1-5-32-545
AccessControlType : Allow

Path              : C:\tools
FileSystemRights  : Read
IdentityReference : INLANEFREIGHT\mrb3n
IdentitySID       : S-1-5-21-2974783224-3764228556-2640795941-1121
AccessControlType : Allow

Path              : C:\tools
FileSystemRights  : GenericAll
IdentityReference : Creator Owner
IdentitySID       : S-1-3-0
AccessControlType : Allow
```

# **Domain/LDAP Functions**

`Get-DomainDNSZone` lists DNS zones stored in Active Directory for the current domain. It shows the zones, not all the records inside them.

```
PS C:\Tools> Get-DomainDNSZone

usncreated             : 12497
name                   : RootDNSServers
dc                     : RootDNSServers
objectclass            : {top, dnsZone}
showinadvancedviewonly : True
usnchanged             : 12499
dscorepropagationdata  : {7/30/2020 3:09:16 AM, 7/28/2020 1:45:00 AM, 7/28/2020 1:34:13 AM, 7/26/2020 8:15:17 PM...}
cn                     : Zone
distinguishedname      : DC=RootDNSServers,CN=MicrosoftDNS,CN=System,DC=INLANEFREIGHT,DC=LOCAL
whencreated            : 7/26/2020 3:09:16 AM
whenchanged            : 7/26/2020 3:09:16 AM
instancetype           : 4
objectguid             : 984fec2b-6ff6-47f8-9c7e-8439e6677297
objectcategory         : CN=Dns-Zone,CN=Schema,CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL
ZoneName               : RootDNSServers
```

`Get-DomainDNSRecord` lists the DNS records inside a specified zone. It needs `-ZoneName`; without it, the command reports a missing required parameter.

```
PS C:\Tools> Get-DomainDNSRecord -ZoneName 'RootDNSServers'

name              : @
distinguishedname : DC=@,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {22 0 2 0 5 8 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 20 3 1 109 12 114 111 111 116 45 115 101 114 118 101 114 115 3 110 101 116 0, 22 0 2 0 5 8 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 20 3 1 108 12 114 111 111 116 45 115 101 114 118 101 114 115 3 110 101 116 0, 22 0 2 0 5 8 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 20 3 1 107 12 114 111 111 116 45 115 101 114 118 101 114 115 3 110 101 116 0, 22 0 2 0 5 8 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 20 3 1 106 12 114 111 111 116 45 115 101 114 118 101 114 115 3 110 101 116 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : NS
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : m.root-servers.net.

name              : a.root-servers.net
distinguishedname : DC=a.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFA7o+AAAAAAAAAAIAMA==

name              : b.root-servers.net
distinguishedname : DC=b.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAAIAAAAAAAAAAAAACw==

name              : c.root-servers.net
distinguishedname : DC=c.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAAACAAAAAAAAAAAADA==

name              : d.root-servers.net
distinguishedname : DC=d.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAAAtAAAAAAAAAAAADQ==

name              : e.root-servers.net
distinguishedname : DC=e.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAACoAAAAAAAAAAAADg==

name              : f.root-servers.net
distinguishedname : DC=f.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAAAvAAAAAAAAAAAADw==

name              : g.root-servers.net
distinguishedname : DC=g.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAAASAAAAAAAAAAANDQ==

name              : h.root-servers.net
distinguishedname : DC=h.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAAABAAAAAAAAAAAAUw==

name              : i.root-servers.net
distinguishedname : DC=i.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEH/gAAAAAAAAAAAAAAUw==

name              : j.root-servers.net
distinguishedname : DC=j.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAwwnAAAAAAAAAAIAMA==

name              : k.root-servers.net
distinguishedname : DC=k.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEH/QAAAAAAAAAAAAAAAQ==

name              : l.root-servers.net
distinguishedname : DC=l.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAEFAACfAAAAAAAAAAAAQg==

name              : m.root-servers.net
distinguishedname : DC=m.root-servers.net,DC=RootDNSServers,CN=MicrosoftDNS,DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL
dnsrecord         : {16, 0, 28, 0...}
whencreated       : 7/26/2020 8:23:26 PM
whenchanged       : 7/26/2020 8:23:26 PM
ZoneName          : RootDNSServers
RecordType        : AAAA
UpdatedAtSerial   : 0
TTL               : 0
Age               : 0
TimeStamp         : [static]
Data              : IAENwwAAAAAAAAAAAAAANQ==
```

`Get-Domain` displays information about the current Active Directory domain, such as its name, SID, and domain controller details.

```
Get-Domain
```

```
PS C:\Tools> Get-Domain

Forest                  : INLANEFREIGHT.LOCAL
DomainControllers       : {DC01.INLANEFREIGHT.LOCAL}
Children                : {LOGISTICS.INLANEFREIGHT.LOCAL}
DomainMode              : Unknown
DomainModeLevel         : 7
Parent                  :
PdcRoleOwner            : DC01.INLANEFREIGHT.LOCAL
RidRoleOwner            : DC01.INLANEFREIGHT.LOCAL
InfrastructureRoleOwner : DC01.INLANEFREIGHT.LOCAL
Name                    : INLANEFREIGHT.LOCAL
```

`Get-DomainController` lists the domain controllers for the current domain.

```
Get-DomainController
```

- To query a different domain, specify it with `-Domain`, for example:

```
Get-DomainController -Domain 'INLANEFREIGHT.LOCAL'
```

```
PS C:\Tools> Get-DomainController

Forest                     : INLANEFREIGHT.LOCAL
CurrentTime                : 12/31/2026 11:27:29 AM
HighestCommittedUsn        : 282750
OSVersion                  : Windows Server 2016 Standard
Roles                      : {SchemaRole, NamingRole, PdcRole, RidRole...}
Domain                     : INLANEFREIGHT.LOCAL
IPAddress                  : 172.16.1.3
SiteName                   : Default-First-Site-Name
SyncFromAllServersCallback :
InboundConnections         : {ae79b9ff-eb4d-4bef-8fce-69d9729e665a}
OutboundConnections        : {cbd3f2f1-8a04-4578-8485-44d489b40b93}
Name                       : DC01.INLANEFREIGHT.LOCAL
Partitions                 : {DC=INLANEFREIGHT,DC=LOCAL, CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL, CN=Schema,CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL, DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL...}
```

`Get-Forest` shows information about the Active Directory forest your current domain belongs to, such as its root domain and forest-wide details.

```
Get-Forest
```

```
PS C:\Tools> Get-Forest

RootDomainSid         : S-1-5-21-2974783224-3764228556-2640795941
Name                  : INLANEFREIGHT.LOCAL
Sites                 : {Default-First-Site-Name}
Domains               : {INLANEFREIGHT.LOCAL, LOGISTICS.INLANEFREIGHT.LOCAL}
GlobalCatalogs        : {DC01.INLANEFREIGHT.LOCAL, DC02.LOGISTICS.INLANEFREIGHT.LOCAL}
ApplicationPartitions : {DC=ForestDnsZones,DC=INLANEFREIGHT,DC=LOCAL, DC=DomainDnsZones,DC=LOGISTICS,DC=INLANEFREIGHT,DC=LOCAL, DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL}
ForestModeLevel       : 7
ForestMode            : Unknown
RootDomain            : INLANEFREIGHT.LOCAL
Schema                : CN=Schema,CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL
SchemaRoleOwner       : DC01.INLANEFREIGHT.LOCAL
NamingRoleOwner       : DC01.INLANEFREIGHT.LOCAL
```

`Get-ForestDomain` lists the domains in the current Active Directory forest.

```
Get-ForestDomain
```

- For your forest, you’d expect domains such as `INLANEFREIGHT.LOCAL` and `LOGISTICS.INLANEFREIGHT.LOCAL`.

```
PS C:\Tools> Get-ForestDomain

Forest                  : INLANEFREIGHT.LOCAL
DomainControllers       : {DC01.INLANEFREIGHT.LOCAL}
Children                : {LOGISTICS.INLANEFREIGHT.LOCAL}
DomainMode              : Unknown
DomainModeLevel         : 7
Parent                  :
PdcRoleOwner             : DC01.INLANEFREIGHT.LOCAL
RidRoleOwner             : DC01.INLANEFREIGHT.LOCAL
InfrastructureRoleOwner : DC01.INLANEFREIGHT.LOCAL
Name                    : INLANEFREIGHT.LOCAL

Forest                  :
DomainControllers       :
Children                :
DomainMode              :
DomainModeLevel         :
Parent                  :
PdcRoleOwner             :
RidRoleOwner             :
InfrastructureRoleOwner :
Name                    : LOGISTICS.INLANEFREIGHT.LOCAL
```

`Get-ForestGlobalCatalog` lists the domain controllers that host a Global Catalog for the current forest. A Global Catalog helps search directory information across the forest’s domains.

- A Global Catalog (GC) is a domain controller that can help search directory information across the forest’s domains. `Get-ForestGlobalCatalog` tells you which domain controllers have that role.

```
Get-ForestGlobalCatalog
```

```
PS C:\Tools> Get-ForestGlobalCatalog

Forest                     : INLANEFREIGHT.LOCAL
CurrentTime                : 12/31/2026 11:31:21 AM
HighestCommittedUsn        : 282751
OSVersion                  : Windows Server 2016 Standard
Roles                      : {SchemaRole, NamingRole, PdcRole, RidRole...}
Domain                     : INLANEFREIGHT.LOCAL
IPAddress                  : 172.16.1.3
SiteName                   : Default-First-Site-Name
SyncFromAllServersCallback :
InboundConnections         : {ae79b9ff-eb4d-4bef-8fce-69d9729e665a}
OutboundConnections        : {cbd3f2f1-8a04-4578-8485-44d489b40b93}
Name                       : DC01.INLANEFREIGHT.LOCAL
Partitions                 : {DC=INLANEFREIGHT,DC=LOCAL, CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL, CN=Schema,CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL, DC=DomainDnsZones,DC=INLANEFREIGHT,DC=LOCAL...}

Forest                     :
CurrentTime                :
HighestCommittedUsn        :
OSVersion                  :
Roles                      :
Domain                     :
IPAddress                  :
SiteName                   :
SyncFromAllServersCallback :
InboundConnections         :
OutboundConnections        :
Name                       : DC02.LOGISTICS.INLANEFREIGHT.LOCAL
Partitions                 :
```

`Find-DomainObjectPropertyOutlier` looks for user, group, or computer accounts with **unusual, non-standard properties** set. It returns the object name, property name, and value so you can inspect them; an unusual property isn’t automatically malicious. [PowerSploit](https://powersploit.readthedocs.io/en/latest/Recon/Find-DomainObjectPropertyOutlier/?utm_source=chatgpt.com)

```
Find-DomainObjectPropertyOutlier -ClassName user
```

`Get-DomainUser` lists user accounts in the current Active Directory domain and returns their account properties.

```
Get-DomainUser
```

To look up one account, use:

```
Get-DomainUser -Identity 'htb-student'
```

`New-DomainUser` creates a new user account in Active Directory. Unlike the `Get-` commands, it changes the directory, and the account will only be created if the supplied account has permission to do so.

```
$password = Read-Host "Password" -AsSecureString
New-DomainUser -SamAccountName 'labuser' -AccountPassword $password
```

`Set-DomainUserPassword` resets an Active Directory user’s password. You specify the target with `-Identity` and the new password as a `SecureString` with `-AccountPassword`. It changes the account, so you need the appropriate permissions.

- To reset a user’s password, enter the new password securely, then pass the username and password to the function:

```
$newPassword = Read-Host "New password" -AsSecureString
Set-DomainUserPassword -Identity 'labuser' -AccountPassword $newPassword
```

- This changes `labuser`’s domain password and requires the right permissions.

`Get-DomainUserEvent` reads **logon events from a computer’s Security log**. By default, it checks the local computer for the past day and looks for:

- **4624** — successful logon
- **4648** — logon using explicitly supplied credentials
- So despite “Domain” in the name, running it with no options doesn’t automatically search every computer in the domain.

```
Get-WinEvent -ComputerName 'DC01.INLANEFREIGHT.LOCAL' -LogName Security -MaxEvents 1
```

`Get-DomainComputer` lists computer accounts in the current Active Directory domain.

```
Get-DomainComputer
```

To look up one computer by name:

```
Get-DomainComputer -Identity 'WS01'
```

`Get-DomainObject` queries Active Directory for objects and their attributes. It’s broader than `Get-DomainUser` or `Get-DomainComputer`, which focus on one object type.

```
Get-DomainObject
```

- You can narrow it with filters such as `-Identity` or `-LDAPFilter`.
- Example: list organizational units in the current domain:

```
Get-DomainObject -LDAPFilter '(objectClass=organizationalUnit)'
```

`Set-DomainObject` changes attributes on an existing Active Directory object. For example, this changes a test user’s description:

```
Set-DomainObject -Identity 'labuser' -Set @{description='Lab account'}
```

`Get-DomainObjectAcl` shows the permissions on an Active Directory object: who has access and what rights they have.

```
Get-DomainObjectAcl -Identity 'htb-student' -ResolveGUIDs
```

- `-ResolveGUIDs` asks PowerView to display readable permission names where it can. The command only reads the ACL; it doesn’t change it.

`Add-DomainObjectAcl` adds a permission entry to an Active Directory object’s ACL. It changes the directory, so it needs permission to modify that object’s ACL.

The command’s general shape is:

```
Add-DomainObjectAcl -TargetIdentity '<object>' -PrincipalIdentity '<account>' -Rights '<right>'
```

- `TargetIdentity` is the object receiving the ACL change; `PrincipalIdentity` is the user or group receiving the permission; `Rights` specifies what permission to add.

`Find-InterestingDomainAcl` searches Active Directory object permissions for potentially noteworthy access granted to non-built-in accounts. It’s a read-only check.

```
Find-InterestingDomainAcl -ResolveGUIDs
```

- `-ResolveGUIDs` makes permission names easier to read where PowerView can translate them. A result needs follow-up review; it doesn’t automatically mean there’s a security issue.

`Get-DomainOU` lists Organizational Units (OUs) in the current domain. OUs are containers that can hold users, groups, and computers.

```
Get-DomainOU
```

`Get-DomainSite` lists Active Directory sites. Sites represent parts of the network, often tied to physical locations and IP subnets, and help AD choose nearby domain controllers and manage replication.

```
Get-DomainSite
```

```
PS C:\Tools> Get-DomainSite

usncreated             : 4113
systemflags            : 1107296256
name                   : Default-First-Site-Name
whenchanged            : 7/26/2020 8:13:43 PM
objectclass            : {top, site}
showinadvancedviewonly : True
usnchanged             : 4113
dscorepropagationdata  : {7/30/2020 3:08:54 AM, 1/1/1601 12:00:01 AM}
msexchserversitebl     : CN=EXCHG01,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=Inlanefreight,CN=M...
cn                     : Default-First-Site-Name
distinguishedname      : CN=Default-First-Site-Name,CN=Sites,CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL
whencreated            : 7/26/2020 8:13:43 PM
instancetype           : 4
objectguid             : e772ac7e-4ed9-4c15-831f-c184394df5cf
objectcategory         : CN=Site,CN=Schema,CN=Configuration,DC=INLANEFREIGHT,DC=LOCAL
```

`Get-DomainSubnet` lists the network subnets defined in Active Directory and the site each subnet is associated with.

```
Get-DomainSubnet
```

`Get-DomainSID` returns the Security Identifier (SID) for the current domain. User and group SIDs in that domain usually begin with this value, followed by a unique number for each account.

```
Get-DomainSID
```

`Get-DomainGroup` lists groups in the current Active Directory domain.

```
Get-DomainGroup
```

```
Get-DomainGroup -Identity 'Domain Admins'
```

- That asks for the `Domain Admins` group.

`New-DomainGroup` creates a new group in Active Directory. It changes the domain and requires permission to create groups. For example:

```
New-DomainGroup -SamAccountName 'LabGroup'
```

`Get-DomainManagedSecurityGroup` lists security groups that have an account assigned as their manager. This helps you see which groups have delegated management.

```
Get-DomainManagedSecurityGroup
```

- A manager being listed doesn’t automatically mean they can change the group’s membership; check the group’s permissions to confirm.

`Get-DomainGroupMember` lists the users and groups inside a specified AD group.

```
Get-DomainGroupMember -Identity 'Domain Admins'
```

- Add `-Recurse` to also show members nested inside other groups.

The command name is `Add-DomainGroupMember`. It adds a user or group to an existing AD group:

```
Add-DomainGroupMember -Identity 'LabGroup' -Members 'labuser'
```

- This changes group membership, so it requires permission to modify that group.

`Get-DomainFileServer` finds servers that are likely used for file storage. It checks user home-directory, logon-script, and profile paths for server names. [PowerSploit](https://powersploit.readthedocs.io/en/latest/Recon/Get-DomainFileServer/?utm_source=chatgpt.com)

```
Get-DomainFileServer
```

`Get-DomainDFSShare` lists Distributed File System (DFS) shares published in the current domain. DFS can present shared folders through a common namespace, even when the folders are hosted on different servers.

```
Get-DomainDFSShare
```

# **GPO Functions**

`Get-DomainGPO` lists Group Policy Objects (GPOs) in the current domain. GPOs hold settings that can apply to users or computers.

```
Get-DomainGPO
```

```
Get-DomainGPO | findstr displayname
```

`Get-DomainGPOLocalGroup` finds GPOs that configure local group membership on computers—for example, which accounts are added to a machine’s local Administrators group.

```
Get-DomainGPOLocalGroup
```

`Get-DomainGPOUserLocalGroupMapping` maps a user or group to computers where a GPO places them in a local group, such as local Administrators. It helps show where GPO settings grant local group membership.

```
Get-DomainGPOLocalGroup
```

- Example: check which computers GPOs place `htb-student` in the local Administrators group, then show the key fields:

```
Get-DomainGPOUserLocalGroupMapping -Identity 'htb-student' -LocalGroup Administrators |
    Select-Object ObjectName, GPODisplayName, ContainerName, ComputerName
```

- Illustrative output:

```
ObjectName      : htb-student
GPODisplayName  : Workstation Admins
ContainerName   : OU=Workstations,DC=INLANEFREIGHT,DC=LOCAL
ComputerName    : {WS01, WS02}
```

- This would indicate that the GPO `Workstation Admins` maps the account to the local Administrators group on those computers. The example output is made up; your results depend on the domain’s GPOs.

`Get-DomainGPOComputerLocalGroupMapping` works from the **computer side**: it shows which domain users or groups GPOs place in a computer’s local group, such as Administrators.

```
Get-DomainGPOComputerLocalGroupMapping -ComputerIdentity 'DC01.INLANEFREIGHT.LOCAL'
```

- It’s the reverse of the user mapping command: that one asks where a user gets local-group membership; this one asks who gets it on a computer.

`Get-DomainPolicy` reads policy settings for the current domain, including password and account-lockout rules under `SystemAccess` and Kerberos ticket settings under `KerberosPolicy`.

```
Get-DomainPolicy
```

```
PS C:\Tools> Get-DomainPolicy

Unicode        : @{Unicode=yes}
SystemAccess   : @{MinimumPasswordAge=1; MaximumPasswordAge=-1; MinimumPasswordLength=7; PasswordComplexity=0; PasswordHistorySize=24; LockoutBadCount=0; RequireLogonToChangePassword=0; ForceLogoffWhenHourExpire=0; ClearTextPassword=0; LSAAnonymousNameLookup=0}
KerberosPolicy : @{MaxTicketAge=10; MaxRenewAge=7; MaxServiceAge=600; MaxClockSkew=5; TicketValidateClient=1}
Version        : @{signature="$CHICAGO$"; Revision=1}
RegistryValues : @{MACHINE\System\CurrentControlSet\Control\Lsa\NoLMHash=System.Object[]}
Path           : \\INLANEFREIGHT.LOCAL\sysvol\INLANEFREIGHT.LOCAL\Policies\{31B2F340-016D-11D2-945F-00C04FB984F9}\MACHINE\Microsoft\Windows NT\SecEdit\GptTmpl.inf
GPOName        : {31B2F340-016D-11D2-945F-00C04FB984F9}
GPODisplayName : Default Domain Policy
```

# **Computer Enumeration Functions**

`Get-NetLocalGroup` lists **local groups** on a computer. These are groups stored on that machine, such as its local `Administrators` group, not domain groups.

```
Get-NetLocalGroup -ComputerName 'WS01'
```

`Get-NetLocalGroupMember` lists who belongs to a computer’s local group. If you don’t specify `-GroupName`, it checks the local `Administrators` group by default. [PowerSploit](https://powersploit.readthedocs.io/en/latest/Recon/Get-NetLocalGroupMember/?utm_source=chatgpt.com)

```
Get-NetLocalGroupMember -ComputerName 'WS01' -GroupName 'Administrators'
```

`Get-NetShare` lists the shared folders and resources on a computer.

```
Get-NetShare -ComputerName 'WS01'
```

- It queries `WS01`; without `-ComputerName`, it checks the local computer.

`Get-NetLoggedon` lists users currently logged on to a computer. It can check the local machine or a remote one:

```
Get-NetLoggedon -ComputerName 'WS01'
```

- Remote results depend on your permissions and the target’s settings.

`Get-NetSession` shows network sessions connected to a computer, often users accessing its shared folders over SMB. That differs from `Get-NetLoggedon`, which checks who is logged on at the computer.

```
Get-NetSession -ComputerName 'WS01'
```

`Get-RegLoggedOn` checks the registry for users logged on to a computer. Unlike `Get-NetLoggedon`, it uses the Remote Registry service, which must be enabled on the target.

```
Get-RegLoggedOn -ComputerName 'WS01'
```

- It returns the user name and SID when it can read that computer’s registry.

`Get-NetRDPSession` checks a computer for Remote Desktop sessions and their user details.

```
Get-NetRDPSession -ComputerName 'WS01'
```

Without `-ComputerName`, it checks the local computer. Remote results depend on the target allowing the query and your account having access.

`Test-AdminAccess` checks whether your current account has local administrator access on a computer.

```
Test-AdminAccess -ComputerName 'WS01'
```

`Get-WMIRegProxy` reads a computer’s registry for proxy settings and WPAD auto-configuration details. Without a target, it checks the local computer.

```
Get-WMIRegProxy -ComputerName 'WS01'
```

- The output can include the proxy server and auto-configuration URL.

`Get-WMIRegLastLoggedOn` reads the registry to find the **last account that logged on** to a computer. This is different from checking who is logged on right now.

```
Get-WMIRegLastLoggedOn -ComputerName 'WS01'
```

- It requires administrative rights to query the target.

`Get-WMIRegCachedRDPConnection` reads the registry for **saved outgoing Remote Desktop connections** from a computer. It can show which user profile had a connection saved and the target computer; it doesn’t mean that RDP session is active now.

```
Get-WMIRegCachedRDPConnection -ComputerName 'WS01'
```

- Querying a remote computer requires administrative rights.

`Get-WMIRegMountedDrive` reads the registry for network drives saved or mapped for user profiles on a computer.

```
Get-WMIRegMountedDrive -ComputerName 'WS01'
```

- It reports drive letters and their network paths, if found.

`Get-WMIProcess` lists running processes on a computer, including details such as process name and owner.

```
Get-WMIProcess -ComputerName 'WS01'
```

- Without `-ComputerName`, it checks the local computer.

`Find-InterestingFile` searches a folder or network share and its subfolders for filenames matching keywords such as `pass`, `secret`, or `admin`.

```
Find-InterestingFile -Path '\\WS01\Share'
```

- By default, it searches for a built-in set of keywords.

# **Threaded 'Meta'-Functions**

`Find-DomainUserLocation` searches computers for active sessions belonging to a target user or group. By default, it looks for members of **Domain Admins**, so it may take a while.

- To look for one user instead:

```
Find-DomainUserLocation -UserIdentity 'htb-student'
```

- It reports computers where it finds a matching session.

`Find-DomainProcess` searches domain computers for running processes that match a target user or process name. By default, it looks for processes run by members of **Domain Admins**.

- For example, to search for `notepad.exe`:

```
Find-DomainProcess -ProcessName 'notepad.exe'
```

- It uses WMI to query computers, so access and permissions can affect which results it finds.

`Find-DomainUserEvent` searches domain controllers’ Security logs for logon events and filters for selected users. Without a specific target, PowerView defaults to looking for **Domain Admins**.

```
Find-DomainUserEvent -UserIdentity 'htb-student'
```

- It relies on access to the domain controllers’ Security logs, so it may return errors if your account can’t read them.

`Find-DomainShare` searches domain computers and lists the shares they expose. Add `-CheckShareAccess` to show only shares your current account can read.

```
Find-DomainShare -CheckShareAccess
```

- It queries computers across the domain, so results depend on which hosts are reachable.

The command is spelled `Find-InterestingDomainShareFile`. It searches readable shares across the domain for files whose names match patterns.

```
Find-InterestingDomainShareFile -Include '*.txt', '*.config'
```

- This example looks for `.txt` and `.config` files.

`Find-LocalAdminAccess` checks domain computers to find where your current account has local administrator access.

```
Find-LocalAdminAccess
```

- It returns the computers where the check succeeds.

`Find-DomainLocalGroupMember` checks computers in the domain and lists members of a local group. By default, it checks each computer’s local `Administrators` group.

- To check that group on one computer:

```
Find-DomainLocalGroupMember -ComputerName 'WS01' -GroupName 'Administrators'
```

- It may not be able to read membership on computers where your account lacks access.

# **Domain Trust Functions**

`Get-DomainTrust` lists trust relationships for the current domain, including the trusted domain and trust details.

```
Get-DomainTrust
```

```
PS C:\Tools> Get-DomainTrust

SourceName      : INLANEFREIGHT.LOCAL
TargetName      : LOGISTICS.INLANEFREIGHT.LOCAL
TrustType       : WINDOWS_ACTIVE_DIRECTORY
TrustAttributes : WITHIN_FOREST
TrustDirection  : Bidirectional
WhenCreated     : 7/27/2020 2:06:07 AM
WhenChanged     : 2/3/2022 8:25:32 PM

SourceName      : INLANEFREIGHT.LOCAL
TargetName      : freightlogistics.local
TrustType       : WINDOWS_ACTIVE_DIRECTORY
TrustAttributes : FOREST_TRANSITIVE
TrustDirection  : Bidirectional
WhenCreated     : 7/28/2020 4:46:40 PM
WhenChanged     : 2/3/2022 9:26:18 PM
```

- To query another domain, use `-Domain 'domain.local'`.

`Get-ForestTrust` lists trust relationships between the current forest and other forests or domains. It helps show where authentication or access may cross forest boundaries.

```
Get-ForestTrust
```

```
PS C:\Tools> Get-ForestTrust

TopLevelNames            : {freightlogistics.local}
ExcludedTopLevelNames    : {}
TrustedDomainInformation : {freightlogistics.local}
SourceName               : INLANEFREIGHT.LOCAL
TargetName               : freightlogistics.local
TrustType                : Forest
TrustDirection           : Bidirectional
```

`Get-DomainForeignUser` finds users in the selected domain who belong to groups in another domain.

```
Get-DomainForeignUser -Domain 'INLANEFREIGHT.LOCAL'
```

- This checks `INLANEFREIGHT.LOCAL` for those cross-domain memberships.

`Get-DomainForeignGroupMember` finds groups in the current domain that contain users or groups from another domain. It’s the reverse view of `Get-DomainForeignUser`.

```
Get-DomainForeignGroupMember
```

```
PS C:\Tools> Get-DomainForeignGroupMember

GroupDomain             : INLANEFREIGHT.LOCAL
GroupName               : Administrators
GroupDistinguishedName  : CN=Administrators,CN=Builtin,DC=INLANEFREIGHT,DC=LOCAL
MemberDomain            : LOGISTICS.INLANEFREIGHT.LOCAL
MemberName              : bob.barker
MemberDistinguishedName : CN=bob.barker,CN=Users,DC=LOGISTICS,DC=INLANEFREIGHT,DC=LOCAL

GroupDomain             : INLANEFREIGHT.LOCAL
GroupName               : Administrators
GroupDistinguishedName  : CN=Administrators,CN=Builtin,DC=INLANEFREIGHT,DC=LOCAL
MemberDomain            : INLANEFREIGHT.LOCAL
MemberName              : S-1-5-21-888139820-103978830-333442103-1602
MemberDistinguishedName : CN=S-1-5-21-888139820-103978830-333442103-1602,CN=ForeignSecurityPrincipals,DC=INLANEFREIGHT,DC=LOCAL
```

This command recursively maps the trusts starting from the current domain. It follows discovered domains and checks their trusts too, so you can see whether the trust chain reaches more domains.

```
Get-DomainTrustMapping
```

```
PS C:\Tools> Get-DomainTrustMapping

SourceName      : INLANEFREIGHT.LOCAL
TargetName      : LOGISTICS.INLANEFREIGHT.LOCAL
TrustType       : WINDOWS_ACTIVE_DIRECTORY
TrustAttributes : WITHIN_FOREST
TrustDirection  : Bidirectional
WhenCreated     : 7/27/2020 2:06:07 AM
WhenChanged     : 2/3/2022 8:25:32 PM

SourceName      : INLANEFREIGHT.LOCAL
TargetName      : freightlogistics.local
TrustType       : WINDOWS_ACTIVE_DIRECTORY
TrustAttributes : FOREST_TRANSITIVE
TrustDirection  : Bidirectional
WhenCreated     : 7/28/2020 4:46:40 PM
WhenChanged     : 2/3/2022 9:26:18 PM
```