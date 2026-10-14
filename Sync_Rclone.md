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
rclone config

n) New remote
n/s/q                 > n
name                  > GoogleDrive
Storage               > drive
client_id             > ****.apps.googleusercontent.com   # https://console.cloud.google.com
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
rclone about GoogleDrive:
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
region                > global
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
```
```bash
rclone about OneDrive-Kunstuni:
```


### Options
##### Linux & MacOS
```bash
cat << 'EOF' >> ~/.zshrc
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
```
```bash
source ~/.zshrc
```

##### Windows
```bash
New-Item -ItemType Directory -Path (Split-Path $PROFILE) -Force | Out-Null
@'
# ==============================================================================
# Rclone Sync Options
# ==============================================================================
$OPTS = @(
  "--progress",
  "--log-level=INFO",
  "--transfers=4",
  "--checkers=8",
  "--fast-list",
  "--modify-window=2s",
  "--onedrive-chunk-size=100M",
  "--exclude", "DATA/GitHub/**",
  "--exclude", "**/._*",
  "--exclude", ".DS_Store",
  "--exclude", "Icon?",
  "--exclude", "Icon`r",
  "--exclude", ".Trash/**",
  "--exclude", "desktop.ini",
  "--exclude", "Thumbs.db",
  "--exclude", '~$*',
  "--exclude", ".tmp.drivetree*",
  "--exclude", ".849C9593*",
  "--exclude", '$RECYCLE.BIN/**',
  "--exclude", "System Volume Information/**"
)
'@ | Add-Content -Path $PROFILE
```
```bash
. $PROFILE
```


### Errors
```bash
rclone config reconnect <DriveName>:   # re-authenticate

--resync-mode newer                    # cannot find prior listings

--dry-run                              # safe run
```



# Disk <--> Cloud
### Linux & MacOS
##### GoogleDrive
```bash
rclone bisync \
  "$HOME/DATA/GoogleDrive" \
  "GoogleDrive:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_GoogleDrive.log" \
  --conflict-resolve=newer \
  --conflict-loser=delete \
  --resilient \
  --recover
```

##### OneDrive-Unideb
```bash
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

##### OneDrive-Kunstuni
```bash
rclone sync \
  "$HOME/DATA/GoogleDrive" \
  "OneDrive-Kunstuni:DATA/GoogleDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Kunstuni.log"
```
```bash
rclone sync \
  "$HOME/DATA/OneDrive" \
  "OneDrive-Kunstuni:DATA/OneDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Kunstuni.log"
```


### Windows
##### GoogleDrive
```bash
rclone bisync `
  "$env:USERPROFILE\DATA\GoogleDrive" `
  "GoogleDrive:" `
  @OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_GoogleDrive.log" `
  --conflict-resolve=newer `
  --conflict-loser=delete `
  --resilient `
  --recover
```

##### OneDrive-Unideb
```bash
rclone bisync `
  "$env:USERPROFILE\DATA\OneDrive" `
  "OneDrive-Unideb:" `
  @OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive-Unideb.log" `
  --conflict-resolve=newer `
  --conflict-loser=delete `
  --resilient `
  --recover
```

##### OneDrive-Kunstuni
```bash
rclone sync `
  "$env:USERPROFILE\DATA\GoogleDrive" `
  "OneDrive-Kunstuni:DATA/GoogleDrive" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive-Kunstuni.log"
```
```bash
rclone sync `
  "$env:USERPROFILE\DATA\OneDrive" `
  "OneDrive-Kunstuni:DATA/OneDrive" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive-Kunstuni.log"
```



# Disk --> Disk
### Linux
##### GoogleDrive
```bash
rclone sync \
  "$HOME/DATA/GoogleDrive" \
  "/run/media/$USER/SanDisk/DATA/GoogleDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_GoogleDrive.log"
```

##### OneDrive-Unideb
```bash
rclone sync \
  "$HOME/DATA/OneDrive" \
  "/run/media/$USER/SanDisk/DATA/OneDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Unideb.log"
```

##### OneDrive-Kunstuni
```bash
rclone sync \
  "/run/media/$USER/SanDisk" \
  "OneDrive-Kunstuni:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Kunstuni.log"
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

##### OneDrive-Unideb
```bash
rclone sync \
  "$HOME/DATA/OneDrive" \
  "/Volumes/SanDisk/DATA/OneDrive" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Unideb.log"
```

##### OneDrive-Kunstuni
```bash
rclone sync \
  "/Volumes/SanDisk" \
  "OneDrive-Kunstuni:" \
  "${OPTS[@]}" \
  --log-file "$HOME/Desktop/Sync_OneDrive-Kunstuni.log"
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

##### OneDrive-Unideb
```bash
rclone sync `
  "$env:USERPROFILE\DATA\OneDrive" `
  "D:\DATA\OneDrive" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive-Unideb.log"
```

##### OneDrive-Kunstuni
```bash
rclone sync `
  "D:\" `
  "OneDrive-Kunstuni:" `
  $OPTS `
  --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive-Kunstuni.log"
```



# Verify
### Linux & MacOS
##### GoogleDrive
```bash
grep -E "Copied|Deleted|Renamed" "$HOME/Desktop/Sync_GoogleDrive.log"
```

##### OneDrive-Unideb
```bash
grep -E "Copied|Deleted|Renamed" "$HOME/Desktop/Sync_OneDrive-Unideb.log"
```

##### OneDrive-Kunstuni
```bash
grep -E "Copied|Deleted|Renamed" "$HOME/Desktop/Sync_OneDrive-Kunstuni.log"
```


### Windows
##### GoogleDrive
```bash
Get-Content "$env:USERPROFILE\Desktop\Sync_GoogleDrive.log" | Select-String "Copied", "Deleted", "Renamed"
```

##### OneDrive-Unideb
```bash
Get-Content "$env:USERPROFILE\Desktop\Sync_OneDrive-Unideb.log" | Select-String "Copied", "Deleted", "Renamed"
```

##### OneDrive-Kunstuni
```bash
Get-Content "$env:USERPROFILE\Desktop\Sync_OneDrive-Kunstuni.log" | Select-String "Copied", "Deleted", "Renamed"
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
Get-ChildItem -Path "D:\" -Recurse -Force -ErrorAction SilentlyContinue -Include @(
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