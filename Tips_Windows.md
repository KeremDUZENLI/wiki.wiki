# Programs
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


### OneDrive Business (File Explorer Top Menu Remove)
```bash
# 1. Discover and suppress all dynamic CLSIDs bound to Debreceni Egyetem
Get-ChildItem "HKCU:\Software\Classes\CLSID" -ErrorAction SilentlyContinue | ForEach-Object {
    $defaultVal = (Get-ItemProperty -Path $_.PSPath -ErrorAction SilentlyContinue).'(default)'
    if ($defaultVal -like "*Debreceni Egyetem*") {
        Set-ItemProperty -Path $_.PSPath -Name "System.IsPinnedToNameSpaceTree" -Value 0 -Type DWord
        Write-Host "[+] Suppressed root namespace: $defaultVal ($($_.PSChildName))"
    }
}

# 2. Remove Desktop NameSpace link if registered by tenant policy
$namespacePath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Desktop\NameSpace"
Get-ChildItem $namespacePath -ErrorAction SilentlyContinue | ForEach-Object {
    $defaultVal = (Get-ItemProperty -Path $_.PSPath -ErrorAction SilentlyContinue).'(default)'
    if ($defaultVal -like "*Debreceni Egyetem*") {
        Remove-Item -Path $_.PSPath -Recurse -Force
        Write-Host "[+] Removed desktop namespace entry: $($_.PSChildName)"
    }
}

# 3. Restart Windows Explorer shell to refresh tree hierarchy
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
if (!(Test-Path -Path $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE -Force
}

@'

# ==============================================================================
# Application Lifecycle & State Management (Windows / PowerShell)
# ==============================================================================

function uninstall-app {
    [CmdletBinding()]
    param (
        [Parameter(Mandatory = $true)]
        [string]$AppName
    )

    if ([string]::IsNullOrWhiteSpace($AppName) -or$AppName.Trim().Length -lt 2) {
        Write-Error "Provide a valid application name (minimum 2 characters)."
        return
    }

    $AppName =$AppName.Trim()
    Write-Host "[*] Locating artifacts and processes for: $AppName" -ForegroundColor Cyan

    $targetsToDelete = @()

    # 1. Candidate paths in AppData and Program roots
    $searchPaths = @(
        (Join-Path $env:APPDATA$AppName),
        (Join-Path $env:LOCALAPPDATA$AppName),
        (Join-Path $env:LOCALAPPDATA "Programs\$AppName"),
        (Join-Path $env:APPDATA "$AppName-updater"),
        (Join-Path $env:LOCALAPPDATA "$AppName-updater")
    )

    foreach ($path in$searchPaths) {
        if (Test-Path -Path $path) {
            $targetsToDelete +=$path
        }
    }

    # 2. Check User Registry Key
    $userRegPath = "HKCU:\Software\$AppName"
    $hasRegistryKey = Test-Path -Path$userRegPath

    if ($targetsToDelete.Count -eq 0 -and -not$hasRegistryKey) {
        Write-Host "[-] No local AppData or Registry artifacts found for: $AppName" -ForegroundColor Yellow
    } else {
        Write-Host "`n[!] The following paths are staged for permanent deletion:" -ForegroundColor Red
        foreach ($item in $targetsToDelete) {
            Write-Host "  -> $item"
        }
        if ($hasRegistryKey) {
            Write-Host "  -> Registry Key: $userRegPath"
        }
    }

    # 3. Interactive confirmation barrier
    $confirmation = Read-Host "`nExecute uninstallation and artifact purge? (y/N)"
    if ($confirmation -notmatch "^[Yy]$") {
        Write-Host "[-] Aborted. No changes were made." -ForegroundColor Yellow
        return
    }

    # 4. Stop running processes
    Stop-Process -Name $AppName -Force -ErrorAction SilentlyContinue

    # 5. Invoke Winget uninstallation if supported
    Write-Host "[*] Attempting uninstallation via Winget..." -ForegroundColor Cyan
    winget uninstall --name $AppName --silent 2>$null

    # 6. Delete staged directories and registry keys
    foreach ($path in$targetsToDelete) {
        Write-Host "  -> Removing directory: $path" -ForegroundColor Yellow
        Remove-Item -Path $path -Recurse -Force -ErrorAction SilentlyContinue
    }

    if ($hasRegistryKey) {
        Write-Host "  -> Evicting registry hive: $userRegPath" -ForegroundColor Yellow
        Remove-Item -Path $userRegPath -Recurse -Force -ErrorAction SilentlyContinue
    }

    Write-Host "[+] Uninstallation completed for: $AppName" -ForegroundColor Green
}

function find-orphan {
    [CmdletBinding()]
    param()

    Write-Host "[*] Indexing installed software via Windows Registry..." -ForegroundColor Cyan

    $uninstallKeys = @(
        "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*",
        "HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*",
        "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
    )

    $installedApps = Get-ItemProperty$uninstallKeys -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName } |
        Select-Object -ExpandProperty DisplayName

    $scanPaths = @($env:APPDATA, $env:LOCALAPPDATA)$systemFolders = @(
        "Microsoft", "Packages", "Temp", "VirtualStore", "ConnectedDevicesPlatform",
        "D3DSCache", "CrashDumps", "Publishers", "Programs"
    )

    Write-Host "[*] Auditing AppData directories for unmapped state..." -ForegroundColor Cyan

    foreach ($base in$scanPaths) {
        if (-not (Test-Path $base)) { continue }
        Write-Host "Scanning: $base" -ForegroundColor Yellow

        $folders = Get-ChildItem -Path$base -Directory -ErrorAction SilentlyContinue

        foreach ($folder in$folders) {
            if ($systemFolders -contains$folder.Name) { continue }

            $matched =$false
            foreach ($app in$installedApps) {
                if ($app -like "*$($folder.Name)*" -or $folder.Name -like "*$app*") {
                    $matched =$true
                    break
                }
            }

            if (-not $matched) {
                Write-Host "  -> Unmapped candidate: $($folder.FullName)" -ForegroundColor Red
            }
        }
    }
}

