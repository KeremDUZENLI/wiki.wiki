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
regedit
```bash
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation
New DWORD (32-bit): RealTimeIsUniversal
Set value: 1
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