# Preparation
### Rufus
```bash
Unchecked : Remove requirement for 4GB+ RAM, Secure Boot and TPM 2.0   
Checked   : Remove requirement for an online Microsoft account   
Checked   : Create a local account with username: krmdznl   
Checked   : Set regional options to the same values as this user's   
Checked   : Disable data collection (Skip privacy questions)   
Unchecked : ⚠️ SILENTLY ⚠️ erase disk and install: Windows 11 Education   
Checked   : Disable BitLocker automatic device encryption   
Checked   : QoL improvements (Don't force Copilot, OneDrive, Outlook, Fast Startup, etc.)   
Unchecked : Use 'Windows CA 2023' signed bootloaders (Requires a compatible target PC)   
Unchecked : Apply SkuSiPolicy.p7b on installation (See KB5042562) 
```

### Apps Installed
```bash
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*, HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | 
    Where-Object { $_.DisplayName } | 
    Select-Object DisplayName, DisplayVersion, Publisher | 
    Sort-Object @{Expression={$_.Publisher -notmatch 'Microsoft'}}, DisplayName | 
    Format-Table -AutoSize
```



# Backup & Restore
### SSH
##### Before Format
```bash
Copy-Item -Path "$env:USERPROFILE\.ssh" -Destination "D:\PROGRAMS\Backup\.ssh" -Recurse -Force
```

##### After Format
```bash
# 1. Create the .ssh directory in your new user profile
New-Item -Path "$env:USERPROFILE\.ssh" -ItemType Directory -Force

# 2. Copy the key files from the external SSD
Copy-Item -Path "D:\PROGRAMS\Backup\.ssh\*" -Destination "$env:USERPROFILE\.ssh\" -Force

# 3. Strip inherited permissions from the private key
icacls "$env:USERPROFILE\.ssh\id_rsa" /inheritance:r

# 4. Grant read-only access strictly to the current user
icacls "$env:USERPROFILE\.ssh\id_rsa" /grant:r "$($env:USERNAME):(R)"
```
```bash
# 5. Windows OpenSSH agent is disabled by default. Enable the daemon, start it, and load your private key into volatile memory
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service -Name ssh-agent
ssh-add "$env:USERPROFILE\.ssh\id_rsa"
```


### Thunderbird
##### Before Format
```bash
# 1. Terminate Thunderbird to release SQLite database locks
Stop-Process -Name thunderbird -Force -ErrorAction SilentlyContinue

# 2. Ensure the destination directory exists on the Desktop
$backupDir = Join-Path $env:USERPROFILE "D:\PROGRAMS\Backup\Thunderbird"
if (-not (Test-Path $backupDir)) {
    New-Item -ItemType Directory -Path $backupDir -Force | Out-Null
}

# 3. Execute the backup
Copy-Item -Path "$env:APPDATA\Thunderbird\*" -Destination $backupDir -Recurse -Force

Write-Host "[+] Profile backed up successfully to Desktop." -ForegroundColor Green
```

##### After Format
```bash
# 1. Terminate any running Thunderbird instances
Stop-Process -Name thunderbird -Force -ErrorAction SilentlyContinue

# 2. Ensure the parent destination directory exists
$targetDir = Join-Path $env:APPDATA "Thunderbird"
if (-not (Test-Path $targetDir)) {
    New-Item -ItemType Directory -Path $targetDir -Force | Out-Null
}

# 3. Synchronize backup artifacts with overwrite enforcement
Copy-Item -Path "D:\PROGRAMS\Backup\Thunderbird\*" -Destination $targetDir -Recurse -Force

Write-Host "[+] Thunderbird state restored successfully." -ForegroundColor Green

# 4. Launch Thunderbird
& "C:\Program Files\Mozilla Thunderbird\thunderbird.exe" --allow-downgrade
```

##### Startup apps
```bash
# 1. Define target executable and startup directory payload
$targetExe = "C:\Program Files\Mozilla Thunderbird\thunderbird.exe"
$startupPath = Join-Path $env:APPDATA "Microsoft\Windows\Start Menu\Programs\Startup\Thunderbird.lnk"

# 2. Instantiate the Windows Script Host COM object
$wshShell = New-Object -ComObject WScript.Shell
$shortcut = $wshShell.CreateShortcut($startupPath)

# 3. Apply binary parameters and structural constraints
$shortcut.TargetPath = $targetExe
$shortcut.WindowStyle = 7
$shortcut.Save()

Write-Host "[+] Minimized startup payload deployed successfully." -ForegroundColor Green
```



