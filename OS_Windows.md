## 🔁 Dual Boot
##### Boot Management
CMD (admin)
```cmd
bcdedit /export c:\bcdbackup
bcdedit /v
bcdedit /delete {identifier}
````

##### Time Sync
regedit
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation
New DWORD (32-bit): RealTimeIsUniversal
Set value: 1
```

---

## Windows 11
##### Classic Right-Click Menu
regedit
```
1. HKEY_CURRENT_USER\SOFTWARE\CLASSES\CLSID
2. Right-click the **CLSID** key:
* `New > Key`, name it:
{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}
4. Inside that key:
* Right-click it, choose `New > Key`, name it:
`InprocServer32`
5. Double-click the default value in `InprocServer32`, and **leave it blank**.
6. Close Registry Editor and **restart** the system.

##### Turn Off Hibernate
CMD (admin):
```cmd
powercfg -h off
```

##### Free up disk
1. Disk Cleanup
2. PowerShell (admin)
```cmd
Set-WindowsReservedStorageState -State disabled
```