function purge-orphan {
    [CmdletBinding()]
    param (
        [Parameter(Mandatory = $true)]
        [string]$Target
    )

    if ([string]::IsNullOrWhiteSpace($Target) -or$Target.Trim().Length -lt 2) {
        Write-Error "Target identifier must contain at least 2 characters."
        return
    }

    $Target =$Target.Trim()
    Write-Host "[*] Staging artifacts matching target: $Target" -ForegroundColor Cyan

    $targetsToDelete = @()$candidatePaths = @(
        (Join-Path $env:APPDATA$Target),
        (Join-Path $env:LOCALAPPDATA$Target),
        (Join-Path $env:LOCALAPPDATA "Programs\$Target"),
        (Join-Path $env:APPDATA "$Target-updater"),
        (Join-Path $env:LOCALAPPDATA "$Target-updater")
    )

    foreach ($path in$candidatePaths) {
        if (Test-Path -Path $path) {
            $targetsToDelete +=$path
        }
    }

    $userRegPath = "HKCU:\Software\$Target"
    $hasRegistryKey = Test-Path -Path$userRegPath

    if ($targetsToDelete.Count -eq 0 -and -not$hasRegistryKey) {
        Write-Host "[-] No residual artifacts found matching: $Target" -ForegroundColor Yellow
        return
    }

    Write-Host "`n[!] The following residual paths are staged for permanent deletion:" -ForegroundColor Red
    foreach ($item in $targetsToDelete) {
        Write-Host "  -> $item"
    }
    if ($hasRegistryKey) {
        Write-Host "  -> Registry Key: $userRegPath"
    }

    $confirmation = Read-Host "`nPermanently remove these residual items? (y/N)"
    if ($confirmation -notmatch "^[Yy]$") {
        Write-Host "[-] Aborted. No items were removed." -ForegroundColor Yellow
        return
    }

    foreach ($path in$targetsToDelete) {
        Write-Host "  -> Deleting: $path" -ForegroundColor Yellow
        Remove-Item -Path $path -Recurse -Force -ErrorAction SilentlyContinue
    }

    if ($hasRegistryKey) {
        Write-Host "  -> Evicting registry hive: $userRegPath" -ForegroundColor Yellow
        Remove-Item -Path $userRegPath -Recurse -Force -ErrorAction SilentlyContinue
    }

    Write-Host "[+] Purge completed for: $Target" -ForegroundColor Green
}
'@ | Out-File -FilePath $PROFILE -Append -Encoding utf8

. $PROFILE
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



# Backup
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
Copy-Item -Path "$env:APPDATA\Thunderbird" -Destination "$env:USERPROFILE\Desktop\Thunderbird" -Recurse -Force
```
##### After Format
```bash
Copy-Item -Path "D:\BACKUP\Thunderbird\*" -Destination "$env:APPDATA\Thunderbird\" -Recurse -Force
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



# Before_Debloat.bat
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

:: 2. UI, Keyboard Layout, and Regional Culture Initialization
echo [*] Enforcing English UI with exclusive Turkish Q layout and Turkish regional formats...
powershell -NoProfile -ExecutionPolicy Bypass -Command ^
    "$l = New-WinUserLanguageList 'en-US'; " ^
    "$l[0].InputMethodTips.Clear(); " ^
    "$l[0].InputMethodTips.Add('0409:0000041F'); " ^
    "Set-WinUserLanguageList -LanguageList $l -Force; " ^
    "Set-Culture -CultureInfo 'tr-TR'; " ^
    "Set-WinUILanguageOverride -Language 'en-US'; " ^
    "Stop-Process -Name ctfmon -Force -ErrorAction SilentlyContinue" >nul
echo      - [OK] Language, input, and regional formats configured.

:: 3. Kernel Power & Storage Footprint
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

:: 4. Time Format & RTC Integrity
echo [*] Enforcing local RTC alignment, registering w32time, and locking 12-hour AM/PM...
reg delete "HKLM\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /f >nul 2>&1

:: Ensure service exists, configure NTP peers, and enable automatic boot start (100% offline-safe)
sc query w32time >nul 2>&1 || w32tm /register >nul 2>&1
sc config w32time start= auto >nul 2>&1
net start w32time >nul 2>&1
w32tm /config /manualpeerlist:"pool.ntp.org,0x1 time.windows.com,0x1" /syncfromflags:manual /reliable:YES /update >nul 2>&1

reg add "HKCU\Control Panel\International" /v sTimeFormat /t REG_SZ /d "hh:mm:ss tt" /f >nul
reg add "HKCU\Control Panel\International" /v sShortTime /t REG_SZ /d "hh:mm tt" /f >nul
echo      - [OK] Time subsystem configured.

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