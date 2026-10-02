# Tips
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



# Programs
### Windows Version Update Dismiss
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


### OneDrive (File Explorer Top Menu Remove)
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


### WSL (PowerShell Administrator)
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



# Cleaning
### Script
```bash
If (-Not (Test-Path (Get-Variable profile).Value)) { New-Item -ItemType File -Path ((Get-Variable profile).Value) -Force | Out-Null }

(@'

# ==============================================================================
# Application Lifecycle & State Management (Windows / PowerShell)
# ==============================================================================

function uninstall-app {
    [CmdletBinding()]
    param (
        [Parameter(Mandatory = [D]true)]
        [string][D]AppName
    )

    if ([string]::IsNullOrWhiteSpace([D]AppName) -or [D]AppName.Trim().Length -lt 2) {
        Write-Error "Provide a valid application name (minimum 2 characters)."
        return
    }

    [D]AppName = [D]AppName.Trim()
    Write-Host "[*] Locating artifacts and processes for: [D]AppName" -ForegroundColor Cyan

    [D]targetsToDelete = @()

    [D]searchPaths = @(
        (Join-Path [D]env:APPDATA [D]AppName),
        (Join-Path [D]env:LOCALAPPDATA [D]AppName),
        (Join-Path [D]env:LOCALAPPDATA "Programs\[D]AppName"),
        (Join-Path [D]env:APPDATA "[D]AppName-updater"),
        (Join-Path [D]env:LOCALAPPDATA "[D]AppName-updater")
    )

    foreach ([D]path in [D]searchPaths) {
        if (Test-Path -Path [D]path) {
            [D]targetsToDelete += [D]path
        }
    }

    [D]userRegPath = "HKCU:\Software\[D]AppName"
    [D]hasRegistryKey = Test-Path -Path [D]userRegPath

    if ([D]targetsToDelete.Count -eq 0 -and -not [D]hasRegistryKey) {
        Write-Host "[-] No local AppData or Registry artifacts found for: [D]AppName" -ForegroundColor Yellow
    } else {
        Write-Host "`n[!] The following paths are staged for permanent deletion:" -ForegroundColor Red
        foreach ([D]item in [D]targetsToDelete) {
            Write-Host "  -> [D]item"
        }
        if ([D]hasRegistryKey) {
            Write-Host "  -> Registry Key: [D]userRegPath"
        }
    }

    [D]confirmation = Read-Host "`nExecute uninstallation and artifact purge? (y/N)"
    if ([D]confirmation -notmatch "^[Yy][D]") {
        Write-Host "[-] Aborted. No changes were made." -ForegroundColor Yellow
        return
    }

    Stop-Process -Name [D]AppName -Force -ErrorAction SilentlyContinue

    Write-Host "[*] Attempting uninstallation via Winget..." -ForegroundColor Cyan
    winget uninstall --name [D]AppName --silent 2>[D]null

    foreach ([D]path in [D]targetsToDelete) {
        Write-Host "  -> Removing directory: [D]path" -ForegroundColor Yellow
        Remove-Item -Path [D]path -Recurse -Force -ErrorAction SilentlyContinue
    }

    if ([D]hasRegistryKey) {
        Write-Host "  -> Evicting registry hive: [D]userRegPath" -ForegroundColor Yellow
        Remove-Item -Path [D]userRegPath -Recurse -Force -ErrorAction SilentlyContinue
    }

    Write-Host "[+] Uninstallation completed for: [D]AppName" -ForegroundColor Green
}

