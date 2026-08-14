
This guide outlines the Incident Response (IR), designed to deliver rapid, standardized, and forensically sound remediation for compromised Windows endpoints. Leveraging the power of **PowerShell** for scripting and **WinGet** for reliable tool deployment, this protocol dramatically reduces manual effort while ensuring consistency across all security and maintenance tasks. Its primary objective is to move beyond simple cleanup to perform comprehensive diagnostics, robust malware eradication, and deep system hygiene, providing a clear audit trail essential for corporate and government compliance requirements.
### Winget

Install Winget
```
Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe
```

### Run RKill

Download/Execute/Delete Rkill file
```
$url = 'https://download.bleepingcomputer.com/dl/b2d2b72da4ee2a4900b17e6462318caa499f3eeb8b2609c07f02cbd7466966b6/6900fbab/windows/security/security-utilities/r/rkill/rkill.com'; $path = "$env:TEMP\rkill.com"; Invoke-WebRequest -Uri $url -OutFile $path -UseBasicParsing; Start-Process -FilePath $path -Wait; Remove-Item -Path $path -Force
```

### ClamAV

install Clam AV
```
winget install -e --id Cisco.ClamAV --accept-package-agreements --accept-source-agreements
```

Setup Virus DB

```
Copy-Item -Path "C:\Program Files\ClamAV\conf_examples\freshclam.conf.sample" -Destination "C:\Program Files\ClamAV\freshclam.conf"
```

Update the db file

```
(Get-Content "C:\Program Files\ClamAV\freshclam.conf") -notmatch '^Example$' | Set-Content "C:\Program Files\ClamAV\freshclam.conf"
```

Run setup

```
& "C:\Program Files\ClamAV\freshclam.exe"
```

Run Full Scan

```
& "C:\Program Files\ClamAV\clamscan.exe" -r C:\
```

Scan User Files

```
& "C:\Program Files\ClamAV\clamscan.exe" -r "$env:USERPROFILE"
```

Scan Core Windows Files

```
& "C:\Program Files\ClamAV\clamscan.exe" -r "C:\Windows" > "C:\scan_report.txt"
```

uninstall clamav
```
winget uninstall --id=Cisco.ClamAV -e -h
```

### Malwarebytes

Install Malwarebytes

```
winget install --id=Malwarebytes.Malwarebytes -e --accept-package-agreements --accept-source-agreements
```

uninstall malwarebytes
```
winget uninstall --id=Malwarebytes.Malwarebytes -e -h
```

### BleachBit (Junk File Cleaner)

Install
```
winget install -e --id BleachBit.BleachBit --accept-package-agreements --accept-source-agreements
```

System Backup (reccomended)
```
Checkpoint-Computer -Description "PRE-BLEACHBIT_CLEANUP_$(Get-Date -Format 'yyyyMMdd_HHmm')" -RestorePointType MODIFY_SETTINGS
```

clean Windows Files (preview)
```
& "C:\Program Files (x86)\BleachBit\bleachbit_console.exe" --preview system.*
```

clean Windows Files
```
& "C:\Program Files (x86)\BleachBit\bleachbit_console.exe" --clean system.tmp system.logs
```

list user files (preview for cleaning)
```
& "C:\Program Files (x86)\BleachBit\bleachbit_console.exe" --list
```

launch cleaner with GUI
```
& "C:\Program Files (x86)\BleachBit\bleachbit_console.exe" --clean --preset
```

uninstall
```
winget uninstall -e --id BleachBit.BleachBit
```

### Bulk Crap Uninstaller

install
```
winget install -e --id Klocman.BulkCrapUninstaller --accept-package-agreements --accept-source-agreements
```

launch the app
```
& "C:\Program Files\BCUninstaller\BCUninstaller.exe"
```

uninstall
```
winget uninstall -e --id Klocman.BulkCrapUninstaller
```

### View Hidden Processes (Advanced Process Explorer)

