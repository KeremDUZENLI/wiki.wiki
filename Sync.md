# Linux
### GitHub
```bash
pacman -S gnome-keyring
secret-tool store --label test a b

yay -S github-desktop-bin
```

### GoogleDrive
```bash
pacman -S rclone

rclone version         # check installation
```

```bash
rclone config          # first-time run

n) New remote
name>                  gdrive
Storage>               22
client_id>             ****.apps.googleusercontent.com   # https://console.cloud.google.com/
client_secret>         ****XXXX
scope>                 1
service_account_file>  
> Edit advanced config? n
> Use web browser to automatically authenticate? y
> Configure this as a Shared Drive (Team Drive)? n
> Keep this "gdrive" remote? y

e/n/d/r/c/s/q> q
```

```bash
rclone bisync --resync gdrive:/ /home/kerem/DATA/GoogleDrive --progress --dry-run   # safe run
rclone bisync --resync gdrive:/ /home/kerem/DATA/GoogleDrive --progress             # config modification
rclone config reconnect gdrive:                                                     # re-authenticate
```

```bash
rclone sync gdrive:/ /home/kerem/DATA/GoogleDrive --progress     # download from drive
rclone sync /home/kerem/DATA/GoogleDrive gdrive:/ --progress     # upload local changes
rclone bisync gdrive:/ /home/kerem/DATA/GoogleDrive --progress   # sync
```

### OneDrive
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
> sync_dir = "/home/kerem/DATA/OneDrive"
> threads = "2"
```

```bash
systemctl --user disable onedrive   # disable auto-sync
onedrive --reauth                   # re-authenticate
```

```bash
onedrive --resync --sync --download-only --cleanup-local-files --verbose   # download from drive
onedrive --resync --sync --upload-only --verbose                           # upload local changes
onedrive --resync --sync --verbose                                         # full two-way resync
```



# Local
### Linux
```bash
rclone sync /home/krmdznl/DATA/GitHub /mnt/SSD/DATA/GitHub --progress
```
```bash
rclone sync /home/krmdznl/DATA/GoogleDrive /mnt/SSD/DATA/GoogleDrive --progress
```
```bash
rclone sync /home/krmdznl/DATA/OneDrive /mnt/SSD/DATA/OneDrive --progress
```

### MacOS
```bash
rclone sync "/Users/krmdznl/Documents/GitHub" "/Volumes/SanDisk/DATA/GitHub" -v --exclude "**/._*" --exclude ".DS_Store" --exclude "Icon?" --exclude "Icon\r" --exclude ".Trash/**" 2>&1 | grep -v "modification time"
```
```bash
rclone sync "/Users/krmdznl/My Drive" "/Volumes/SanDisk/DATA/GoogleDrive" -v --exclude "**/._*" --exclude ".DS_Store" --exclude "Icon?" --exclude "Icon\r" --exclude ".Trash/**" 2>&1 | grep -v "modification time"
```
```bash
rclone sync "/Users/krmdznl/Library/CloudStorage/OneDrive-DebreceniEgyetem" "/Volumes/SanDisk/DATA/OneDrive" -v --exclude "**/._*" --exclude ".DS_Store" --exclude "Icon?" --exclude "Icon\r" --exclude ".Trash/**" 2>&1 | grep -v "modification time"
```
```bash
rclone sync "/Users/krmdznl/Documents/GitHub" "/Volumes/SanDisk/DATA/GitHub" \
  -v \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude "Icon\r" \
  --exclude ".Trash/**" 2>&1 | \
  grep -v "modification time"
```
```bash
rclone sync "/Users/krmdznl/My Drive" "/Volumes/SanDisk/DATA/GoogleDrive" \
  -v \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude "Icon\r" \
  --exclude ".Trash/**" 2>&1 | \
  grep -v "modification time"
```
```bash
rclone sync "/Users/krmdznl/Library/CloudStorage/OneDrive-DebreceniEgyetem" "/Volumes/SanDisk/DATA/OneDrive" \
  -v \
  --exclude "**/._*" \
  --exclude ".DS_Store" \
  --exclude "Icon?" \
  --exclude "Icon\r" \
  --exclude ".Trash/**" 2>&1 | \
  grep -v "modification time"
```

### Windows
```bash
rclone sync "C:\Users\krmdznl\GitHub" "D:\DATA\GitHub" `
  --progress `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude "~$*"
```
```bash
rclone sync "C:\Users\krmdznl\GoogleDrive" "D:\DATA\GoogleDrive" `
  --progress `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude "~$*" `
  --exclude ".tmp.drivetree*"
```
```bash
rclone sync "C:\Users\krmdznl\OneDrive - Debreceni Egyetem" "D:\DATA\OneDrive" `
  --progress `
  --exclude "desktop.ini" `
  --exclude "Thumbs.db" `
  --exclude "~$*" `
  --exclude ".849C9593*"
```



# Find File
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