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
```

##### VSCode
```bash
yay -S visual-studio-code-bin
```

```bash
mkdir -p ~/.local/share/file-manager/actions
nano ~/.local/share/file-manager/actions/open-folder-vscode.desktop
```

```bash
[Desktop Entry]
Type=Action
Name=Open Folder in VS Code
Icon=code
Profiles=on_folders;

[X-Action-Profile on_folders]
MimeTypes=inode/directory;
Exec=code %f
```