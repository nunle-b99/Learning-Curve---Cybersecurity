# Windows Privilage Escalation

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

