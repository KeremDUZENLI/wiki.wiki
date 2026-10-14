# Setup 
### Linux
##### GitHub
```bash
pacman -S gnome-keyring
secret-tool store --label test a b
```
```bash
yay -S github-desktop-bin
```

##### GoogleDrive
```bash
pacman -S rclone
rclone version
```
```bash
rclone config

n) New remote
n/s/q                 > n
name                  > gdrive
Storage               > 22
client_id             > ****.apps.googleusercontent.com   # https://console.cloud.google.com/            
client_secret         > ****XXXX        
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

##### OneDrive
```bash
yay -S onedrive-abraunegg   # ldc | liblphobos
onedrive --version          # check installation
onedrive                    # first-time run
```
```bash
nano ~/.config/onedrive/sync_list
> /FOLDER1/*
> /FOLDER2/*

nano ~/.config/onedrive/config
> sync_dir = "$HOME/DATA/OneDrive"
> threads = "2"
```


### MacOS
##### GitHub
```bash
brew install --cask github
```

##### GoogleDrive
```bash
brew install --cask google-drive
```
```bash
ls -ld ~/Library/CloudStorage/*
```

##### OneDrive
```bash
https://apps.apple.com/us/app/onedrive/id823766827
```


### Windows
##### GitHub
```bash
https://central.github.com/deployments/desktop/desktop/latest/win32
```
```bash
$env:USERPROFILE\GitHub
```

##### GoogleDrive
```bash
https://dl.google.com/drive-file-stream/GoogleDriveSetup.exe
```
```bash
# Mirroring --> Streaming
$env:USERPROFILE\GoogleDrive
```

##### OneDrive
```bash
# Dowload All Files
$env:USERPROFILE\OneDrive - Debreceni Egyetem
```



# Internal Disk --> Cloud
### Linux
##### GoogleDrive
```bash
rclone bisync --resync gdrive:/ $HOME/DATA/GoogleDrive --progress --dry-run   # safe run
rclone bisync --resync gdrive:/ $HOME/DATA/GoogleDrive --progress             # config modification
rclone config reconnect gdrive:                                                     # re-authenticate

rclone sync gdrive:/ $HOME/DATA/GoogleDrive --progress                        # download from drive
rclone sync $HOME/DATA/GoogleDrive gdrive:/ --progress                        # upload local changes
rclone bisync gdrive:/ $HOME/DATA/GoogleDrive --progress                      # sync
```

##### OneDrive
```bash
systemctl --user disable onedrive                                                   # disable auto-sync
onedrive --reauth                                                                   # re-authenticate

onedrive --resync --sync --download-only --cleanup-local-files --verbose            # download from drive
onedrive --resync --sync --upload-only --verbose                                    # upload local changes
onedrive --resync --sync --verbose                                                  # full two-way resync
```



# Internal Disk --> External Disk
### Linux
##### GitHub
```bash
rclone sync $HOME/DATA/GitHub /mnt/SSD/DATA/GitHub --progress
```

##### GoogleDrive
```bash
rclone sync $HOME/DATA/GoogleDrive /mnt/SSD/DATA/GoogleDrive --progress
```

##### OneDrive
```bash
rclone sync $HOME/DATA/OneDrive /mnt/SSD/DATA/OneDrive --progress
```


### MacOS
##### GitHub
```bash
rclone sync "$HOME/GitHub" "/Volumes/SanDisk/DATA/GitHub" \
  -v \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude "Icon\r" \
  --exclude ".Trash/**" 2>&1 | \
  grep -v "modification time"
```

##### GoogleDrive
```bash
rclone sync "$HOME/GoogleDrive" "/Volumes/SanDisk/DATA/GoogleDrive" \
  -v \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude "Icon\r" \
  --exclude ".Trash/**" 2>&1 | \
  grep -v "modification time"
```

##### OneDrive
```bash
rclone sync "$HOME/Library/CloudStorage/OneDrive-DebreceniEgyetem" "/Volumes/SanDisk/DATA/OneDrive" \
  -v \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude "Icon\r" \
  --exclude ".Trash/**" 2>&1 | \
  grep -v "modification time"
```


### Windows
##### GitHub
```bash
rclone sync "$env:USERPROFILE\GitHub" "D:\DATA\GitHub" `
  --progress `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude "~$*"
```

##### GoogleDrive
```bash
rclone sync "$env:USERPROFILE\GoogleDrive" "D:\DATA\GoogleDrive" `
  --progress `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude "~$*" `
  --exclude ".tmp.drivetree*"
```

##### OneDrive
```bash
rclone sync "$env:USERPROFILE\OneDrive - Debreceni Egyetem" "D:\DATA\OneDrive" `
  --progress `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude "~$*" `
  --exclude ".849C9593*"
```



# External Disk --> Cloud
```bash
rclone config

n) New remote
n/s/q                 > n
name                  > OneDrive-Kunstuni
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
rclone about OneDrive-Kunstuni:
```

### Linux
```bash
rclone sync "/run/media/$USER/SanDisk" "OneDrive-Kunstuni:SanDisk" \
  --progress \
  --log-file "$HOME/Desktop/Sync.log" \
  --log-level INFO \
  --transfers 4 \
  --checkers 8 \
  --fast-list \
  --onedrive-chunk-size 100M \
  --exclude "DATA/GitHub/**" \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude $'Icon\r' \
  --exclude ".Trash/**" \
  --exclude ".Trash-*/**" \
  --exclude "lost+found/**" \
  --exclude "desktop.ini" \
  --exclude "Thumbs.db" \
  --exclude '~$*' \
  --exclude ".849C9593*" \
  --exclude '$RECYCLE.BIN/**' \
  --exclude "System Volume Information/**"
```
```bash
rclone sync "$HOME/GoogleDrive" "OneDrive-Kunstuni:SanDisk/DATA/GoogleDrive" \
  --progress \
  --log-file "$HOME/Desktop/GoogleDrive_Sync.log" \
  --log-level INFO \
  --transfers 4 \
  --checkers 8 \
  --fast-list \
  --onedrive-chunk-size 100M \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude $'Icon\r' \
  --exclude ".Trash/**" \
  --exclude "desktop.ini" \
  --exclude "Thumbs.db" \
  --exclude '~$*' \
  --exclude ".tmp.drivetree*" \
  --exclude ".849C9593*" \
  --exclude '$RECYCLE.BIN/**' \
  --exclude "System Volume Information/**"
```
```bash
rclone sync "$HOME/OneDrive - Debreceni Egyetem" "OneDrive-Kunstuni:SanDisk/DATA/OneDrive" \
  --progress \
  --log-file "$HOME/Desktop/OneDrive_Sync.log" \
  --log-level INFO \
  --transfers 4 \
  --checkers 8 \
  --fast-list \
  --onedrive-chunk-size 100M \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude $'Icon\r' \
  --exclude ".Trash/**" \
  --exclude "desktop.ini" \
  --exclude "Thumbs.db" \
  --exclude '~$*' \
  --exclude ".849C9593*" \
  --exclude '$RECYCLE.BIN/**' \
  --exclude "System Volume Information/**"
```

### MacOS
```bash
rclone sync "/Volumes/SanDisk" "OneDrive-Kunstuni:SanDisk" \
  --progress \
  --log-file "$HOME/Desktop/Sync.log" \
  --log-level INFO \
  --transfers 4 \
  --checkers 8 \
  --fast-list \
  --onedrive-chunk-size 100M \
  --exclude "DATA/GitHub/**" \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude $'Icon\r' \
  --exclude ".Trash/**" \
  --exclude "desktop.ini" \
  --exclude "Thumbs.db" \
  --exclude '~$*' \
  --exclude ".849C9593*" \
  --exclude '$RECYCLE.BIN/**' \
  --exclude "System Volume Information/**"
```
```bash
rclone sync "$HOME/GoogleDrive" "OneDrive-Kunstuni:SanDisk/DATA/GoogleDrive" \
  --progress \
  --log-file "$HOME/Desktop/GoogleDrive_Sync.log" \
  --log-level INFO \
  --transfers 4 \
  --checkers 8 \
  --fast-list \
  --onedrive-chunk-size 100M \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude $'Icon\r' \
  --exclude ".Trash/**" \
  --exclude "desktop.ini" \
  --exclude "Thumbs.db" \
  --exclude '~$*' \
  --exclude ".tmp.drivetree*" \
  --exclude ".849C9593*" \
  --exclude '$RECYCLE.BIN/**' \
  --exclude "System Volume Information/**"
```
```bash
rclone sync "$HOME/OneDrive - Debreceni Egyetem" "OneDrive-Kunstuni:SanDisk/DATA/OneDrive" \
  --progress \
  --log-file "$HOME/Desktop/OneDrive_Sync.log" \
  --log-level INFO \
  --transfers 4 \
  --checkers 8 \
  --fast-list \
  --onedrive-chunk-size 100M \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude $'Icon\r' \
  --exclude ".Trash/**" \
  --exclude "desktop.ini" \
  --exclude "Thumbs.db" \
  --exclude '~$*' \
  --exclude ".849C9593*" \
  --exclude '$RECYCLE.BIN/**' \
  --exclude "System Volume Information/**"
```

### Windows
```bash
rclone sync "D:\" "OneDrive-Kunstuni:SanDisk" `
  --progress `
  --log-file "$env:USERPROFILE\Desktop\Sync.log" `
  --log-level INFO `
  --transfers 4 `
  --checkers 8 `
  --fast-list `
  --onedrive-chunk-size 100M `
  --exclude "DATA/GitHub/**" `
  --exclude "**/._*" `
  --exclude ".DS_Store" `
  --exclude "Icon?" `
  --exclude "Icon`r" `
  --exclude ".Trash/**" `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude '~$*' `
  --exclude ".849C9593*" `
  --exclude '$RECYCLE.BIN/**' `
  --exclude "System Volume Information/**"
```
```bash
rclone sync "$env:USERPROFILE\GoogleDrive" "OneDrive-Kunstuni:SanDisk/DATA/GoogleDrive" `
  --progress `
  --log-file "$env:USERPROFILE\Desktop\GoogleDrive_Sync.log" `
  --log-level INFO `
  --transfers 4 `
  --checkers 8 `
  --fast-list `
  --onedrive-chunk-size 100M `
  --exclude "**/._*" `
  --exclude ".DS_Store" `
  --exclude "Icon?" `
  --exclude "Icon`r" `
  --exclude ".Trash/**" `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude '~$*' `
  --exclude ".tmp.drivetree*" `
  --exclude ".849C9593*" `
  --exclude '$RECYCLE.BIN/**' `
  --exclude "System Volume Information/**"
```
```bash
rclone sync "$env:USERPROFILE\OneDrive - Debreceni Egyetem" "OneDrive-Kunstuni:SanDisk/DATA/OneDrive" `
  --progress `
  --log-file "$env:USERPROFILE\Desktop\OneDrive_Sync.log" `
  --log-level INFO `
  --transfers 4 `
  --checkers 8 `
  --fast-list `
  --onedrive-chunk-size 100M `
  --exclude "**/._*" `
  --exclude ".DS_Store" `
  --exclude "Icon?" `
  --exclude "Icon`r" `
  --exclude ".Trash/**" `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude '~$*' `
  --exclude ".849C9593*" `
  --exclude '$RECYCLE.BIN/**' `
  --exclude "System Volume Information/**"
```



# Cleaning
### Linux
```bash
find -iname "*Fujitsu*"
```

### MacOS
```bash
find /Volumes/SanDisk/DATA/ -depth \( -name "._*" -o -name ".DS_Store" -o -name $'Icon\r' -o -name ".Trash" \) -delete
```

### Windows
```bash
Get-ChildItem -Path ".\*" -Include "desktop.ini", "Thumbs.db" -Recurse -Force -ErrorAction SilentlyContinue | Remove-Item -Force
```