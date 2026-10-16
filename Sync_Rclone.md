# Setup
### Install
##### Linux
```bash
pacman -S rclone
```

##### MacOS
```bash
brew install rclone
```

##### Windows
```bash
winget install Rclone.Rclone
```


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
# Append to ~/.zshrc or ~/.bashrc
if [ -f "$HOME/.zshrc" ]; then
    TARGET_RC="$HOME/.zshrc"
else
    TARGET_RC="$HOME/.bashrc"
fi

# Add the sync options to the file
cat << 'EOF' >> "$TARGET_RC"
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
  --exclude="DATA/GitHub/**"
  --exclude="**/._*"
  --exclude=".DS_Store"
  --exclude="Icon?"
  --exclude=$'Icon\r'
  --exclude=".Trash/**"
  --exclude=".Trash-*/**"
  --exclude="lost+found/**"
  --exclude="desktop.ini"
  --exclude="Thumbs.db"
  --exclude='~$*'
  --exclude=".tmp.drivetree*"
  --exclude=".849C9593*"
  --exclude='$RECYCLE.BIN/**'
  --exclude="System Volume Information/**"
)


EOF

source "$TARGET_RC"
```


### Errors
```bash
rclone config reconnect <DriveName>:   # re-authenticate

--resync-mode newer                    # cannot find prior listings

--dry-run                              # safe run
```



# Internal Disk <--> Cloud
### Partial
##### GoogleDrive-Personal
```bash
rclone bisync \
  "$HOME/DATA/GoogleDrive" \
  "GoogleDrive-Personal:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_GoogleDrive-Personal.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```

##### OneDrive-Unideb
```
rclone bisync \
  "$HOME/DATA/OneDrive" \
  "OneDrive-Unideb:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Unideb.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```

### Full
##### GoogleDrive-Aiesec
```bash
rclone sync \
  "$HOME/DATA" \
  "GoogleDrive-Aiesec:DATA" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_GoogleDrive-Aiesec.log" \
```

##### OneDrive-Kunstuni
```
rclone sync \
  "$HOME/DATA" \
  "OneDrive-Kunstuni:DATA" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Kunstuni.log" \
```



# Internal Disk --> External Disk
### Linux
##### GoogleDrive
```bash
rclone sync \
  "$HOME/DATA/GoogleDrive" \
  "/run/media/$USER/SanDisk/DATA/GoogleDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_GoogleDrive.log"
```

##### OneDrive
```bash
rclone sync \
  "$HOME/DATA/OneDrive" \
  "/run/media/$USER/SanDisk/DATA/OneDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive.log"
```


### MacOS
##### GoogleDrive
```bash
rclone sync \
  "$HOME/DATA/GoogleDrive" \
  "/Volumes/SanDisk/DATA/GoogleDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_GoogleDrive.log"
```

##### OneDrive
```bash
rclone sync \
  "$HOME/DATA/OneDrive" \
  "/Volumes/SanDisk/DATA/OneDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive.log"
```


### Windows
##### GoogleDrive
```bash
rclone sync `
  "$env:USERPROFILE\DATA\GoogleDrive" `
  "D:\DATA\GoogleDrive" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_GoogleDrive.log"
```

##### OneDrive
```bash
rclone sync `
  "$env:USERPROFILE\DATA\OneDrive" `
  "D:\DATA\OneDrive" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive.log"
```



# External Disk --> Cloud
### Linux
```bash
rclone sync \
  "/run/media/$USER/SanDisk" \
  "OneDrive-Kunstuni:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive.log"
```

### MacOS
```bash
rclone sync \
  "/Volumes/SanDisk" \
  "OneDrive-Kunstuni:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive.log"
```

### Windows
```bash
rclone sync `
  "D:/" `
  "OneDrive-Kunstuni:" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive.log"
```



# Verify
### Linux & MacOS
##### GoogleDrive
```bash
grep -E "Copied|Deleted|Renamed" "$HOME/Desktop/Sync_GoogleDrive.log"
```

##### OneDrive
```bash
grep -E "Copied|Deleted|Renamed" "$HOME/Desktop/Sync_OneDrive.log"
```


### Windows
##### GoogleDrive
```bash
Get-Content "$env:USERPROFILE\Desktop\Sync_GoogleDrive.log" | Select-String "Copied", "Deleted", "Renamed"
```

##### OneDrive
```bash
Get-Content "$env:USERPROFILE\Desktop\Sync_OneDrive.log" | Select-String "Copied", "Deleted", "Renamed"
```



# Cleaning
### Linux
```bash
find "/run/media/$USER/SanDisk" -depth "(" \
  -name "._*" -o \
  -name ".DS_Store" -o \
  -name "Icon?" -o \
  -name $'Icon\r' -o \
  -name "desktop.ini" -o \
  -name "Thumbs.db" -o \
  -name '~$*' -o \
  -name ".tmp.drivetree*" -o \
  -name ".849C9593*" -o \
  -path "*/.Trash*" \
")" -delete
```


### MacOS
```bash
find "/Volumes/SanDisk" -depth "(" \
  -name "._*" -o \
  -name ".DS_Store" -o \
  -name "Icon?" -o \
  -name $'Icon\r' -o \
  -name "desktop.ini" -o \
  -name "Thumbs.db" -o \
  -name '~$*' -o \
  -name ".tmp.drivetree*" -o \
  -name ".849C9593*" -o \
  -path "*/.Trash*" \
")" -delete
```


### Windows
```bash
Get-ChildItem -Path "D:/" -Recurse -Force -ErrorAction SilentlyContinue -Include @(
  "._*",
  ".DS_Store",
  "Icon?",
  "Icon`r",
  "desktop.ini",
  "Thumbs.db",
  '~$*',
  ".tmp.drivetree*",
  ".849C9593*"
) | Remove-Item -Force -Recurse -ErrorAction SilentlyContinue
```