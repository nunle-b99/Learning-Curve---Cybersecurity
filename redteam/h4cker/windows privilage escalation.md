# Windows Privilage Escalation
https://swisskyrepo.github.io/InternalAllTheThings/redteam/escalation/windows-privilege-escalation/
## Network Information

We should always look at routing tables to view information about the local network and networks around it. We can also gather information about the local domain (if the host is part of an Active Directory environment), including the IP addresses of domain controllers.

```
arp -a

ipconfig \all

route print
 
```

Many organizations utilize some sort of application whitelisting solution to control what types of applications and files certain users can run. A popular solution offered by Microsoft is [AppLocker](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview).

### Check Windows Defender Status

``` 
Get-MpComputerStatus
```

### List AppLocker Rules

```
Get-AppLockerPolicy -Effective | select -ExpandProperty RuleCollections
```

### Test AppLocker Policy

```
Get-AppLockerPolicy -Local | Test-AppLockerPolicy -path C:\Windows\System32\cmd.exe -User Everyone
```

## System Information

### Tasklist

```
tasklist /svc

//Nach einer PID suchen
tasklist /FI "PID eq 1234"
```

### Display All Environment Variables

```
set
```

### Systeminfo
Version checken -> Patches installiert?

```
systeminfo

//updates checken in cmd:
wmic qfe

//updates checken in powershell:
Get-HotFix | ft -AutoSize
```

### Installierte Software

```
wmic product get name

Get-WmiObject -Class Win32_Product |  select Name, Version
```

### Display Running Processes

```
netstat -ano
```


## User & Group Information

```
//Logged-In Users
query user

//Current User
echo %USERNAME%

//Current User Privileges
whoami /priv

//Current User Group Information
whoami /groups

//Get All Users
net user

//Get All Groups
net localgroup

//Details About a Group
net localgroup administrators

//Get Password Policy & Other Account Information
net accounts

```
