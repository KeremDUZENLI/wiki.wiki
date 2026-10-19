# Backup & Restore
### SSH
##### Before Format
```bash
sshBackup="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/.ssh"
rm -rf "$sshBackup"
mkdir -p "$sshBackup"
cp -R ~/.ssh/* "$sshBackup/"
```

##### After Format
```bash
mkdir -p ~/.ssh
cp -R /run/media/$USER/SanDisk/SYNC_COLD/BACKUP/.ssh/* ~/.ssh/
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 644 ~/.ssh/known_hosts 2>/dev/null || true
```
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

##### Verify
```bash
ssh -T git@github.com   # type "yes"
```


### GitHub
##### Before Format
```bash
dirFrom="$HOME/GitHub"
dirTo="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/GitHub"

mkdir -p "$dirTo"
rsync -aP --delete "$dirFrom/" "$dirTo/"
```

##### After Format
```bash
dirFrom="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/GitHub"
dirTo="$HOME/GitHub"

mkdir -p "$dirTo"
rsync -aP --delete "$dirFrom/" "$dirTo/"
```

##### Verify
```bash
git config --global --add safe.directory "*"
git -C "$HOME/GitHub/wiki" status
```


### Thunderbird
##### Before Format
```bash
pkill -f thunderbird 2>/dev/null
while pgrep -f thunderbird >/dev/null; do
    sleep 1
done

backupDir="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/Thunderbird"
rm -rf "$backupDir"
mkdir -p "$backupDir"

cp -a "$HOME/.thunderbird/." "$backupDir/"
find "$backupDir" -type f \( -name "lock" -o -name ".parentlock" -o -name "*.sqlite-wal" -o -name "*.sqlite-shm" \) -delete
find "$backupDir" -type d \( -name "cache2" -o -name "startupCache" -o -name "shader-cache" \) -exec rm -rf {} +
```

##### After Format
```bash
pacman -S thunderbird
```
```bash
pkill -f thunderbird 2>/dev/null
targetDir="$HOME/.thunderbird"
mkdir -p "$targetDir"
cp -r /run/media/$USER/SanDisk/SYNC_COLD/BACKUP/Thunderbird/* "$targetDir/"
thunderbird --allow-downgrade &
```

##### Startup Apps
```bash
yay -S systray-x-common
```
```bash
Thunderbird → Add-ons & Themes → Extensions → SysTray-X
> Minimize : Default minimize
> Close    : Minimize main to tray, close children
> Icon     : Minimize to tray
> Startup  : Start application in tray
```
```bash
Preferences > LXQt Settings > Session Settings > Autostart
> Name: Thunderbird
> Command: thunderbird
> Wait for system tray
```

##### Other Settings
```bash
Thunderbird Start Page   : None
System Integration       : Minimize Start | No Check
Account hub              : None
Date and Time Formatting : Regional settings locale: Turkish (Turkey)
Start the week on        : Monday
```

##### Accounts Order
```bash
1. Close Thunderbird completely

2. Navigate to your Thunderbird profile folder
> ~/.thunderbird/<your‑profile>/ | %APPDATA%\Thunderbird\Profiles\<your‑profile>\

3. Open prefs.js
> user_pref("mail.accountmanager.accounts", "account1,account2,account3")
```



# Backup & Restore
### SSH
##### Before Format
```bash
sshBackup="/Volumes/SanDisk/SYNC_COLD/BACKUP/.ssh"
rm -rf "$sshBackup"
mkdir -p "$sshBackup"
COPYFILE_DISABLE=1 cp -R ~/.ssh/* "$sshBackup/"
```

##### After Format
```bash
mkdir -p ~/.ssh
cp -R /Volumes/SanDisk/SYNC_COLD/BACKUP/.ssh/* ~/.ssh/
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 644 ~/.ssh/known_hosts 2>/dev/null || true
```
```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

##### Verify
```bash
ssh -T git@github.com   # type "yes"
```


### GitHub
##### Before Format
```bash
dirFrom="$HOME/GitHub"
dirTo="/Volumes/SanDisk/SYNC_COLD/BACKUP/GitHub"