install
```
winget install --id=Microsoft.Sysinternals.ProcessExplorer  -e --accept-package-agreements --accept-source-agreements
```

uninstall
```
winget uninstall --id=Microsoft.Sysinternals.ProcessExplorer -e -h
```
### Visualization of Drive Space (Wiztree)

install
```
winget install --id=AntibodySoftware.WizTree -e --accept-package-agreements --accept-source-agreements
```

uninstall
```
winget uninstall --id=AntibodySoftware.WizTree -e -h
```
### Windows Hygiene

Update all Winget packages
```
winget upgrade --all
```

Force Update Check
```
UsoClient.exe StartInteractiveScan
```

System File Checker
```
sfc /scannow
```

Deployment Image Servicing and Management
```
Dism /Online /Cleanup-Image /RestoreHealth
```
### Dell Drivers

```
winget install -e --id Dell.CommandUpdate --accept-package-agreements --accept-source-agreements
```

### Network Activity (BornToBeRoot)

Install
```
winget install -e --id BornToBeRoot.NETworkManager --accept-package-agreements --accept-source-agreements
```

launch
```
& "C:\Program Files\NETworkManager\NETworkManager.exe"
```

uninstall
```
winget uninstall --id BornToBeRoot.NETworkManager -e -h
```


### Open Windows Credentials (Investigate Attack Surface)

```
control keymgr.dll
```

```
chrome://settings/passwords
```

### Advanced Tools

Chris Titus Tech - Windows Toolbox
```
irm "https://christitus.com/win" | iex
```

* **Tweaks Tab:** This is where you find the **"Debloat"** options. You can review and select options to remove Microsoft Store apps and services, disable telemetry, and apply privacy settings.
* **Config Tab:** Here you can quickly access built-in Windows features and tools, as well as run necessary system maintenance functions like **SFC/DISM** checks
* **Install Tab:** This tab will let you select and install a batch of your favorite third-party apps (like browsers, communication tools, etc.) using WinGet in a single go
  
### Install All Tools
  
  ```
winget install -e --id Cisco.ClamAV --accept-package-agreements --accept-source-agreements; `
winget install -e --id Malwarebytes.Malwarebytes --accept-package-agreements --accept-source-agreements; `
winget install -e --id BleachBit.BleachBit --accept-package-agreements --accept-source-agreements; `
winget install -e --id Klocman.BulkCrapUninstaller --accept-package-agreements --accept-source-agreements; `
winget install -e --id Microsoft.Sysinternals.ProcessExplorer --accept-package-agreements --accept-source-agreements; `
winget install -e --id AntibodySoftware.WizTree --accept-package-agreements --accept-source-agreements; `
winget install -e --id Dell.CommandUpdate --accept-package-agreements --accept-source-agreements; `
Copy-Item -Path "C:\Program Files\ClamAV\conf_examples\freshclam.conf.sample" -Destination "C:\Program Files\ClamAV\freshclam.conf"; `
(Get-Content "C:\Program Files\ClamAV\freshclam.conf") -notmatch '^Example$' | Set-Content "C:\Program Files\ClamAV\freshclam.conf"; `
& "C:\Program Files\ClamAV\freshclam.exe"
  ```
  
  ### Uninstall All Tools
  
  ```
