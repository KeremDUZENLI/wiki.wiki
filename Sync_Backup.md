# Rclone Setup
### Install
##### Linux
```bash
pacman -S rclone
```
```bash
pacman -S fuse3
````

##### MacOS
```bash
brew install rclone
```
```bash
brew install --cask macfuse
```

##### Windows
```bash
winget install Rclone.Rclone
```
```bash
winget install WinFsp.WinFsp
```


### Options
```bash
os_name="$(uname -s)"
if [ "$os_name" = "Darwin" ]; then
    TARGET_RC="$HOME/.zshrc"
elif [ "$os_name" = "Linux" ]; then
    TARGET_RC="$HOME/.bashrc"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    TARGET_RC="$HOME/.bashrc"
    if [ ! -f "$HOME/.bash_profile" ] || ! grep -q ".bashrc" "$HOME/.bash_profile"; then
        echo 'test -f ~/.bashrc && source ~/.bashrc' >> "$HOME/.bash_profile"
    fi
else
    echo "Error: Unsupported operating system: $os_name"
    return 1 2>/dev/null || exit 1
fi

# Safely remove only the Rclone block without deleting subsequent profile settings
sed -i.bak '/# >>> RCLONE OPTS >>>/,/# <<< RCLONE OPTS <<</d' "$TARGET_RC" 2>/dev/null || true

cat << 'EOF' >> "$TARGET_RC"
# >>> RCLONE OPTS >>>
# ==============================================================================
# Rclone Sync Options
# ==============================================================================
OPTS=(
  --progress
  --log-level=INFO
  --transfers=4
  --checkers=8
  --fast-list
  --modify-window=2s
  --onedrive-chunk-size=100M
  --skip-links
  --drive-skip-gdocs

  # -- System & IDE Metadata Exclusions (Win11 / Sonoma / Arch) --
  --exclude=".idea/**"
  --exclude="Downloads/**"
  --exclude="desktop.ini"
  --exclude="Thumbs.db"
  --exclude="ehthumbs.db"
  --exclude="*.stackdump"
  --exclude='~$*'
  --exclude=".*.swp"
  --exclude=".*.swo"
  --exclude=".fuse_hidden*"
  --exclude=".directory"
  --exclude="**/._*"
  --exclude=$'Icon\r'
  --exclude=".DS_Store"
  --exclude=".AppleDouble/**"
  --exclude=".DocumentRevisions-V100/**"
  --exclude=".Trash/**"
  --exclude=".Trash-*/**"
  --exclude=".Spotlight-V100/**"
  --exclude=".fseventsd/**"
  --exclude=".TemporaryItems/**"
  --exclude=".tmp.drivetree*"
  --exclude=".849C9593*"
  --exclude="lost+found/**"
  --exclude='$RECYCLE.BIN/**'
  --exclude="System Volume Information/**"

  # -- Python, Node & LaTeX Exclusions --
  --exclude="venv/**"
  --exclude=".venv/**"
  --exclude="__pycache__/**"
  --exclude=".pytest_cache/**"
  --exclude=".ipynb_checkpoints/**"
  --exclude="node_modules/**"
  --exclude="*.aux"
  --exclude="*.fdb_latexmk"
  --exclude="*.fls"
  --exclude="*.synctex.gz"

  # -- Unity & C# Exclusions --
  --exclude="Library/**"
  --exclude="Temp/**"
  --exclude="Logs/**"
  --exclude="Obj/**"
  --exclude="obj/**"
  --exclude="bin/**"
  --exclude="Build/**"
  --exclude="Builds/**"
  --exclude="UserSettings/**"
  --exclude="MemoryCaptures/**"
  --exclude="Recordings/**"
  --exclude="build/**"
  --exclude="dist/**"
  --exclude="*.csproj"
  --exclude="*.sln"
  --exclude="*.slnx"
)
# <<< RCLONE OPTS <<<
EOF