mkdir -p "$dirTo"
rsync -aP --delete "$dirFrom/" "$dirTo/"
```

##### After Format
```bash
dirFrom="/Volumes/SanDisk/SYNC_COLD/BACKUP/GitHub"
dirTo="$HOME/GitHub"

mkdir -p "$dirTo"
rsync -aP --delete "$dirFrom/" "$dirTo/"
```

##### Verify
```bash
git config --global --add safe.directory "*"
git -C "$HOME/GitHub/wiki" status
```




# Backup & Restore
### SSH
##### Before Format
```bash
$dirFrom = "$env:USERPROFILE\.ssh"
$dirTo   = "D:\SYNC_COLD\BACKUP\.ssh"

if (Test-Path $dirTo) { Remove-Item $dirTo -Recurse -Force }
New-Item -ItemType Directory -Path $dirTo -Force | Out-Null
Copy-Item -Path "$dirFrom\*" -Destination $dirTo -Recurse -Force
```

##### After Format
```bash
$dirFrom = "D:\SYNC_COLD\BACKUP\.ssh"
$dirTo   = "$env:USERPROFILE\.ssh"

if (-not (Test-Path $dirTo)) { New-Item -ItemType Directory -Path $dirTo -Force | Out-Null }
Copy-Item -Path "$dirFrom\*" -Destination $dirTo -Recurse -Force

icacls "$dirTo\id_ed25519" /inheritance:r
icacls "$dirTo\id_ed25519" /grant:r "$($env:USERNAME):(R)"
```
```bash
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service -Name ssh-agent
ssh-add "$env:USERPROFILE\.ssh\id_ed25519"
```

##### Verify
```bash
ssh -T git@github.com   # type "yes"
```


### GitHub
##### Before Format
```bash
$dirFrom = "$env:USERPROFILE\GitHub"
$dirTo   = "D:\SYNC_COLD\BACKUP\GitHub"

if (-not (Test-Path $dirTo)) { New-Item -ItemType Directory -Path $dirTo -Force | Out-Null }
robocopy "$dirFrom" "$dirTo" /MIR /R:1 /W:1 /NFL /NDL /NP
```

##### After Format
```bash
$dirFrom = "D:\SYNC_COLD\BACKUP\GitHub"
$dirTo   = "$env:USERPROFILE\GitHub"

if (-not (Test-Path $dirTo)) { New-Item -ItemType Directory -Path $dirTo -Force | Out-Null }
robocopy "$dirFrom" "$dirTo" /MIR /R:1 /W:1 /NFL /NDL /NP
```

##### Verify
```bash
git config --global --add safe.directory "*"
git -C "$env:USERPROFILE\GitHub\wiki" status
```


### Thunderbird
##### Before Format
```bash
Stop-Process -Name thunderbird -Force -ErrorAction SilentlyContinue

$dirFrom = "$env:APPDATA\Thunderbird"
$dirTo   = "D:\SYNC_COLD\BACKUP\Thunderbird"

if (Test-Path $dirTo) { Remove-Item $dirTo -Recurse -Force }
New-Item -ItemType Directory -Path $dirTo -Force | Out-Null
Copy-Item -Path "$dirFrom\*" -Destination $dirTo -Recurse -Force
```

##### After Format
```bash
Stop-Process -Name thunderbird -Force -ErrorAction SilentlyContinue

$dirFrom = "D:\SYNC_COLD\BACKUP\Thunderbird"
$dirTo   = "$env:APPDATA\Thunderbird"

if (-not (Test-Path $dirTo)) { New-Item -ItemType Directory -Path $dirTo -Force | Out-Null }
Copy-Item -Path "$dirFrom\*" -Destination $dirTo -Recurse -Force

& "C:\Program Files\Mozilla Thunderbird\thunderbird.exe" --allow-downgrade
```

##### Startup Apps
```bash
$targetExe = "C:\Program Files\Mozilla Thunderbird\thunderbird.exe"
$startupPath = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\Thunderbird.lnk"
$wshShell = New-Object -ComObject WScript.Shell
$shortcut = $wshShell.CreateShortcut($startupPath)
$shortcut.TargetPath = $targetExe
$shortcut.WindowStyle = 7
$shortcut.Save()
```