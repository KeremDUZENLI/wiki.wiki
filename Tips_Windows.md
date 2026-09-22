# Regedit
### Classic Right-Click Menu
```bash
HKEY_CURRENT_USER\SOFTWARE\CLASSES\CLSID
New > Key: {86ca1aa0-34aa-4e8b-a509-50c905bae2a2}
New > Key: InprocServer32 | Value: **leave it blank**
```

### Disable Background Apps
```bash
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows
New > Key: AppPrivacy
New > DWORD (32-bit): LetAppsRunInBackground | Value: 2   # 0:let users control | 1:disable all | 2:enable all
```

### Disable Web Results (Windows Start Menu)
```bash
HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Search
New > DWORD (32-bit): BingSearchEnabled | Value: 0
CortanaConsent | Value: 0

HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows
New > Key: Explorer
New > DWORD (32-bit): DisableSearchBoxSuggestions | Value: 1
```

### Disable Recommended (Windows Start Menu)
```bash
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer
New > DWORD (32-bit): NoRecentDocsHistory | Value: 1

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced
New > DWORD (32-bit): ShowFrequent     | Value: 0
New > DWORD (32-bit): Start_TrackApps  | Value: 0
New > DWORD (32-bit): Start_TrackDocs  | Value: 0
New > DWORD (32-bit): Start_TrackProgs | Value: 0
```

### Time Format
```bash
HKEY_CURRENT_USER\Control Panel\International

Edit > sTimeFormat:
hh:mm:ss tt
Edit > sShortTime:
hh:mm tt
```

### Time Sync
```bash
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation
New DWORD (32-bit): RealTimeIsUniversal
Set value: 1
```



# System
### Turn Off Hibernate
cmd (admin):
```cmd
powercfg -h off
```

### Free up disk
1. Disk Cleanup
2. PowerShell (admin)
```cmd
Set-WindowsReservedStorageState -State disabled
```

### Installed Apps
```bash
Get-ItemProperty HKLM:\Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*, HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* | Select-Object DisplayName | Where-Object { $_.DisplayName -ne $null } | Sort-Object DisplayName | Out-File "$env:USERPROFILE\Desktop\Installed_Apps.txt"
```



# OneDrive
1. purge leftovers
```bash
rd /s /q "%LocalAppData%\Microsoft\OneDrive"
rd /s /q "%ProgramData%\Microsoft OneDrive"
rd /s /q "C:\OneDriveTemp"
rd /s /q "%UserProfile%\OneDrive"
```

2. regedit > delete
```bash
HKEY_CURRENT_USER\SOFTWARE\Microsoft\OneDrive
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\OneDrive
```

3. regedit > change
```bash
HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\OneDrive
New > DWORD (32-bit): DisableFileSyncNGSC | Value: 0   # create only if it doesn’t exist
```



# Backup
### SSH
```bash
Copy-Item -Path "$env:USERPROFILE\.ssh" -Destination "$env:USERPROFILE\Desktop\.ssh" -Recurse -Force
```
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

### Thunderbird
```bash
Copy-Item -Path "$env:APPDATA\Thunderbird" -Destination "$env:USERPROFILE\Desktop\Thunderbird" -Recurse -Force
```
```bash
Copy-Item -Path "D:\BACKUP\Thunderbird\*" -Destination "$env:APPDATA\Thunderbird\" -Recurse -Force
```

### Postgres
```bash
& "C:\Program Files\PostgreSQL\17\bin\pg_dumpall.exe" -U postgres > "$env:USERPROFILE\Desktop\Postgres.sql"
```
```bash
& "C:\Program Files\PostgreSQL\17\bin\psql.exe" -U postgres -f "D:\BACKUP\Postgres.sql"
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