# Windows Fix
### Windows Update Dismiss
```bash
# 1. Dynamically read current Windows 11 version (e.g., 24H2 or 25H2)
$currentVersion = (Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion").DisplayVersion

# 2. Inject Target Release Version policies to lock the OS state
$wuPolicyPath = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate"
if (-not (Test-Path $wuPolicyPath)) { New-Item -Path $wuPolicyPath -Force | Out-Null }

Set-ItemProperty -Path $wuPolicyPath -Name "TargetReleaseVersion" -Value 1 -Type DWord -Force
Set-ItemProperty -Path $wuPolicyPath -Name "ProductVersion" -Value "Windows 11" -Type String -Force
Set-ItemProperty -Path $wuPolicyPath -Name "TargetReleaseVersionInfo" -Value $currentVersion -Type String -Force

# 3. Halt Update Orchestrator and related daemons to release file locks
Write-Host "[*] Halting update services..." -ForegroundColor Cyan
Stop-Service -Name wuauserv -Force
Stop-Service -Name bits -Force
Stop-Service -Name cryptsvc -Force
Stop-Service -Name UsoSvc -Force -ErrorAction SilentlyContinue

# 4. Eradicate staged payloads and corrupt datastores
Write-Host "[*] Purging staged payloads..." -ForegroundColor Yellow
Remove-Item -Path "$env:windir\SoftwareDistribution\Download\*" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "$env:windir\SoftwareDistribution\DataStore\*" -Recurse -Force -ErrorAction SilentlyContinue

# 5. Reinitialize services with the new registry constraints active
Write-Host "[*] Reinitializing daemons..." -ForegroundColor Cyan
Start-Service -Name cryptsvc
Start-Service -Name bits
Start-Service -Name wuauserv
Start-Service -Name UsoSvc -ErrorAction SilentlyContinue

# 6. Flush the taskbar notification cache to visually remove the icon
Stop-Process -Name explorer -Force

Write-Host "[+] OS version locked to $currentVersion and caches eradicated." -ForegroundColor Green
```
```bash
Open Settings > Windows Update
```


### Background Apps
```bash
$BloatPackages = @(
  "Microsoft.OutlookForWindows",
  "Microsoft.YourPhone",
  "Microsoft.M365Companions",
  "Microsoft.OfficePushNotificationUtility",
  "Microsoft.GetHelp",
  "Microsoft.Windows.NarratorQuickStart",
  "Microsoft.Windows.DevHome"
)

foreach ($App in $BloatPackages) {
  $package = Get-AppxPackage -Name $App -ErrorAction SilentlyContinue
  if ($package) {
    $package | Remove-AppxPackage -ErrorAction SilentlyContinue
    Write-Host "[+] Removed: $($package.Name)"
  }
}
```
```bash
$WhatsApp = Get-AppxPackage *WhatsAppDesktop* -ErrorAction SilentlyContinue

if ($WhatsApp) {
  $pfn = $WhatsApp.PackageFamilyName

  # Enforce background execution lockout in App Access Policy
  $bgAppKey = "HKCU:\Software\Microsoft\Windows\CurrentVersion\BackgroundAccessApplications\$pfn"
  if (-not (Test-Path $bgAppKey)) { New-Item -Path $bgAppKey -Force | Out-Null }
  Set-ItemProperty -Path $bgAppKey -Name "Disabled" -Value 1 -Type DWord -Force
  Set-ItemProperty -Path $bgAppKey -Name "DisabledByUser" -Value 1 -Type DWord -Force

  # Revoke background capability consent
  $capKey = "HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\backgroundApps\$pfn"
  if (-not (Test-Path $capKey)) { New-Item -Path $capKey -Force | Out-Null }
  Set-ItemProperty -Path $capKey -Name "Value" -Value "Deny" -Type String -Force

  Write-Host "[+] WhatsApp background execution set to: Denied"
} else {
  Write-Warning "WhatsApp package not detected."
}
```


### OneDrive File Explorer Menu
```bash
# 1. Discover, Suppress, and Cryptographically Lock the CLSID
$currentUser = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name

Get-ChildItem "HKCU:\Software\Classes\CLSID" -ErrorAction SilentlyContinue | ForEach-Object {
    $defaultVal = (Get-ItemProperty -Path $_.PSPath -ErrorAction SilentlyContinue).'(default)'
    if ($defaultVal -match "OneDrive|Debreceni Egyetem") {
        
        # Enforce the suppression state
        Set-ItemProperty -Path $_.PSPath -Name "System.IsPinnedToNameSpaceTree" -Value 0 -Type DWord -Force
        
        # Instantiate the Access Control limit
        $acl = Get-Acl -Path $_.PSPath
        $denyRule = New-Object System.Security.AccessControl.RegistryAccessRule($currentUser, "SetValue", "Deny")
        $acl.AddAccessRule($denyRule)
        
        # Apply the cryptographic lock to the registry key
        Set-Acl -Path $_.PSPath -AclObject $acl
        Write-Host "[+] Locked namespace node against daemon overwrite: $defaultVal"
    }
}

# 2. Restart the Windows Explorer shell
Stop-Process -Name explorer -Force
```


