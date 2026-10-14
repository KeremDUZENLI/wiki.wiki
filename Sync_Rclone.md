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
rclone about OneDrive-Kunstuni:
```


### Options
##### Linux & MacOS
```bash
cat << 'EOF' >> ~/.zshrc
# ==============================================================================
# Rclone Sync Options & Auto-Resync Wrapper
# ==============================================================================
OPTS=(
  --progress
  --log-level INFO
  --transfers 4
  --checkers 8
  --fast-list
  --modify-window 2s
  --onedrive-chunk-size 100M
  --conflict-resolve newer
  --conflict-loser delete
  --resilient
  --recover
  --exclude "DATA/GitHub/**"
  --exclude "**/._*"
  --exclude ".DS_Store"
  --exclude "Icon?"
  --exclude $'Icon\r'
  --exclude ".Trash/**"
  --exclude ".Trash-*/**"
  --exclude "lost+found/**"
  --exclude "desktop.ini"
  --exclude "Thumbs.db"
  --exclude '~$*'
  --exclude ".tmp.drivetree*"
  --exclude ".849C9593*"
  --exclude '$RECYCLE.BIN/**'
  --exclude "System Volume Information/**"
)

rclone() {
  if [[ "$1" == "bisync" ]]; then
    [[ "$2" == "$HOME"* ]] && mkdir -p "$2"
    command rclone "$@" || {
      grep -q "cannot find prior Path1 or Path2 listings" "$5" 2>/dev/null &&
      command rclone "$@" --resync-mode newer
    }
  else
    command rclone "$@"
  fi
}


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
# Rclone Sync Options & Auto-Resync Wrapper
# ==============================================================================
$OPTS = @(
  "--progress",
  "--log-level", "INFO",
  "--transfers", "4",
  "--checkers", "8",
  "--fast-list",
  "--modify-window", "2s",
  "--onedrive-chunk-size", "100M",
  "--conflict-resolve", "newer",
  "--conflict-loser", "delete",
  "--resilient",
  "--recover",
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

function rclone {
  if ($args[0] -eq "bisync") {
    if ($args[1] -like "$env:USERPROFILE*") {
      New-Item -ItemType Directory -Path $args[1] -Force | Out-Null
    }
    & rclone.exe @args
    if ($LASTEXITCODE -ne 0) {
      if (Select-String -Quiet -Pattern "cannot find prior Path1 or Path2 listings" -Path $args[4] -ErrorAction SilentlyContinue) {
        & rclone.exe @args --resync-mode newer
      }
    }
  } else {
    & rclone.exe @args
  }
}
'@ | Add-Content -Path $PROFILE
```
```bash
. $PROFILE
```



# Disk --> Cloud
### Linux & MacOS
##### GoogleDrive
```bash
rclone bisync "$HOME/DATA/GoogleDrive" "GoogleDrive:" --log-file "$HOME/Desktop/Sync_Disk_GoogleDrive.log" "${OPTS[@]}"
```

##### OneDrive-Unideb
```bash
rclone bisync "$HOME/DATA/OneDrive" "OneDrive-Unideb:" --log-file "$HOME/Desktop/Sync_Disk_OneDrive-Unideb.log" "${OPTS[@]}"
```

##### OneDrive-Kunstuni
```bash
rclone bisync "$HOME/DATA/GoogleDrive" "OneDrive-Kunstuni:SanDisk/DATA/GoogleDrive" --log-file "$HOME/Desktop/Sync_GoogleDrive_OneDrive-Kunstuni.log" "${OPTS[@]}"
rclone bisync "$HOME/DATA/OneDrive" "OneDrive-Kunstuni:SanDisk/DATA/OneDrive" --log-file "$HOME/Desktop/Sync_OneDrive-Unideb_OneDrive-Kunstuni.log" "${OPTS[@]}"
```


### Windows
##### GoogleDrive
```bash
rclone bisync "$env:USERPROFILE\DATA\GoogleDrive" "GoogleDrive:" --log-file "$env:USERPROFILE\Desktop\Sync_Disk_GoogleDrive.log" @OPTS
```

##### OneDrive-Unideb
```bash
rclone bisync "$env:USERPROFILE\DATA\OneDrive" "OneDrive-Unideb:" --log-file "$env:USERPROFILE\Desktop\Sync_Disk_OneDrive-Unideb.log" @OPTS
```

##### OneDrive-Kunstuni
```bash
rclone bisync "$env:USERPROFILE\DATA\GoogleDrive" "OneDrive-Kunstuni:SanDisk/DATA/GoogleDrive" --log-file "$env:USERPROFILE\Desktop\Sync_GoogleDrive_OneDrive-Kunstuni.log" @OPTS
rclone bisync "$env:USERPROFILE\DATA\OneDrive" "OneDrive-Kunstuni:SanDisk/DATA/OneDrive" --log-file "$env:USERPROFILE\Desktop\Sync_OneDrive-Unideb_OneDrive-Kunstuni.log" @OPTS
```



# Disk --> Disk
### Linux
##### GoogleDrive
```bash
rclone bisync "$HOME/DATA/GoogleDrive" "/run/media/$USER/SanDisk/DATA/GoogleDrive" --log-file "$HOME/Desktop/Sync_Disk_Disk_GoogleDrive.log" "${OPTS[@]}"
```

##### OneDrive-Unideb
```bash
rclone bisync "$HOME/DATA/OneDrive" "/run/media/$USER/SanDisk/DATA/OneDrive" --log-file "$HOME/Desktop/Sync_Disk_Disk_OneDrive-Unideb.log" "${OPTS[@]}"
```

##### OneDrive-Kunstuni
```bash
rclone bisync "/run/media/$USER/SanDisk" "OneDrive-Kunstuni:SanDisk" --log-file "$HOME/Desktop/Sync_Disk_Disk_OneDrive-Kunstuni.log" "${OPTS[@]}"
```


### MacOS
##### GoogleDrive
```bash
rclone bisync "$HOME/DATA/GoogleDrive" "/Volumes/SanDisk/DATA/GoogleDrive" --log-file "$HOME/Desktop/Sync_Disk_Disk_GoogleDrive.log" "${OPTS[@]}"
```

##### OneDrive-Unideb
```bash
rclone bisync "$HOME/DATA/OneDrive" "/Volumes/SanDisk/DATA/OneDrive" --log-file "$HOME/Desktop/Sync_Disk_Disk_OneDrive-Unideb.log" "${OPTS[@]}"
```

##### OneDrive-Kunstuni
```bash
rclone bisync "/Volumes/SanDisk" "OneDrive-Kunstuni:SanDisk" --log-file "$HOME/Desktop/Sync_Disk_Disk_OneDrive-Kunstuni.log" "${OPTS[@]}"
```


### Windows
##### GoogleDrive
```bash
rclone bisync "$env:USERPROFILE\DATA\GoogleDrive" "D:\DATA\GoogleDrive" --log-file "$env:USERPROFILE\Desktop\Sync_Disk_Disk_GoogleDrive.log" @OPTS
```

##### OneDrive-Unideb
```bash
rclone bisync "$env:USERPROFILE\DATA\OneDrive" "D:\DATA\OneDrive" --log-file "$env:USERPROFILE\Desktop\Sync_Disk_Disk_OneDrive-Unideb.log" @OPTS
```

##### OneDrive-Kunstuni
```bash
rclone bisync "D:\" "OneDrive-Kunstuni:SanDisk" --log-file "$env:USERPROFILE\Desktop\Sync_Disk_Disk_OneDrive-Kunstuni.log" @OPTS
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