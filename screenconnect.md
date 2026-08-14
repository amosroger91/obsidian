---
tags:
  - guide
  - ks-computing
  - support
  - tips
  - powershell
  - screenconnect
---
## Find Winget EXE


```powershell

powershell -Command "Get-ChildItem -Path "$env:ProgramFilesWindowsAppsMicrosoft.DesktopAppInstaller_*" -Recurse -Filter "winget.exe" | Select-Object -ExpandProperty FullName | Select-Object -Last 1"

```

## Install Application Silently Using Winget
  
```powershell

"C:PathTowinget.exe" install --id <PackageID> --scope machine --silent --accept-package-agreements --accept-source-agreements

```

## Find Winget + Install Package Silently via ScreenConnect
  
```powershell

powershell -Command "$p=Get-ChildItem -Path "$env:ProgramFilesWindowsAppsMicrosoft.DesktopAppInstaller_*" -Recurse -Filter "winget.exe" | Select-Object -Last 1 -ExpandProperty FullName; if ($p) { & "$p" install --id <PackageID> --scope machine -e --silent --accept-package-agreements --accept-source-agreements }"

```

# CLI Notes

### Running Commands

There are a few ways to issue CLI commands in ScreenConnect / ConnectWise Control:

  
- Right-click a session → **Run Command**
- Click the **Commands** icon in the right-hand panel
- Right-click → **Join With Options** → **Backstage**
  

Normal (CMD-style) commands run directly.  
PowerShell commands must be prefaced with either:
- `#!ps`
- `powershell`
### Timeouts

Commands may time out if they run too long. Override with:  

```

#timeout=90000

```

Replace `90000` with the desired value (milliseconds).

### Truncated Output

Extend command output using:
  
```

#maxlength=1000000

```

### Example  

```powershell

#!ps

#timeout=90000

Get-Process sam* | Select-object name

```

## Enable Remote Execution

```

Set-ExecutionPolicy RemoteSigned

```

## Drive and File Operations
  
### Show Drives and Space Usage
  

```powershell

#!ps

get-psdrive -psprovider filesystem

```
  
### List Drive Letters

  
```

wmic logicaldisk get caption

```

  

### Create folder, set NTFS and share permissions

  

```

mkdir c:scan

icacls "C:scan" /grant Everyone:(OI)(CI)F

net share scan=c:scan /GRANT:scan,FULL

```

  

### Share C: as pcx_c to my_username

  

```

net share pcx_c=c: /GRANT:my_username,FULL

```

  

### Share profile directory

  

```

net share user_prof=c:usersmy_username /GRANT:username,FULL

```

  

### Unshare pcx_c

  

```

NET SHARE pcx_c /Y /delete

```

  

### Get Free Disk Space

  

```powershell

#!ps

#timeout=90000

$disk = Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'" | Select-Object Size, FreeSpace

Write-Host ("{0}GB total" -f [math]::truncate($disk.Size / 1GB))

Write-Host ("{0}GB free" -f [math]::truncate($disk.FreeSpace / 1GB))

```

  

## SAM (Time & Print Management)

  

### SAM Local Server

  

#### Open port 100

  

```

netsh advfirewall firewall add rule name="SAM10 Port 100" dir=in action=allow protocol=TCP profile=any localport=100

```

  

#### Allow FTP access

  

```

netsh advfirewall firewall add rule name="FTP (no SSL)" action=allow protocol=TCP dir=in profile=any localport=21

netsh advfirewall set global StatefulFtp enable

```

  

#### Restart FTP service

  

```

net stop ftpsvc

net start ftpsvc

```

  

### SAM Clients

  

#### Toggle firewall state

  

```

NetSh Advfirewall set allprofiles state off

NetSh Advfirewall set allprofiles state on

Netsh Advfirewall show allprofiles

```

  

#### Set permissions

  

```

icacls "C:Program FilesSAM_10" /grant Everyone:(OI)(CI)F

icacls "C:Program Files (x86)SAM_10" /grant Everyone:(OI)(CI)F

icacls "C:ACM" /grant Everyone:(OI)(CI)F

icacls "C:SAM" /grant Everyone:(OI)(CI)F

```

  

#### Check ACL permissions

  

```powershell

#!ps

get-acl c:sam | format-list

```

  

#### Allow port 2002 TCP

  

```

netsh advfirewall firewall add rule name="SAM Client Port 2002" dir=in action=allow protocol=TCP profile=any localport=2002

```

  

#### Check listening ports

  

```

netstat -a -n

```

  

```powershell

#!ps

#timeout=90000

Test-NetConnection -ComputerName localhost -Port 2002

```

  

#### Check firewall rules for port 2002

  

```powershell

#!ps

#timeout=9000

Get-NetFirewallPortFilter –Protocol TCP | Where { $_.localport –eq '2002' } | Get-NetFirewallRule

```

  

#### Kill all SAM processes

  

```powershell

#!ps

#timeout=90000

Stop-Process -processname sam* -Force

```

  

#### Read Configuration File

  

```powershell

#!ps

Get-Content -Path "C:Program Files (x86)Sam_10Clntinfo.ini"

```

  

## Scheduled Tasks

  

### Create a reboot task (5AM)

  

```

schtasks /create /ru SYSTEM /sc daily /tn restart /tr "shutdown -r -f -c "restart"" /st 05:00

```

  

### Check for task

  

```

schtasks /Query /tn restart

```

  

### Remove task

  

```

schtasks /delete /tn restart /f

```

  

## Time

  

### See Current Timezone

  

```powershell

#!ps

[System.TimeZone]::CurrentTimeZone

```

  

## User Accounts

  

### Add User

  

```

net user /add Bob bobspassword

```

  

### Set Password to Never Expire

  

```

WMIC USERACCOUNT WHERE "Name='Bob'" SET PasswordExpires=FALSE

```

  

### Add or Remove Admin Privileges

  

```

net localgroup administrators Bob /add

net localgroup administrators Bob /delete

```

  

### Disable Administrator Account

  

```

net user "Administrator" /active:no

```

  

### Disable Password Expiration Globally

  

```

net accounts /maxpwage:unlimited

```

  

## VPN

  

### List VPN Phonebook Entries

  

```powershell

#!ps

Get-VpnConnection -AllUserConnection

```

  

### Import Certificate to Root Store

  

```powershell

#!ps

Import-Certificate -CertStoreLocation cert:LocalMachineRoot -Filepath "C:UsersmyuserDocumentscert_export_ca.crt"

```

---

## Related

- [[k-and-s-computing-development-guide|K&S Computing Development Guide]]