### iCloud Photos File Explorer
```bash
# Define known Shell NameSpace registry paths for iCloud Photos
$registryTargets = @(
  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace\{F0D63F85-37EC-4097-B30D-61B4A8917118}",
  "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace\{F0D63F85-37EC-4097-B30D-61B4A8917118}",
  "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\MyComputer\NameSpace\{F0D63F85-37EC-4097-B30D-61B4A8917118}"
)

# Deterministically purge registry keys
foreach ($target in $registryTargets) {
  if (Test-Path $target) {
    Remove-Item -Path $target -Recurse -Force
    Write-Host "[+] Removed: $target"
  }
}

# Restart Windows Explorer to rebuild the shell hierarchy
Stop-Process -Name explorer -Force
```


### Daemon Severance
```bash
# Adobe CCXProcess
Remove-ItemProperty -Path "HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Run" -Name "Adobe CCXProcess" -Force -ErrorAction SilentlyContinue

# Autodesk Access
Remove-ItemProperty -Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "Autodesk Access Service" -Force -ErrorAction SilentlyContinue
Stop-Service -Name "AdskAccessServiceHost" -Force -ErrorAction SilentlyContinue
Set-Service -Name "AdskAccessServiceHost" -StartupType Disabled -ErrorAction SilentlyContinue

# Edge Telemetry
Get-ScheduledTask -TaskName "MicrosoftEdgeUpdateTaskMachine*" -ErrorAction SilentlyContinue | Disable-ScheduledTask | Out-Null

# OneDrive Sync
Stop-Process -Name "OneDrive.Sync.Service" -Force -ErrorAction SilentlyContinue
Remove-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "Microsoft.Lists" -Force -ErrorAction SilentlyContinue

Write-Host "[+] Bloat daemons completely severed." -ForegroundColor Green
```


### .json in Notepad
```bash
# 1. Wipe out any broken user-level configuration fragments
Remove-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.json" -Recurse -ErrorAction SilentlyContinue

# 2. Generate clean system-wide root classes for the file extension
New-Item -Path "HKLM:\SOFTWARE\Classes\.json\shell\open\command" -Force

# 3. Force-bind double-click events directly to the Notepad binary engine
Set-ItemProperty -Path "HKLM:\SOFTWARE\Classes\.json\shell\open\command" -Name "(default)" -Value 'C:\Windows\System32\notepad.exe "%1"' -Force

# 4. Restart Windows Explorer shell to instantly apply changes
Stop-Process -Name explorer -Force
```


### tree in PowerShell
```bash
# 1. Enable PowerShell scripts to run for your user account
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# 2. Create the startup profile script if it does not exist
if (!(Test-Path $PROFILE)) { New-Item -Type File -Path $PROFILE -Force }

# 3. Add the permanent shortcut mapping to the profile file
Add-Content -Path $PROFILE -Value 'Set-Alias tree "C:\Program Files (x86)\GnuWin32\bin\tree.exe"'

# 4. Instantly reload the profile to activate it in this window
. $PROFILE
```


### rclone in PowerShell
```bash
winget install Rclone.Rclone --silent
```
```bash
# Reopen the PowerShell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```
```bash
# Config File
$rcloneDir = "$env:APPDATA\rclone"
if (-not (Test-Path $rcloneDir)) { New-Item -Path $rcloneDir -ItemType Directory -Force | Out-Null }
New-Item -Path "$rcloneDir\rclone.conf" -ItemType File -Force | Out-Null
```



# Programs Fix
### WSL
```bash
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value @"
[wsl2]
processors=4
memory=4GB
swap=1GB

[experimental]
autoMemoryReclaim=gradual
sparseVhd=true
"@

wsl --shutdown
```
```bash
# Inspect in WSL
free -h
```


### Chrome (Downloading Files)
```bash
New-Item -Path "HKCU:\Software\Policies\Google\Chrome" -Force | Out-Null
Set-ItemProperty -Path "HKCU:\Software\Policies\Google\Chrome" -Name "SafeBrowsingDeepScanningEnabled" -Value 0 -Type DWord
```
```bash
$attachPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Policies\Attachments"
if (!(Test-Path $attachPath)) { New-Item -Path $attachPath -Force | Out-Null }
Set-ItemProperty -Path $attachPath -Name "ScanWithAntiVirus" -Value 1 -Type DWord
```



# Drive Fix
### GitHub
```bash
https://central.github.com/deployments/desktop/desktop/latest/win32
```
```bash
$env:USERPROFILE\GitHub
```

### GoogleDrive
```bash
https://dl.google.com/drive-file-stream/GoogleDriveSetup.exe
```
```bash
# Mirroring --> Streaming
$env:USERPROFILE\GoogleDrive
```

### OneDrive
```bash
# Dowload All Files
$env:USERPROFILE\OneDrive - Debreceni Egyetem
```



# Cleaning
### Clear Package Manager
```bash
Remove-Item -Path "$env:LOCALAPPDATA\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue
```


### Optimize System
##### Component Store Purge
```bash
DISM.exe /Online /Cleanup-Image /StartComponentCleanup
```

##### Core Integrity Validation
```bash
sfc /scannow
```                                             

##### Native Cache Eradication
```bash
cleanmgr.exe /AUTOCLEAN                                  
```