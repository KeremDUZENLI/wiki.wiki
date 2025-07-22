# Programs
## pacman packages
```bash
pacman -S fastfetch
pacman -S chromium
pacman -S python       # python --version
pacman -S python-pip   # pip --version
pacman -S go           # go version
```

## yay packages
```bash
yay -S neofetch
yay -S google-chrome
yay -S github-desktop-bin
yay -S visual-studio-code-bin
yay -S onedrive-abraunegg      # ldc | liblphobos | No
```

##### Open with VSCode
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

##### OneDrive Config
```
nano ~/.config/onedrive/sync_list
> /FOLDER1/*
> /FOLDER2/*

nano ~/.config/onedrive/config
> sync_dir = "/SharedDisk/ONEDRIVE"

systemctl --user disable onedrive   # disable auto-sync

onedrive --resync --synchronize     # when config modified
onedrive --synchronize              # start onedrive
onedrive --synchronize --verbose    # start onedrive in verbose
```