function find-orphan {
    [CmdletBinding()]
    param()

    Write-Host "[*] Indexing installed software via Windows Registry..." -ForegroundColor Cyan

    [D]uninstallKeys = @(
        "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*",
        "HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*",
        "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
    )

    [D]installedApps = Get-ItemProperty [D]uninstallKeys -ErrorAction SilentlyContinue |
        Where-Object { [D]_.DisplayName } |
        Select-Object -ExpandProperty DisplayName

    [D]scanPaths = @([D]env:APPDATA, [D]env:LOCALAPPDATA)

    [D]systemFolders = @(
        "Microsoft", "Packages", "Temp", "VirtualStore", "ConnectedDevicesPlatform",
        "D3DSCache", "CrashDumps", "Publishers", "Programs", 
        "Comms", "Package Cache", "PeerDistRepub", "PlaceholderTileLogoFolder"
    )

    Write-Host "[*] Auditing AppData directories for unmapped state..." -ForegroundColor Cyan

    foreach ([D]base in [D]scanPaths) {
        if (-not (Test-Path [D]base)) { continue }
        Write-Host "Scanning: [D]base" -ForegroundColor Yellow

        [D]folders = Get-ChildItem -Path [D]base -Directory -ErrorAction SilentlyContinue

        foreach ([D]folder in [D]folders) {
            if ([D]systemFolders -contains [D]folder.Name) { continue }

            [D]matched = [D]false
            foreach ([D]app in [D]installedApps) {
                if ([D]app -like "*[D]([D]folder.Name)*" -or [D]folder.Name -like "*[D]app*") {
                    [D]matched = [D]true
                    break
                }
            }

            if (-not [D]matched) {
                Write-Host "  -> Unmapped candidate: [D]([D]folder.FullName)" -ForegroundColor Red
            }
        }
    }
}

function purge-orphan {
    [CmdletBinding()]
    param (
        [Parameter(Mandatory = [D]true)]
        [string][D]Target
    )

    if ([string]::IsNullOrWhiteSpace([D]Target) -or [D]Target.Trim().Length -lt 2) {
        Write-Error "Target identifier must contain at least 2 characters."
        return
    }

    [D]Target = [D]Target.Trim()
    Write-Host "[*] Staging artifacts matching target: [D]Target" -ForegroundColor Cyan

    [D]targetsToDelete = @()

    [D]candidatePaths = @(
        (Join-Path [D]env:APPDATA [D]Target),
        (Join-Path [D]env:LOCALAPPDATA [D]Target),
        (Join-Path [D]env:LOCALAPPDATA "Programs\[D]Target"),
        (Join-Path [D]env:APPDATA "[D]Target-updater"),
        (Join-Path [D]env:LOCALAPPDATA "[D]Target-updater")
    )

    foreach ([D]path in [D]candidatePaths) {
        if (Test-Path -Path [D]path) {
            [D]targetsToDelete += [D]path
        }
    }

    [D]userRegPath = "HKCU:\Software\[D]Target"
    [D]hasRegistryKey = Test-Path -Path [D]userRegPath

    if ([D]targetsToDelete.Count -eq 0 -and -not [D]hasRegistryKey) {
        Write-Host "[-] No residual artifacts found matching: [D]Target" -ForegroundColor Yellow
        return
    }

    Write-Host "`n[!] The following residual paths are staged for permanent deletion:" -ForegroundColor Red
    foreach ([D]item in [D]targetsToDelete) {
        Write-Host "  -> [D]item"
    }
    if ([D]hasRegistryKey) {
        Write-Host "  -> Registry Key: [D]userRegPath"
    }

    [D]confirmation = Read-Host "`nPermanently remove these residual items? (y/N)"
    if ([D]confirmation -notmatch "^[Yy][D]") {
        Write-Host "[-] Aborted. No items were removed." -ForegroundColor Yellow
        return
    }

    foreach ([D]path in [D]targetsToDelete) {
        Write-Host "  -> Deleting: [D]path" -ForegroundColor Yellow
        Remove-Item -Path [D]path -Recurse -Force -ErrorAction SilentlyContinue
    }

    if ([D]hasRegistryKey) {
        Write-Host "  -> Evicting registry hive: [D]userRegPath" -ForegroundColor Yellow
        Remove-Item -Path [D]userRegPath -Recurse -Force -ErrorAction SilentlyContinue
    }

    Write-Host "[+] Purge completed for: [D]Target" -ForegroundColor Green
}
'@).Replace("[D]", [string][char]36) | Add-Content -Path ((Get-Variable profile).Value) -Encoding utf8

