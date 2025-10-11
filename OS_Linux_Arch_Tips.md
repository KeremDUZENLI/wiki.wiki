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