source "$TARGET_RC"
```



# Rclone
### Before Format
```bash
dirFrom_Linux="$HOME/.config/rclone"
dirFrom_MacOS="$HOME/.config/rclone"
dirFrom_Windows="${APPDATA//\\//}/rclone"

dirTo_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/Rclone"
dirTo_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/Rclone"
dirTo_Windows="D:/SYNC_COLD/BACKUP/Rclone"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirFrom="$dirFrom_Linux"
    dirTo="$dirTo_Linux"
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
    dirTo="$dirTo_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
    dirTo="$dirTo_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    return 1 2>/dev/null || exit 1
fi

if [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    checkDir="${dirTo%%/SYNC_COLD*}/"
else
    checkDir="${dirTo%/SYNC_COLD*}"
fi

if [ ! -d "$checkDir" ]; then
    echo "Error: External disk not found at $checkDir"
    return 1 2>/dev/null || exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --delete-excluded
```


### After Format
```bash
dirFrom_Linux="/run/media/$USER/SanDisk/SYNC_COLD/BACKUP/Rclone"
dirFrom_MacOS="/Volumes/SanDisk/SYNC_COLD/BACKUP/Rclone"
dirFrom_Windows="D:/SYNC_COLD/BACKUP/Rclone"

dirTo_Linux="$HOME/.config/rclone"
dirTo_MacOS="$HOME/.config/rclone"
dirTo_Windows="${APPDATA//\\//}/rclone"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    dirFrom="$dirFrom_Linux"
    dirTo="$dirTo_Linux"
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
    dirTo="$dirTo_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
    dirTo="$dirTo_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    return 1 2>/dev/null || exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    return 1 2>/dev/null || exit 1
fi

mkdir -p "$dirTo"
rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}"
```


### Verify
```bash
rclone listremotes
```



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
    return 1 2>/dev/null || exit 1
fi

# Extract base check path safely with trailing slash for Windows drives
if [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    checkDir="${dirTo%%/SYNC_COLD*}/"
else
    checkDir="${dirTo%/SYNC_COLD*}"
fi

if [ ! -d "$checkDir" ]; then
    echo "Error: External disk not found at $checkDir"
    return 1 2>/dev/null || exit 1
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
    return 1 2>/dev/null || exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    return 1 2>/dev/null || exit 1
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
    return 1 2>/dev/null || exit 1
fi

if [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    checkDir="${dirTo%%/SYNC_COLD*}/"
else
    checkDir="${dirTo%/SYNC_COLD*}"
fi

if [ ! -d "$checkDir" ]; then
    echo "Error: External disk not found at $checkDir"
    return 1 2>/dev/null || exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --exclude="Obj/**" \
  --exclude="Temp/**" \
  --exclude="build/**" \
  --exclude="dist/**" \
  --exclude="venv/**" \
  --exclude=".venv/**" \
  --exclude=".env" \
  --exclude="__pycache__/**" \
  --exclude=".pytest_cache/**" \
  --exclude=".ipynb_checkpoints/**" \
  --exclude="Downloads/**" \
  --exclude="node_modules/**" \
  --exclude="Library/**" \
  --exclude="Logs/**" \
  --exclude="UserSettings/**" \
  --exclude=".vscode/**" \
  --exclude="*.csproj" \
  --exclude="*.sln" \
  --exclude="*.slnx" \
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
    return 1 2>/dev/null || exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    return 1 2>/dev/null || exit 1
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
    taskkill //F //IM thunderbird.exe 2>/dev/null || true
    while tasklist 2>/dev/null | grep -i "thunderbird.exe" >/dev/null; do sleep 1; done
else
    echo "Error: Unsupported operating system: $os_name"
    return 1 2>/dev/null || exit 1
fi

if [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    checkDir="${dirTo%%/SYNC_COLD*}/"
else
    checkDir="${dirTo%/SYNC_COLD*}"
fi

if [ ! -d "$checkDir" ]; then
    echo "Error: External disk not found at $checkDir"
    return 1 2>/dev/null || exit 1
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
  --delete-excluded
```


