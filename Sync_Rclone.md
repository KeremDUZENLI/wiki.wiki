# Setup
### Config
##### GoogleDrive
```bash
# Google Cloud API Credential Create
https://console.cloud.google.com

Level_1-Project  : ☰ > IAM & Admin > Settings
└── Organization : None | aiesec.org.br
└── Project name : Rclone-GoogleDrive-Personal | Rclone-GoogleDrive-Aiesec

Level_2-App   : ☰ > APIs & Services > OAuth consent screen
└── User type : External | Internal
> Branding
└── App Information
  └── App name : Rclone-App
  └── User support email : XXX@gmail.com | XXX@aiesec.org.br
└── App domain
  └── Application home page           : https://rclone.org
  └── Application privacy policy link : https://rclone.org/privacy/
└── Authorized domains
  └── Authorized domain 1 : rclone.org
└── Developer contact information
  └── Email addresses : XXX@gmail.com | XXX@aiesec.org.br
> Audience
└── Publishing status : In production | None
└── User type         : External | Internal

Level_3-Client : ☰ > APIs & Services > Credentials
> OAuth 2.0 Client IDs
└── Rclone-Client
  └── Type : Desktop app
  └── Name : Rclone-Client
  └── Additional information (visible in full screen)
    └── Client ID
    └── Client secret

# Google Drive API Enable
https://console.developers.google.com/apis/api/drive.googleapis.com/overview?project=430144072377
```
```bash
rclone config

n) New remote
n/s/q                 > n
name                  > GoogleDrive-Personal | GoogleDrive-Aiesec
Storage               > drive
client_id             > ****.apps.googleusercontent.com
client_secret         > ****XXXX
scope                 > 1
service_account_file  > 
Edit advanced config? > n
Use web browser?      > y
Configure Shared Drive> n
Keep this remote?     > y
e/n/d/r/c/s/q         > q
```
```bash
rclone about GoogleDrive-Personal:
rclone about GoogleDrive-Aiesec:
```


##### OneDrive
```bash
rclone config

n) New remote
n/s/q                 > n
name                  > OneDrive-Unideb | OneDrive-Kunstuni
Storage               > onedrive
client_id             > 
client_secret         > 
region                > 1
tenant                > 
Edit advanced config? > n
Use web browser?      > y
config_type           > 1
config_driveid        > 1
Drive OK?             > y
Keep this remote?     > y
e/n/d/r/c/s/q         > q
```
```bash
rclone about OneDrive-Unideb:
rclone about OneDrive-Kunstuni:
```


### Configuration
##### Options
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
    exit 1
fi

cat << 'EOF' >> "$TARGET_RC"
# ==============================================================================
# Rclone Sync Options
# ==============================================================================
OPTS=(
  --progress
  --log-level=NOTICE
  --transfers=4
  --checkers=8
  --fast-list
  --modify-window=2s
  --onedrive-chunk-size=100M
  --exclude="desktop.ini"
  --exclude="Thumbs.db"
  --exclude='~$*'
  --exclude="**/._*"
  --exclude=$'Icon\r'
  --exclude=".DS_Store"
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
)


EOF

source "$TARGET_RC"
```


##### Tips
```bash
rclone config reconnect <DriveName>:   # re-authenticate
--resync --resync-mode=newer           # cannot find prior listings
--dry-run                              # safe run
```

---

# SYNC
### InternalHD <-> GoogleDrive
```bash
dirFrom="$HOME/SYNC_HOT/DOCUMENTS"
dirTo="GoogleDrive-Personal:SYNC_HOT/DOCUMENTS"

rclone bisync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_DOCUMENTS.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_DOCUMENTS.log"
```


### InternalHD <-> OneDrive
```bash
dirFrom="$HOME/SYNC_HOT/EDUCATION"
dirTo="OneDrive-Unideb:SYNC_HOT/EDUCATION"

rclone bisync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_EDUCATION.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_EDUCATION.log"
```

---

# SYNC_HOT
### InternalHD <-> GoogleDrive
```bash
dirFrom="$HOME/SYNC_HOT"
dirTo="GoogleDrive-Aiesec:SYNC_HOT"

