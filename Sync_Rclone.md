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

##### DOS
```bash
  --log-file "$env:USERPROFILE\Desktop\Sync.log" `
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



# Disk --> Cloud



# Disk --> Disk