# SETUP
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
  --exclude=".vscode/**"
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


### Tips
```bash
rclone config reconnect <DriveName>:   # re-authenticate
--resync --resync-mode=newer           # cannot find prior listings
--dry-run                              # safe run
```
```bash
grep -E "Copied|Deleted|Renamed|ERROR" "$HOME/Desktop/XXX.log"
```

---

# SYNC_HOT
### GoogleDrive-Personal
```bash
dirFrom="$HOME/SYNC_HOT/DOCUMENTS"
dirTo="GoogleDrive-Personal:DOCUMENTS"

rclone bisync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_GoogleDrive-Personal.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```


### OneDrive-Unideb
```bash
dirFrom="$HOME/SYNC_HOT/EDUCATION"
dirTo="OneDrive-Unideb:EDUCATION"

rclone bisync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_OneDrive-Unideb.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```


### GoogleDrive-Aiesec
```bash
dirFrom="$HOME/SYNC_HOT"
dirTo="GoogleDrive-Aiesec:SYNC_HOT"

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_GoogleDrive-Aiesec.log"
```


### OneDrive-Kunstuni
```bash
dirFrom="$HOME/SYNC_HOT"
dirTo="OneDrive-Kunstuni:SYNC_HOT"

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_HOT_OneDrive-Kunstuni.log"
```

---

# SYNC_COLD
### Mount GoogleDrive-Aiesec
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
    return 1 2>/dev/null || exit 1
fi

rclone mount "$dirFrom" "$mountPoint" \
  --vfs-cache-mode writes \
  --buffer-size 64M \
  --links
```
```bash
os_name="$(uname -s)"
if [ "$os_name" = "Linux" ]; then
    vfsDir="$HOME/.cache/rclone/vfs"
elif [ "$os_name" = "Darwin" ]; then
    vfsDir="$HOME/Library/Caches/rclone/vfs"
elif [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    vfsDir="$LOCALAPPDATA/rclone/vfs"
fi

du -sh "$vfsDir" 2>/dev/null || echo "Cache empty"
rm -rf "$vfsDir"
```


### Backup OneDrive-Kunstuni
```bash
dirFrom="GoogleDrive-Aiesec:SYNC_COLD"
dirTo="OneDrive-Kunstuni:SYNC_COLD"

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_COLD_OneDrive-Kunstuni.log"
```

---

# SYNC_EXTERNAL
### External-HD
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
    return 1 2>/dev/null || exit 1
fi

if [[ "$os_name" == MINGW* || "$os_name" == MSYS* || "$os_name" == CYGWIN* ]]; then
    checkDir="${dirTo%%/SYNC_HOT*}/"
else
    checkDir="${dirTo%/SYNC_HOT*}"
fi

if [ ! -d "$checkDir" ]; then
    echo "Error: External disk not mounted at $checkDir"
    return 1 2>/dev/null || exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_EXTERNAL_External-HD.log"
```


### GoogleDrive-Aiesec
```bash
dirFrom_Linux="/run/media/$USER/SanDisk"
dirFrom_MacOS="/Volumes/SanDisk"
dirFrom_Windows="D:/"
dirTo="GoogleDrive-Aiesec:"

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
    echo "Error: External disk not found at $dirFrom"
    return 1 2>/dev/null || exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_EXTERNAL_GoogleDrive-Aiesec.log"
```


### OneDrive-Kunstuni
```bash
dirFrom_Linux="/run/media/$USER/SanDisk"
dirFrom_MacOS="/Volumes/SanDisk"
dirFrom_Windows="D:/"
dirTo="OneDrive-Kunstuni:"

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
    echo "Error: External disk not found at $dirFrom"
    return 1 2>/dev/null || exit 1
fi

rclone sync \
  "$dirFrom" \
  "$dirTo" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/SYNC_EXTERNAL_OneDrive-Kunstuni.log"
```