. ((Get-Variable profile).Value)
```
```bash
# List of Alias & Function
Get-Content $PROFILE | Select-String -Pattern '^\s*function\s+([\w-]+)|Set-Alias\s+([\w-]+)' | ForEach-Object {
    $match = $_.Matches[0]
    [PSCustomObject]@{
        CommandType = if ($match.Groups[1].Value) { 'Function' } else { 'Alias' }
        Name        = if ($match.Groups[1].Value) { $match.Groups[1].Value } else { $match.Groups[2].Value }
    }
} | Format-Table -AutoSize
```

### Uninstall App
```bash
uninstall-app "xxx"
```

### Purge Leftover
```bash
find-orphan

purge-orphan "yyy"
```

### Clear Package Manager
```bash
Remove-Item -Path "$env:LOCALAPPDATA\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue
```

### Optimize System
```bash
# Component Store Purge
DISM.exe /Online /Cleanup-Image /StartComponentCleanup

# Core Integrity Validation
sfc /scannow                                             

# Native Cache Eradication
cleanmgr.exe /AUTOCLEAN                                  
```



# Backup & Restore
### SSH
##### Before Format
```bash
Copy-Item -Path "$env:USERPROFILE\.ssh" -Destination "$env:USERPROFILE\Desktop\.ssh" -Recurse -Force
```

##### After Format
```bash
# 1. Create the .ssh directory in your new user profile
New-Item -Path "$env:USERPROFILE\.ssh" -ItemType Directory -Force

# 2. Copy the key files from the external SSD
Copy-Item -Path "D:\BACKUP\.ssh\*" -Destination "$env:USERPROFILE\.ssh\" -Force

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
$backupDir = Join-Path $env:USERPROFILE "Desktop\Thunderbird"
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
Copy-Item -Path "D:\BACKUP\Thunderbird\*" -Destination $targetDir -Recurse -Force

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



# Rufus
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