rclone bisync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_InternalHD_GoogleDrive.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_InternalHD_GoogleDrive.log"
```


### GoogleDrive --> OneDrive
```bash
dirFrom="GoogleDrive-Aiesec:SYNC_HOT"
dirTo="OneDrive-Kunstuni:SYNC_HOT"

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_GoogleDrive_OneDrive.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_GoogleDrive_OneDrive.log"
```


### GoogleDrive --> ExternalHD
```bash
dirFrom="GoogleDrive-Aiesec:SYNC_HOT"
dirTo_Linux="/run/media/$USER/SanDisk/SYNC_HOT"
dirTo_MacOS="/Volumes/SanDisk/SYNC_HOT"
dirTo_Windows="D:/SYNC_HOT"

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

if [ ! -d "$dirTo" ]; then
    echo "Error: External disk not found at $dirTo"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_GoogleDrive_ExternalHD.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_GoogleDrive_ExternalHD.log"
```


### ExternalHD --> GoogleDrive
```bash
dirFrom_Linux="/run/media/$USER/SanDisk/SYNC_HOT"
dirFrom_MacOS="/Volumes/SanDisk/SYNC_HOT"
dirFrom_Windows="D:/SYNC_HOT"
dirTo="GoogleDrive-Aiesec:SYNC_HOT"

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
    echo "Error: External disk not found at $dirFrom"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_ExternalHD_GoogleDrive.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_ExternalHD_GoogleDrive.log"
```


### InternalHD --> ExternalHD
```bash
dirFrom="$HOME/SYNC_HOT"
dirTo_Linux="/run/media/$USER/SanDisk/SYNC_HOT"
dirTo_MacOS="/Volumes/SanDisk/SYNC_HOT"
dirTo_Windows="D:/SYNC_HOT"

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

if [ ! -d "$dirTo" ]; then
    echo "Error: External disk not mounted at $dirTo"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_InternalHD_ExternalHD.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_HOT_InternalHD_ExternalHD.log"
```

---

# SYNC_COLD
### Mount GoogleDrive
```bash
dirFrom="GoogleDrive-Aiesec:SYNC_COLD"
mount_Linux="$HOME/SYNC_COLD"
mount_MacOS="$HOME/SYNC_COLD"
mount_Windows="X:"

os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    mkdir -p "$mount_Linux"
    mountPoint="$mount_Linux"
elif [ "$os_name" = "Darwin" ]; then
    mkdir -p "$mount_MacOS"
    mountPoint="$mount_MacOS"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    mountPoint="$mount_Windows"
else
    echo "Error: Unsupported operating system: $os_name"
    exit 1
fi

rclone mount "$dirFrom" "$mountPoint" \
  --vfs-cache-mode writes \
  --buffer-size 64M
```
```bash
du -sh "$LOCALAPPDATA/rclone/vfs" 2>/dev/null || echo "Cache empty"
rm -rf "$LOCALAPPDATA/rclone/vfs"
```


### GoogleDrive --> OneDrive
```bash
dirFrom="GoogleDrive-Aiesec:SYNC_COLD"
dirTo="OneDrive-Kunstuni:SYNC_COLD"

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_COLD_GoogleDrive_OneDrive.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_COLD_GoogleDrive_OneDrive.log"
```


### GoogleDrive --> ExternalHD
```bash
dirFrom="GoogleDrive-Aiesec:SYNC_COLD"
dirTo_Linux="/run/media/$USER/SanDisk/SYNC_COLD"
dirTo_MacOS="/Volumes/SanDisk/SYNC_COLD"
dirTo_Windows="D:/SYNC_COLD"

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

if [ ! -d "$dirTo" ]; then
    echo "Error: External disk not found at $dirTo"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_COLD_GoogleDrive_ExternalHD.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_COLD_GoogleDrive_ExternalHD.log"
```


### ExternalHD --> GoogleDrive
```bash
dirFrom_Linux="/run/media/$USER/SanDisk/SYNC_COLD"
dirFrom_MacOS="/Volumes/SanDisk/SYNC_COLD"
dirFrom_Windows="D:/SYNC_COLD"
dirTo="GoogleDrive-Aiesec:SYNC_COLD"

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
    echo "Error: External disk not found at $dirFrom"
    exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_COLD_ExternalHD_GoogleDrive.log"
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/SYNC_COLD_ExternalHD_GoogleDrive.log"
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