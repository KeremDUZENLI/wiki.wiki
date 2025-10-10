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
rclone bisync --resync gdrive:/ /mnt/ssd/GoogleDrive --progress --dry-run   # safe run

rclone bisync --resync gdrive:/ /mnt/ssd/GoogleDrive --progress             # config modification
```

```bash
rclone sync gdrive:/ /mnt/ssd/GoogleDrive --progress     # download from drive
rclone sync /mnt/ssd/GoogleDrive gdrive:/ --progress     # upload local changes
rclone bisync gdrive:/ /mnt/ssd/GoogleDrive --progress   # sync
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
> sync_dir = "/SharedDisk/OneDrive"
> threads = "2"
```

```bash
systemctl --user disable onedrive   # disable auto-sync
onedrive --reauth                   # re-authenticate
```

```bash
onedrive --resync --sync --download-only --verbose   # fresh download from drive
onedrive --resync --sync --upload-only --verbose     # fresh upload local changes
onedrive --resync --sync --verbose                   # full two-way resync

onedrive --sync --download-only --verbose   # download from drive
onedrive --sync --upload-only --verbose     # upload local changes
onedrive --sync --verbose                   # sync
```

### Local
```bash
# one-way mirroring (ssd --> hdd)
rclone sync /mnt/ssd/GitHub /mnt/hdd/GitHub --progress
rclone sync /mnt/ssd/GoogleDrive /mnt/hdd/GoogleDrive --progress
rclone sync /mnt/ssd/OneDrive /mnt/hdd/OneDrive --progress
```


# Package Manager
### Installed Packages
##### Check Packages
```bash
pacman -Q           # all packages
pacman -Qs appname  # check packages
pacman -Qdt         # not used pacakges
pacman -Q | wc -l   # total number of packages
```

##### Check Packages (chronological)
```bash
grep '\[ALPM\] installed' /var/log/pacman.log \
  | awk '{ print $1, $2, $(NF-1) }' \
  | while read date time pkg; do
      if pacman -Qq "$pkg" &>/dev/null; then
        echo "$date $time   $pkg"
      fi
    done
```

### Uninstall Packages
##### Remove Packages
```bash
sudo pacman -Rns xxx
yay -Rns xxx

# -R → remove package
# -n → remove config files
# -s → remove unneeded dependencies installed with it
```

##### Remove Folders
```bash
rm -rf ~/xxx
rm -rf ~/.config/xxx
rm -rf ~/.cache/xxx
```

### Clean Packages
##### Purge Packages
```bash
sudo pacman -S pacman-contrib
```
```bash
sudo paccache -ruk0        # Remove all cache from uninstalled packages
sudo paccache -rk0         # Remove all recent versions per packages
```
```bash
yay -Sc                    # Cleans old cached package versions and builds
rm -rf ~/.cache/yay/*      # Purge build/source files
```

##### Purge Leftovers
```bash
#!/usr/bin/env bash
set -e

# Directories to check
dirs=(~/.config ~/.local/share ~/.cache)

echo "Scanning for orphaned app directories…"
echo

for base in "${dirs[@]}"; do
  echo "Checking $base:"
  shopt -s nullglob
  for dir in "$base"/*/; do
    name="$(basename "$dir")"
    # Check if any installed package matches (case-insensitive)
    if ! pacman -Qq | grep -iqx "$name"; then
      printf "  → Orphan: %s\n" "$dir"
    fi
  done
  echo
done
```
```bash
rm -rf ~/.config/appname ~/.local/share/appname ~/.cache/appname
```


# Programs
### pacman packages
```bash
nano /etc/pacman.conf
```
```bash
[multilib]
Include = /etc/pacman.d/mirrorlist
```
```bash
pacman -S fastfetch
pacman -S chromium

pacman -S python         # python --version
pacman -S python-pip     # pip --version
pacman -S python-black   # formatter
pacman -S go             # go version

pacman -S okular         # echo "application/pdf=okularApplication_pdf.desktop" >> ~/.config/mimeapps.list

pacman -S texlive
pacman -S texstudio
pacman -S libreoffice-fresh

pacman -S blender
```

### yay packages
```bash
nano ~/.config/yay/config.json
```
```bash
{
  "quiet": true,
  "cleanAfter": true
}
```
```bash
yay -S neofetch
yay -S google-chrome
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