# Debloat (Before_Debloat.bat)
```bash
@echo off
setlocal EnableDelayedExpansion

:: Verify administrative privileges and auto-elevate
fltmc >nul 2>&1 || (
    echo Administrative privileges required. Requesting elevation...
    powershell -NoProfile -Command "Start-Process -FilePath '%~f0' -Verb RunAs"
    exit /b
)

cd /d "%~dp0"

echo ========================================================
echo    Windows 11 Pre-Debloat System Setup (Offline)
echo ========================================================

:: 1. Driver Policy Hardening
echo [*] Blocking Windows Update driver overwrites...
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate" /v ExcludeWUDriversInQualityUpdate /t REG_DWORD /d 1 /f >nul
echo      - [OK] Hardware driver exclusivity enforced.

:: 2. Kernel Power & Storage Footprint
echo [*] Purging hiberfil.sys and disabling hibernation...
powercfg -h off
if %errorlevel% equ 0 (
    echo      - [OK] Hibernation purged.
) else (
    echo      - [FAIL] Failed to purge hibernation.
)

echo [*] Deallocating Windows Reserved Storage...
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\ReserveManager" /v ShippedWithReserves /t REG_DWORD /d 0 /f >nul
DISM.exe /Online /Set-ReservedStorageState /State:Disabled >nul 2>&1
if %errorlevel% equ 0 (
    echo      - [OK] Reserved storage disabled immediately via DISM.
) else (
    echo      - [NOTE] Servicing lock detected. Storage will release on next servicing cycle.
)

:: 3. UI, Keyboard Layout, and Regional Culture Initialization
echo [*] Enforcing hybrid localization: English Strings, en-US Region, Turkish Q...
:: Set Regional Culture to English (prevents Turkish day/month strings) and WAIT
powershell -NoProfile -ExecutionPolicy Bypass -Command "Set-Culture -CultureInfo 'en-US'; Set-WinUILanguageOverride -Language 'en-US'; Start-Sleep -Seconds 3" >nul
:: Obliterate ghost input methods and enforce strict English UI + Turkish Q layout
powershell -NoProfile -ExecutionPolicy Bypass -Command "$l = New-WinUserLanguageList 'en-US'; $l[0].InputMethodTips.Clear(); $l[0].InputMethodTips.Add('0409:0000041F'); Set-WinUserLanguageList -LanguageList $l -Force" >nul
:: Explicitly hide the floating/tray Language Bar indicator (ENG)
reg add "HKCU\Software\Microsoft\CTF\LangBar" /v ShowStatus /t REG_DWORD /d 3 /f >nul
echo      - [OK] Language, input, and regional bases configured.

:: 4. Exhaustive Formatting Integrity & Lock Screen Synchronization
echo [*] Enforcing RTC alignment, AM/PM, TR Dates, Currency, and Metric System...
reg delete "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /f >nul 2>&1

:: Ensure service exists, configure NTP peers, and enable automatic boot start
sc query w32time >nul 2>&1 || w32tm /register >nul 2>&1
sc config w32time start= auto >nul 2>&1
net start w32time >nul 2>&1
w32tm /config /manualpeerlist:"pool.ntp.org,0x1 time.windows.com,0x1" /syncfromflags:manual /reliable:YES /update >nul 2>&1

:: [CURRENT USER] Time & Date (12-hour AM/PM, Dotted Date, Monday Start)
reg add "HKCU\Control Panel\International" /v iTime /t REG_SZ /d "0" /f >nul
reg add "HKCU\Control Panel\International" /v s1159 /t REG_SZ /d "AM" /f >nul
reg add "HKCU\Control Panel\International" /v s2359 /t REG_SZ /d "PM" /f >nul
reg add "HKCU\Control Panel\International" /v sTimeFormat /t REG_SZ /d "hh:mm:ss tt" /f >nul
reg add "HKCU\Control Panel\International" /v sShortTime /t REG_SZ /d "hh:mm tt" /f >nul
reg add "HKCU\Control Panel\International" /v sDate /t REG_SZ /d "." /f >nul
reg add "HKCU\Control Panel\International" /v sShortDate /t REG_SZ /d "dd.MM.yyyy" /f >nul
reg add "HKCU\Control Panel\International" /v iFirstDayOfWeek /t REG_SZ /d "0" /f >nul

:: [CURRENT USER] Numbers, Currency, Metric System, & Paper Size
reg add "HKCU\Control Panel\International" /v sDecimal /t REG_SZ /d "," /f >nul
reg add "HKCU\Control Panel\International" /v sThousand /t REG_SZ /d "." /f >nul
reg add "HKCU\Control Panel\International" /v sList /t REG_SZ /d ";" /f >nul
reg add "HKCU\Control Panel\International" /v sMonDecimalSep /t REG_SZ /d "," /f >nul
reg add "HKCU\Control Panel\International" /v sMonThousandSep /t REG_SZ /d "." /f >nul
reg add "HKCU\Control Panel\International" /v iMeasure /t REG_SZ /d "0" /f >nul
reg add "HKCU\Control Panel\International" /v iPaperSize /t REG_SZ /d "9" /f >nul
reg add "HKCU\Control Panel\International" /v sIntlSymbol /t REG_SZ /d "TRY" /f >nul

:: Turkish Lira Symbol | A4 (PDF, XPS)
powershell -NoProfile -Command "Set-ItemProperty -Path 'HKCU:\Control Panel\International' -Name 'sCurrency' -Value ([char]0x20BA) -Force" >nul
powershell -NoProfile -Command "Get-Printer | Where-Object { $_.Name -match 'PDF|XPS' } | Set-PrintConfiguration -PaperSize A4 -ErrorAction SilentlyContinue" >nul

:: [LOCK SCREEN] Nuke ghost system keyboards and execute XML structural clone
reg delete "HKEY_USERS\.DEFAULT\Keyboard Layout\Preload" /f >nul 2>&1
reg delete "HKEY_USERS\.DEFAULT\Keyboard Layout\Substitutes" /f >nul 2>&1

echo [*] Cloning Current User localization to System profile (Welcome Screen)...
(
echo ^<gs:GlobalizationServices xmlns:gs="urn:longhornGlobalizationUnattend"^>
echo     ^<gs:UserList^>
echo         ^<gs:User UserID="Current" CopySettingsToDefaultUserAcct="true" CopySettingsToSystemAcct="true"/^>
echo     ^</gs:UserList^>
echo ^</gs:GlobalizationServices^>
) > "%TEMP%\intl_sync.xml"
control intl.cpl,,/f:"%TEMP%\intl_sync.xml"
:: 3-second delay to allow the kernel to finish parsing the XML
timeout /t 3 /nobreak >nul

:: Flush state and restart Shell
powershell -NoProfile -ExecutionPolicy Bypass -Command "Stop-Process -Name ctfmon -Force -ErrorAction SilentlyContinue; Stop-Process -Name explorer -Force -ErrorAction SilentlyContinue" >nul

echo      - [OK] Comprehensive formatting cloned to User and System accounts.

:: 5. OneDrive Enterprise Policy Unblock
echo [*] Ensuring OneDrive synchronization engine is unblocked...
reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\OneDrive" /v DisableFileSyncNGSC /f >nul 2>&1
echo      - [OK] OneDrive sync policy verified.

:: 6. Classic Windows Photo Viewer Activation
echo [*] Registering classic Windows Photo Viewer file associations...
set "PV_KEY=HKLM\SOFTWARE\Microsoft\Windows Photo Viewer\Capabilities\FileAssociations"
for %%E in (.tif .tiff .png .bmp .jpeg .jpg .ico) do (
    reg add "%PV_KEY%" /v "%%E" /t REG_SZ /d "PhotoViewer.FileAssoc.Tiff" /f >nul
)
echo      - [OK] Photo Viewer associations registered.

echo ========================================================
echo    Setup routine complete.
echo    Run Win11Debloat next, then restart.
echo ========================================================

choice /c YN /m "Would you like to restart now, or wait until after debloating? (Y=Restart / N=Continue)"
if errorlevel 2 exit /b
if errorlevel 1 shutdown /r /t 5 /c "Restarting workstation in 5 seconds..."
```



