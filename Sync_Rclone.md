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
##### Unix
```bash
cat << 'EOF' >> ~/.zshrc
# ==============================================================================
# Rclone Sync Options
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


EOF
```
```bash
source ~/.zshrc
```

##### DOS
```bash
New-Item -ItemType Directory -Path (Split-Path $PROFILE) -Force | Out-Null
@'
# ==============================================================================
# Rclone Sync Options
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
'@ | Add-Content -Path $PROFILE
```
```bash
. $PROFILE
```



# Disk --> Cloud
### Unix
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


### DOS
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


### MacOS
##### GoogleDrive
```bash
rclone bisync "$HOME/DATA/GoogleDrive" "/Volumes/SanDisk/DATA/GoogleDrive" --log-file "$HOME/Desktop/Sync_Disk_Disk_GoogleDrive.log" "${OPTS[@]}"
```

##### OneDrive-Unideb
```bash
rclone bisync "$HOME/DATA/OneDrive" "/Volumes/SanDisk/DATA/OneDrive" --log-file "$HOME/Desktop/Sync_Disk_Disk_OneDrive-Unideb.log" "${OPTS[@]}"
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