# Cloud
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

### Local
##### Linux
```bash
rclone sync /home/kerem/DATA/GitHub /mnt/SSD/DATA/GitHub --progress

rclone sync /home/kerem/DATA/GoogleDrive /mnt/SSD/DATA/GoogleDrive --progress

rclone sync /home/kerem/DATA/OneDrive /mnt/SSD/DATA/OneDrive --progress
```

##### MacOS
```bash
rclone sync "/Users/krmdznl/Documents/GitHub" "/Volumes/SanDisk/DATA/GitHub" -v --exclude "**/._*" --exclude "**/.DS_Store" --exclude "Icon\r" --exclude ".Trash/**" 2>&1 | grep -v "modification time"

rclone sync "/Users/krmdznl/My Drive" "/Volumes/SanDisk/DATA/GoogleDrive" -v --exclude "**/._*" --exclude "**/.DS_Store" --exclude "Icon\r" --exclude ".Trash/**" 2>&1 | grep -v "modification time"

rclone sync "/Users/krmdznl/Library/CloudStorage/OneDrive-DebreceniEgyetem" "/Volumes/SanDisk/DATA/OneDrive" -v --exclude "**/._*" --exclude "**/.DS_Store" --exclude "Icon\r" --exclude ".Trash/**" 2>&1 | grep -v "modification time"
```

### Find File
##### Linux
```bash
find -iname "*Fujitsu*"
```

##### MacOS
```bash
find /Volumes/SanDisk/DATA/ -name "._*" -o -name ".DS_Store" -o -name "Icon?" -o -name ".Trash" -delete
```


# Programs
### pacman
```bash
pacman -S fastfetch
pacman -S chromium
pacman -S transmission-gtk  # .torrent

pacman -S python            # python --version
pacman -S python-pip        # pip --version
pacman -S python-black      # formatter
pacman -S go                # go version

pacman -S lximage-qt        # image
pacman -S okular            # echo "application/pdf=okularApplication_pdf.desktop" >> ~/.config/mimeapps.list

pacman -S zip unzip         # zip myarchive.zip file1.txt file2.doc
pacman -S p7zip unrar       # which 7z
pacman -S lxqt-archiver

pacman -S texlive
pacman -S texstudio
pacman -S biber
pacman -S libreoffice-fresh

pacman -S blender
```

### yay
```bash
yay -S neofetch
yay -S google-chrome
yay -S ddcui                # monitor settings (monitorian)
```

### git
##### peazip
```bash
git clone https://aur.archlinux.org/peazip-qt-bin.git
cd peazip-qt-bin
makepkg -si
```
```bash
cd ..
rm -rf peazip-qt-bin
```


# Programs Extended
### VSCode
```bash
yay -S visual-studio-code-bin
```

##### Add to content menu
```bash
mkdir -p ~/.local/share/file-manager/actions
nano ~/.local/share/file-manager/actions/open-folder-vscode.desktop
```
```bash
[Desktop Entry]
Type=Action
Name=Open with VSCode
Icon=code
Profiles=on_folders;

[X-Action-Profile on_folders]
MimeTypes=inode/directory;
Exec=code %f
```

##### Extensions
```bash
code --list-extensions --show-versions
```
```bash
code --uninstall-extension <extension>
```

### Unity
```bash
yay -S unityhub
```

##### C# Setup
```bash
pacman -S mono mono-msbuild dotnet-sdk
```
```bash
VSC > settings.json
{
  "omnisharp.autoStart": true,
  "omnisharp.useModernNet": false,
  "dotnet.server.useOmnisharp": true
}
```

##### Scaling
```bash
nano ~/Desktop/unityhub-scaled.desktop
```
```bash
[Desktop Entry]
Name=Unity Hub (Scaled)
Exec=env GDK_SCALE=2 GDK_DPI_SCALE=0.5 /opt/unityhub/unityhub %U
Terminal=false
Type=Application
Icon=unityhub
StartupWMClass=unityhub
Comment=Unity Hub (scaled 2x DPI 0.5)
Categories=Development;
TryExec=unityhub
MimeType=x-scheme-handler/unityhub;
```

```bash
desktop-file-install --dir=$HOME/.local/share/applications ~/Desktop/unityhub-scaled.desktop
update-desktop-database ~/.local/share/applications
```

```bash
# Original File
/usr/share/applications/unityhub.desktop
```

### Thunderbird
##### Linux
```bash
pacman -S thunderbird systray-x-common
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
Simple Startup Minimizer
```

##### Other Settings
```bash
Thunderbird Start Page   : None
System Integration       : Minimize Start | No Check
Account hub              : None
Date and Time Formatting : Regional settings locale: Turkish (Turkey)
Start the week on        : Monday
```

##### Accounts Order
```bash
1. Close Thunderbird completely

2. Navigate to your Thunderbird profile folder
> %APPDATA%\Thunderbird\Profiles\<your‑profile>\ | ~/.thunderbird/<your‑profile>/

3. Open prefs.js
> user_pref("mail.accountmanager.accounts", "account1,account2,account3")
```