# Debloat (LastUsedSettings.json)
```bash
{
    "Version":  "1.0",
    "Settings":  [
                     {
                         "Value":  true,
                         "Name":  "RemoveApps"
                     },
                     {
                         "Value":  "Microsoft.3DBuilder,Microsoft.Microsoft3DViewer,ACGMediaPlayer,ActiproSoftwareLLC,AdobeSystemsIncorporated.AdobePhotoshopExpress,Microsoft.WindowsAlarms,Amazon.com.Amazon,Asphalt8Airborne,AutodeskSketchBook,Microsoft.BingFinance,Microsoft.BingFoodAndDrink,Microsoft.BingHealthAndFitness,Microsoft.BingNews,Microsoft.BingSearch,Microsoft.BingSports,Microsoft.BingTranslator,Microsoft.BingTravel,Microsoft.BingWeather,king.com.BubbleWitch3Saga,CaesarsSlotsFreeCasino,king.com.CandyCrushSaga,king.com.CandyCrushSodaSaga,Clipchamp.Clipchamp,COOKINGFEVER,Microsoft.Windows.AIHub,Microsoft.549981C3F5F10,CyberLinkMediaSuiteEssentials,DellInc.DellDigitalDelivery,DellInc.DellMobileConnect,DellInc.DellSupportAssistforPCs,Microsoft.Windows.DevHome,DisneyMagicKingdoms,Disney.37853FC22B2CE,DrawboardPDF,Duolingo-LearnLanguagesforFree,EclipseManager,FACEBOOK.FACEBOOK,MicrosoftCorporationII.MicrosoftFamily,FarmVille2CountryEscape,Microsoft.WindowsFeedbackHub,Flipboard,Microsoft.Getstarted,HiddenCity,AD2F1837.HPAIExperienceCenter,AD2F1837.HPConnectedMusic,AD2F1837.HPConnectedPhotopoweredbySnapfish,AD2F1837.HPDesktopSupportUtilities,AD2F1837.HPEasyClean,AD2F1837.HPFileViewer,AD2F1837.HPJumpStarts,AD2F1837.HPPCHardwareDiagnosticsWindows,AD2F1837.HPPowerManager,AD2F1837.HPPrinterControl,AD2F1837.HPPrivacySettings,AD2F1837.HPQuickDrop,AD2F1837.HPQuickTouch,AD2F1837.HPRegistration,AD2F1837.HPSupportAssistant,AD2F1837.HPSureShieldAI,AD2F1837.HPSystemInformation,AD2F1837.HPWelcome,AD2F1837.HPWorkWell,HULULLC.HULUPLUS,Facebook.Instagram,iHeartRadio,E046963F.LenovoCompanion,LenovoCompanyLimited.LenovoVantageService,LGElectronics.LGMonitorApp,LinkedInforWindows,Sidia.LiveWallpaper,Microsoft.windowscommunicationsapps,MarchofEmpires,Microsoft.ZuneMusic,Microsoft.Messaging,Microsoft.M365Companions,XP9CXNGPPJ97XX,Microsoft.MicrosoftJournal,Microsoft.News,Microsoft.PCManager,MSTeams,MicrosoftTeams,Microsoft.Todos,Microsoft.MixedReality.Portal,Microsoft.ZuneVideo,AD2F1837.myHP,4DF9E0F8.Netflix,Microsoft.NetworkSpeedTest,NYTCrossword,Microsoft.MicrosoftOfficeHub,OneCalendar,Microsoft.OneConnect,Microsoft.Office.OneNote,Microsoft.OutlookForWindows,Microsoft.MSPaint,PandoraMediaInc,Microsoft.People,PhototasticCollage,PicsArt-PhotoStudio,PolarrPhotoEditorAcademicEdition,Microsoft.PowerAutomateDesktop,Microsoft.MicrosoftPowerBIForWindows,AmazonVideo.PrimeVideo,Microsoft.Print3D,MicrosoftCorporationII.QuickAssist,Microsoft.RemoteDesktop,flaregamesGmbH.RoyalRevolt,Microsoft.SkypeApp,SlingTV,Microsoft.MicrosoftSolitaireCollection,Microsoft.WindowsSoundRecorder,SpotifyAB.SpotifyMusic,Microsoft.MicrosoftStickyNotes,Microsoft.Office.Sway,BytedancePte.Ltd.TikTok,TuneInRadio,Microsoft.Whiteboard,Microsoft.StartExperiencesApp,Microsoft.WindowsMaps,WinZipUniversal,Microsoft.XboxApp",
                         "Name":  "Apps"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableClickToDo"
                     },
                     {
                         "Value":  true,
                         "Name":  "HideSearchTb"
                     },
                     {
                         "Value":  true,
                         "Name":  "HideHome"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableStartRecommended"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableRecall"
                     },
                     {
                         "Value":  true,
                         "Name":  "ShowKnownFileExt"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableBraveBloat"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableCopilot"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableTransparency"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableLocationServices"
                     },
                     {
                         "Value":  true,
                         "Name":  "TaskbarAlignLeft"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableStartPhoneLink"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableDeviceAutoAppDownload"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableEdgeAI"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableDesktopSpotlight"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableWidgets"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableDVR"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableSettingsHome"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableBing"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableFindMyDevice"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableLockscreenTips"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableNotifications"
                     },
                     {
                         "Value":  true,
                         "Name":  "PreventUpdateAutoReboot"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableDeliveryOptimization"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableSnapAssist"
                     },
                     {
                         "Value":  true,
                         "Name":  "HideTaskview"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableNotepadAI"
                     },
                     {
                         "Value":  true,
                         "Name":  "RevertContextMenu"
                     },
                     {
                         "Value":  true,
                         "Name":  "EnableEndTask"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableEdgeAds"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableBitlockerAutoEncryption"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableTelemetry"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableUpdateASAP"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableSuggestions"
                     },
                     {
                         "Value":  true,
                         "Name":  "HideGallery"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableGameBarIntegration"
                     },
                     {
                         "Value":  true,
                         "Name":  "HideOnedrive"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableSettings365Ads"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableMouseAcceleration"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableModernStandbyNetworking"
                     },
                     {
                         "Value":  true,
                         "Name":  "ExplorerToThisPC"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableStorageSense"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableDragTray"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableFastStartup"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableAISvcAutoStart"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableAnimations"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableStoreSearchSuggestions"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisablePaintAI"
                     },
                     {
                         "Value":  true,
                         "Name":  "DisableStickyKeys"
                     }
                 ]
}
```