### After Format
```bash
# Linux   : pacman -S thunderbird
# MacOS   : brew install --cask thunderbird
# Windows : winget install Mozilla.Thunderbird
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
    while pgrep -f -i thunderbird >/dev/null; do sleep 1; done
elif [ "$os_name" = "Darwin" ]; then
    dirFrom="$dirFrom_MacOS"
    dirTo="$dirTo_MacOS"
    pkill -f -i thunderbird 2>/dev/null || true
    while pgrep -f -i thunderbird >/dev/null; do sleep 1; done
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    dirFrom="$dirFrom_Windows"
    dirTo="$dirTo_Windows"
    taskkill //F //IM thunderbird.exe 2>/dev/null || true
    while tasklist 2>/dev/null | grep -i "thunderbird.exe" >/dev/null; do sleep 1; done
else
    echo "Error: Unsupported operating system: $os_name"
    return 1 2>/dev/null || exit 1
fi

if [ ! -d "$dirFrom" ]; then
    echo "Error: Backup directory not found at $dirFrom"
    return 1 2>/dev/null || exit 1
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
powershell -Command '
  $targetExe = "C:\Program Files\Mozilla Thunderbird\thunderbird.exe"
  $startupPath = "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\Thunderbird.lnk"
  $wshShell = New-Object -ComObject WScript.Shell
  $shortcut = $wshShell.CreateShortcut($startupPath)
  $shortcut.TargetPath = $targetExe
  $shortcut.WindowStyle = 7
  $shortcut.Save()
'
```

---

# Cleaning
### Metadata Cleaner
```bash
# Run in target folder
find . -depth "(" \
  -name "desktop.ini" -o \
  -name "Thumbs.db" -o \
  -name '~$*' -o \
  -name "._*" -o \
  -name ".DS_Store" -o \
  -name $'Icon\r' -o \
  -name ".tmp.drivetree*" -o \
  -name ".849C9593*" -o \
  -path "*/.Trash*" \
")" -delete
```


### GitHub Cleaner
```bash
targetDir="$HOME/GitHub"

# 1. Calculate stats BEFORE cleaning
sizeBefore=$(du -sh "$targetDir" | cut -f1)
foldersBefore=$(find "$targetDir" -mindepth 1 -type d | wc -l | tr -d ' ')
filesBefore=$(find "$targetDir" -type f | wc -l | tr -d ' ')

echo "Cleaning GitHub cache bloat..."

# 2. Prune build directories and compiler artifacts
find "$targetDir" -mindepth 2 "(" \
  -type d "(" \
    -name "Obj" -o \
    -name "Temp" -o \
    -name "build" -o \
    -name "dist" -o \
    -name "venv" -o \
    -name ".venv" -o \
    -name "__pycache__" -o \
    -name ".pytest_cache" -o \
    -name ".ipynb_checkpoints" -o \
    -name "Downloads" -o \
    -name "node_modules" -o \
    -name "Library" -o \
    -name "Logs" -o \
    -name "UserSettings" -o \
    -name ".vscode" \
  ")" -prune -exec rm -rf {} + -o \
  -type f "(" \
    -name "*.csproj" -o \
    -name "*.sln" -o \
    -name "*.slnx" -o \
    -name ".DS_Store" -o \
    -name "._*" -o \
    -name "Thumbs.db" -o \
    -name "desktop.ini" \
  ")" -exec rm -f {} + \
")"

# 3. Calculate stats AFTER cleaning
sizeAfter=$(du -sh "$targetDir" | cut -f1)
foldersAfter=$(find "$targetDir" -mindepth 1 -type d | wc -l | tr -d ' ')
filesAfter=$(find "$targetDir" -type f | wc -l | tr -d ' ')

# 4. Display clean summary
echo ""
echo "================ CLEANUP SUMMARY ================"
echo "Beginning : $sizeBefore | $foldersBefore Folders | $filesBefore Files"
echo "End       : $sizeAfter | $foldersAfter Folders | $filesAfter Files"
echo "================================================="
```