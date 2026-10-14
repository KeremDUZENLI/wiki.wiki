# Package Manager
### pacman
```bash
nano /etc/pacman.conf
```
```bash
[options]
IgnorePkg = blender

[multilib]
Include = /etc/pacman.d/mirrorlist
```
```bash
pacman -Syyu gthumb  # Refresh all package databases
```

### yay
```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
rm -rf ~/yay
```
```bash
nano ~/.config/yay/config.json
```
```bash
{
  "QUIET": true,
  "CLEAN_AFTER": true
}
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



# Programs Drive
### GitHub
```bash
pacman -S gnome-keyring     # secret-tool store --label test a b
```
```bash
yay -S github-desktop-bin
```


### GoogleDrive
```bash
pacman -S rclone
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
> sync_dir = "$HOME/DATA/OneDrive"
> threads = "2"
```
```bash
systemctl --user disable onedrive                                          # disable auto-sync
onedrive --reauth                                                          # re-authenticate

onedrive --resync --sync --download-only --cleanup-local-files --verbose   # download from drive
onedrive --resync --sync --upload-only --verbose                           # upload local changes
onedrive --resync --sync --verbose                                         # full two-way resync
```



# Cleaning
### Uninstaller
```bash
cat << 'EOF' >> ~/.zshrc
# ==============================================================================
# Arch Linux Application Uninstaller
# ==============================================================================

uninstall-app() {
  local target="$1"

  # Guard clause: require non-empty input
  if [[ -z "$target" ]]; then
    echo "[-] Error: Package name required." >&2
    return 1
  fi

  echo "[*] Initializing purge sequence for: ${target}"

  # 1. Terminate running process instances
  killall "${target}" 2>/dev/null || pkill -f "${target}" 2>/dev/null || true

  # 2. System-Level Package Manager Purge
  if pacman -Qq "$target" >/dev/null 2>&1; then
    echo "[*] Invoking pacman database state removal (-Rns)..."
    sudo pacman -Rns "$target"
  elif command -v yay >/dev/null && yay -Qq "$target" >/dev/null 2>&1; then
    echo "[*] Invoking AUR database state removal..."
    yay -Rns "$target"
  else
    echo "[!] Warning: '${target}' not found in pacman/AUR. Executing localized artifact purge only."
  fi

  # 3. Enumerate XDG Base Directory boundaries and legacy dotfiles
  local config_home="${XDG_CONFIG_HOME:-$HOME/.config}"
  local cache_home="${XDG_CACHE_HOME:-$HOME/.cache}"
  local data_home="${XDG_DATA_HOME:-$HOME/.local/share}"
  local state_home="${XDG_STATE_HOME:-$HOME/.local/state}"

  local -a targets=(
    "$config_home/${target}"
    "$config_home/${target}rc"
    "$cache_home/${target}"
    "$data_home/${target}"
    "$state_home/${target}"
    "$HOME/.${target}"
    "$HOME/.${target}rc"
  )

  # 4. Remove verified artifacts using safe iterator
  echo "[*] Scanning for orphaned user-space artifacts..."
  for item in "${targets[@]}"; do
    if [[ -e "$item" ]]; then
      echo "  -> Removing: ${item}"
      /bin/rm -rf "$item"
    fi
  done

  echo "[+] Purge completed successfully for: ${target}"
}


EOF
```
```bash
source ~/.zshrc
```


### Uninstall Apps
```bash
uninstall-app "Visual Studio Code"
uninstall-app "/Applications/Slack.app"
```


### Clear Package Manager
```bash
sudo pacman -Rns $(pacman -Qtdq) 2>/dev/null || true && \
paccache -rk0 -ruk0 && \
yay -Sc --noconfirm && \
rm -rf ~/.cache/yay/*
```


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