winget uninstall -e -h --id=Cisco.ClamAV; `
winget uninstall -e -h --id=Malwarebytes.Malwarebytes; `
winget uninstall -e -h --id=BleachBit.BleachBit; `
winget uninstall -e -h --id=Klocman.BulkCrapUninstaller; `
winget uninstall -e -h --id=Microsoft.Sysinternals.ProcessExplorer; `
winget uninstall -e -h --id=AntibodySoftware.WizTree; `
winget uninstall -e -h --id=Dell.CommandUpdate
  ```
  
  
  Checklist (Order of operations)
  
- **Isolate the Device:** Immediately disconnect the computer from all networks (unplug Ethernet, disable Wi-Fi) to prevent spreading the infection.
- **Mandatory Password Reset:** Client **must immediately change all passwords** for accounts used on or accessed from the device (email, banking, network, etc.) using a **separate, known-clean device.**
- **Check Windows Credential Manager:** Client must open the **Windows Credential Manager** and **remove or update all stored credentials** for network resources, websites, and applications.
* Check browser extensions installed
- Check the running processes, check the active connections, check the hard drive for anything suspicious
- **Run Post-Cleanup Commands:** After the clean OS install is complete and the device is safe, run the following command block to remove specified technical/utility tools
*  Check Huntress Portal for relevant alert information
  
###  Intake Questions:

A lot of time could be saved on these tickets by improving our intake info gathering standards
  
The Info gathering with the customer will vary some based on the type of events being reported
  
  Suspicious Activity (Client believes they have opened a suspicious application or email)
  * Suspicious Activity Noticed
	  * time of event
	  * who noticed it
	  * what error/suspicious activity was reported
	  * where did the suspected item originate? 
	  * Where is the suspected item now?
	  * What has been noticed since then?


### Communication

Communication needs to be standardized and carefully thought through, using the wrong word could result in mandatory reports when dealing with government entities even if no true problems are discovered. 

"Can I connect to your device to look into an alert I got":

```
Hi [Client Name],

We have identified the need to perform a **critical virus/security scan and system tune-up** on your device, [Computer Name], to ensure it remains secure and performs optimally.

This is a necessary preventative measure, and we'd like to schedule the required remote session as soon as possible.

**Would now be a good time to begin the remote troubleshooting/cleanup process?**

If not, please reply with a few times that would be most convenient for you to connect this week.

