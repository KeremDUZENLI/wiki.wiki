# 🔁 Dual Boot
## Boot Management
cmd (admin)
```cmd
bcdedit /export c:\bcdbackup
bcdedit /v
bcdedit /delete {identifier}
````

## Time Sync
regedit
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation
New DWORD (32-bit): RealTimeIsUniversal
Set value: 1
```

---

# Windows 11
## Classic Right-Click Menu
regedit
```
HKEY_CURRENT_USER\SOFTWARE\CLASSES\CLSID
New > Key: {86ca1aa0-34aa-4e8b-a509-50c905bae2a2}
New > Key: InprocServer32 | Value: **leave it blank**
```

## Disable Web Results in Windows Start Menu
regedit
```
HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Search
New > DWORD (32-bit): BingSearchEnabled | Value: 0
CortanaConsent | Value: 0

HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows
New > Key: Explorer
New > DWORD (32-bit): DisableSearchBoxSuggestions | Value: 1
```

## Turn Off Hibernate
cmd (admin):
```cmd
powercfg -h off
```

## Free up disk
1. Disk Cleanup
2. PowerShell (admin)
```cmd
Set-WindowsReservedStorageState -State disabled
```