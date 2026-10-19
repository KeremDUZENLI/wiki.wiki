# SSH
### Before Format
```bash
dirFrom="$HOME/.ssh"
dirTo_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/.ssh"
dirTo_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/.ssh"
dirTo_Windows="D:/SYNC_COLD/BACKUP/.ssh"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirTo="$dirTo_Linux"
elif [ "$os_name" = "Darwin" ]; then
    dirTo="$dirTo_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirTo="$dirTo_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

if [ ! -d "${dirTo%/SYNC_COLD*}" ]; then
    echo "Error: External disk not found"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --delete-excluded
```


### After Format
```bash
dirFrom_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/.ssh"
dirFrom_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/.ssh"
dirFrom_Windows="D:/SYNC_COLD/BACKUP/.ssh"
dirTo="$HOME/.ssh"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirFrom="$dirFrom_Linux"
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    exit 1
fi

mkdir -p "$dirTo"
rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}"

if [[ "$os_name" == "Linux" || "$os_name" == "Darwin" ]]; then
    chmod 700 "$dirTo"
    chmod 600 "$dirTo/id_ed25519"
    chmod 644 "$dirTo/id_ed25519.pub"
    chmod 644 "$dirTo/known_hosts" 2>/dev/null || true
    eval "$(ssh-agent -s)"
    if [ "$os_name" = "Darwin" ]; then
        ssh-add --apple-use-keychain "$dirTo/id_ed25519"
    else
        ssh-add "$dirTo/id_ed25519"
    fi
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    icacls "$(cygpath -w "$dirTo/id_ed25519")" //inheritance:r
    icacls "$(cygpath -w "$dirTo/id_ed25519")" //grant:r "$USERNAME:(R)"
    powershell -Command "Set-Service -Name ssh-agent -StartupType Automatic; Start-Service -Name ssh-agent"
    ssh-add "$dirTo/id_ed25519"
fi
```

### Verify
```bash
ssh -T git@github.com   # type "yes"
```



# GitHub
### Before Format
```bash
dirFrom="$HOME/GitHub"
dirTo_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/GitHub"
dirTo_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/GitHub"
dirTo_Windows="D:/SYNC_COLD/BACKUP/GitHub"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirTo="$dirTo_Linux"
elif [ "$os_name" = "Darwin" ]; then
    dirTo="$dirTo_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirTo="$dirTo_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

if [ ! -d "${dirTo%/SYNC_COLD*}" ]; then
    echo "Error: External disk not found"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --delete-excluded
```


### After Format
```bash
dirFrom_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/GitHub"
dirFrom_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/GitHub"
dirFrom_Windows="D:/SYNC_COLD/BACKUP/GitHub"
dirTo="$HOME/GitHub"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirFrom="$dirFrom_Linux"
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    exit 1
fi

mkdir -p "$dirTo"
rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}"
```


### Verify
```bash
git config --global --add safe.directory "*"
git -C "$HOME/GitHub/wiki" status
```



# Thunderbird
### Before Format
```bash
dirFrom_Linux="$HOME/.thunderbird"
dirFrom_MacOS="$HOME/Library/Thunderbird"
dirFrom_Windows="${APPDATA//\\//}/Thunderbird"

dirTo_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/Thunderbird"
dirTo_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/Thunderbird"
dirTo_Windows="D:/SYNC_COLD/BACKUP/Thunderbird"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirFrom="$dirFrom_Linux"
    dirTo="$dirTo_Linux"
    pkill -f -i thunderbird 2>/dev/null || true
    while pgrep -f -i thunderbird >/dev/null; do sleep 1; done
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
    dirTo="$dirTo_MacOS"
    pkill -f -i thunderbird 2>/dev/null || true
    while pgrep -f -i thunderbird >/dev/null; do sleep 1; done
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
    dirTo="$dirTo_Windows"
    taskkill //IM thunderbird.exe 2>/dev/null || true
    while tasklist 2>/dev/null | grep -i "thunderbird.exe" >/dev/null; do sleep 1; done
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

if [ ! -d "${dirTo%/SYNC_COLD*}" ]; then
    echo "Error: External disk not found"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --exclude="cache2/**" \
  --exclude="startupCache/**" \
  --exclude="shader-cache/**" \
  --exclude="datareporting/archived/**" \
  --exclude="lock" \
  --exclude=".parentlock" \
  --exclude="parent.lock" \
  --exclude="*.sqlite-wal" \
  --exclude="*.sqlite-shm" \
  --delete-excluded \
  --log-file "$HOME/Desktop/BACKUP_Thunderbird_BeforeFormat.log"
```

##### After Format
```bash
pacman -S thunderbird
```
```bash
dirFrom_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/Thunderbird"
dirFrom_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/Thunderbird"
dirFrom_Windows="D:/SYNC_COLD/BACKUP/Thunderbird"

dirTo_Linux="$HOME/.thunderbird"
dirTo_MacOS="$HOME/Library/Thunderbird"
dirTo_Windows="${APPDATA//\\//}/Thunderbird"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirFrom="$dirFrom_Linux"
    dirTo="$dirTo_Linux"
    pkill -f -i thunderbird 2>/dev/null || true
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
    dirTo="$dirTo_MacOS"
    pkill -f -i thunderbird 2>/dev/null || true
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
    dirTo="$dirTo_Windows"
    taskkill //IM thunderbird.exe 2>/dev/null || true
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    exit 1
fi

mkdir -p "$dirTo"
rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}"

if [ "$os_name" = "Linux" ]; then
    thunderbird --allow-downgrade &
elif [ "$os_name" = "Darwin" ]; then
    /Applications/Thunderbird.app/Contents/MacOS/thunderbird --allow-downgrade &
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    "/c/Program Files/Mozilla Thunderbird/thunderbird.exe" --allow-downgrade &
fi
```


### Other Settings
```bash
Thunderbird Start Page   : None
System Integration       : Minimize Start | No Check
Account hub              : None
Date and Time Formatting : Regional settings locale: Turkish (Turkey)
Start the week on        : Monday
```


### Accounts Order
```bash
1. Close Thunderbird completely

2. Navigate to your Thunderbird profile folder
> Linux   : ~/.thunderbird/<your-profile>/
> MacOS   : ~/Library/Thunderbird/Profiles/<your-profile>/
> Windows : %APPDATA%\Thunderbird\Profiles\<your-profile>\

3. Open prefs.js
> user_pref("mail.accountmanager.accounts", "account1,account2,account3")
```


### Startup Apps
##### Linux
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

##### Windows
```bash
$targetExe = "C:\Program Files\Mozilla Thunderbird\thunderbird.exe"
$startupPath = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\Thunderbird.lnk"
$wshShell = New-Object -ComObject WScript.Shell
$shortcut = $wshShell.CreateShortcut($startupPath)
$shortcut.TargetPath = $targetExe
$shortcut.WindowStyle = 7
$shortcut.Save()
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