Thank you,
```

### Password Reset Notes

* When resetting a password, ask the customer if they are prompted for it regularly. If they are, allow them to create their own password, if they aren't- generate a 12 digit random password. 
* Verify with the customer that they can access their systems after a reset 
  
### Resources

* Arkansas ALA Audit Repot
	*  https://arklegaudit.gov/downloadReport.php?id=SPIS00424
* Validate Email Against Reported Hacks
	*  https://haveibeenpwned.com/
*  Recent Data Breaches
	*  https://www.breachsense.com/breaches/
*  Known Security Vulnerability List
	*  https://www.cisa.gov/known-exploited-vulnerabilities-catalog


### Get System Health

```
$R=Get-CimInstance Win32_OperatingSystem;$D=Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'";$C=Get-CimInstance Win32_Processor | Select-Object -First 1;$G=Get-CimInstance Win32_VideoController;$M=Get-CimInstance Win32_ComputerSystem;$B=Get-CimInstance Win32_Bios;$RAMSticks=Get-CimInstance Win32_PhysicalMemory;$PD=Get-CimInstance MSFT_PhysicalDisk -Namespace root\Microsoft\Windows\Storage;$USBDevs=Get-CimInstance Win32_USBControllerDevice;$SMART=($PD | Select-Object -ExpandProperty HealthStatus -Unique);$LoggedInUsers=(Get-CimInstance -ClassName Win32_ComputerSystem | Select-Object -ExpandProperty UserName);$Health=100;$RAMUsedPercent=[float]('{0:N0}' -f ((($R.TotalVisibleMemorySize - $R.FreePhysicalMemory)/$R.TotalVisibleMemorySize)*100));$DiskUsedPercent=[float]('{0:N0}' -f ((($D.Size - $D.Freespace)/$D.Size)*100));if($RAMUsedPercent -gt 85){$Health-=30};if($DiskUsedPercent -gt 90){$Health-=20};[PSCustomObject]@{ 'A. Health Score (%)'=$Health;'B. Health Verdict'=if($Health-ge 80){"**GOOD**"}else{"**WARNING**"};'C. Computer Name'=$M.Name;'D. Domain/Workgroup'=$M.Domain;'E. Logged In User(s)'=$LoggedInUsers;'F. OS Name'=$R.Caption;'G. Last Boot Time'=$R.LastBootUpTime;'H. System Make/Model'="$($M.Manufacturer) / $($M.Model)";'I. System Serial Number'=$B.SerialNumber;'J. Total Processes'=(Get-Process).Count;'K. CPU Load (%)'=(Get-CimInstance Win32_Processor).LoadPercentage;'L. CPU Model'=$C.Name;'M. CPU Cores/Threads'="$($C.NumberOfCores)/$($C.NumberOfLogicalProcessors)";'N. Total RAM (GB)'='{0:N1}' -f ($R.TotalVisibleMemorySize/1GB);'O. Used RAM (%)'="$RAMUsedPercent%";'P. RAM Stick Details'=$RAMSticks | ForEach-Object {"$($_.Capacity/1MB)MB $($_.Manufacturer) $($_.Speed)MHz"} | Out-String;'Q. Drive C: Total (GB)'='{0:N1}' -f ($D.Size/1GB);'R. Drive C: Used (%)'="$DiskUsedPercent%";'S. Physical Disk Info'=$PD | ForEach-Object {"$($_.BusType) - $($_.Manufacturer) $($_.Model) ($($_.Size / 1GB)GB)"} | Out-String;'T. SMART Status'=$SMART;'U. GPU Count'=$G.Count;'V. GPU 1 Model'=$G[0].Name;'W. GPU 1 VRAM (MB)'='{0:N0}' -f ($G[0].AdapterRAM/1MB);'X. GPU 2 Model'=if($G.Count -gt 1){$G[1].Name}else{""};'Y. USB Device Count'=(Get-CimInstance Win32_USBControllerDevice).Count} | Format-List
```


### Future Plans

For government-level incident response (IR), your plan needs these critical additions and clarifications to ensure compliance with strict forensic and reporting standards:

- **I. 💾 Evidence & Forensics**
    
    - **Required Action:** **Add Acquisition/Imaging Step.** Specify an early step to capture **volatile data** (e.g., memory dump) and/or perform a **full disk image** before running _any_ remediation tool.
        
    - **Reason:** **Chain of Custody/Forensics.** Government IR often mandates preserving the original state of the machine for legal or investigative purposes before cleaning or altering it.
        
- **II. 🛠️ Approved Tooling**
    
    - **Required Action:** **Define Open Source Policy.** Clarify that **RKill, ClamAV, BleachBit,** and the **Chris Titus Toolbox** are specifically approved and risk-assessed for use on government systems.
        
    - **Reason:** **Accreditation.** Many agencies restrict non-vetted tools. You must confirm these tools meet necessary security baselines (e.g., **FedRAMP** or other agency-specific requirements).
        
- **III. ✅ Cleanup Verification**
    
    - **Required Action:** **Require Documentation of Results.** For every scan (ClamAV, Malwarebytes), you must include a step to **"Save the full scan log file"** to a specified network file share (not the local machine).
        
    - **Reason:** **Audit Trail.** You need proof that the scan ran, what it found, and what it deleted or quarantined to satisfy audit and reporting needs.
        
- **IV. 🗣️ Communication & Reporting**
    
    - **Required Action:** **Mandate Reporting Timeline.** Add a step to the Checklist: **"Notify Security/CISO/Reporting Team within [X] hours of confirmed incident."**
        
    - **Reason:** **Regulatory Requirement.** Federal or state regulations often require reporting confirmed data breaches or cyber incidents within a specific, short timeframe (e.g., **72 hours**).

## Related

- [[cyber-security/cybersecurity-kali-linux-mastery|Cybersecurity & Kali Linux Mastery]]
- [[cyber-security/supporting-arkansas-governmental-entities|Supporting Arkansas Governmental Entities]]
- [[llm/prompt-recovery-attacks-in-llms|Prompt Recovery Attacks in LLMs]]
- [[active-directory|Active Directory]]

  https://complaint.ic3.gov/