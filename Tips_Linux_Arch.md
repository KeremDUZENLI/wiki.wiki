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



# Installed Packages
### Check Packages
```bash
pacman -Q           # all packages
pacman -Qs appname  # check packages
pacman -Qdt         # not used pacakges
pacman -Q | wc -l   # total number of packages
```

### Check Packages (chronological)
```bash
grep '\[ALPM\] installed' /var/log/pacman.log \
  | awk '{ print $1, $2, $(NF-1) }' \
  | while read date time pkg; do
      if pacman -Qq "$pkg" &>/dev/null; then
        echo "$date $time   $pkg"
      fi
    done
```



# Cleaning
```bash
cat << 'EOF' >> ~/.bashrc

# ==============================================================================
# Application Lifecycle & State Management (Linux / XDG)
# ==============================================================================

uninstall-app() {
  local app_name="$1"
  if [[ -z "$app_name" || ${#app_name} -lt 2 ]]; then
    echo "[-] Error: Provide a valid package or application name (minimum 2 characters)." >&2
    return 1
  fi

  echo "[*] Locating artifacts and package status for: ${app_name}"
  local -a targets_to_delete

  # 1. Enumerate canonical XDG directories
  local xdg_dirs=(
    "${XDG_CONFIG_HOME:-$HOME/.config}"
    "${XDG_DATA_HOME:-$HOME/.local/share}"
    "${XDG_CACHE_HOME:-$HOME/.cache}"
    "${XDG_STATE_HOME:-$HOME/.local/state}"
  )

  shopt -s nullglob
  for base in "${xdg_dirs[@]}"; do
    if [[ -d "$base" ]]; then
      for match in "$base"/"$app_name"*; do
        targets_to_delete+=("$match")
      done
    fi
  done
  shopt -u nullglob

  # 2. Display staged deletion manifest
  if (( ${#targets_to_delete[@]} > 0 )); then
    echo -e "\n[!] The following filesystem paths are staged for permanent deletion:"
    for path in "${targets_to_delete[@]}"; do
      echo "  -> ${path}"
    done
  else
    echo "[-] No residual user state directories detected."
  fi

  # 3. Interactive confirmation barrier
  read -r -p "Proceed with package uninstallation and artifact purge? (y/N): " reply
  echo ""
  if [[ ! "$reply" =~ ^[Yy]$ ]]; then
    echo "[-] Aborted. No changes were made."
    return 0
  fi

  # 4. Terminate active processes
  killall "${app_name}" 2>/dev/null || true

  # 5. Evict system or AUR package via pacman if present
  if pacman -Qq "$app_name" &>/dev/null; then
    echo "[*] Removing package via pacman..."
    sudo pacman -Rns --noconfirm "$app_name"
  fi

  # 6. Execute deterministic filesystem removal
  for item in "${targets_to_delete[@]}"; do
    echo "  -> Removing: $item"
    rm -rf "$item"
  done

  echo "[+] Uninstallation and state purge complete for: ${app_name}"
}

find-orphan() {
  local dirs=(
    "${XDG_CONFIG_HOME:-$HOME/.config}"
    "${XDG_DATA_HOME:-$HOME/.local/share}"
    "${XDG_CACHE_HOME:-$HOME/.cache}"
  )

  echo "[*] Scanning XDG directories for unmapped packages..."
  shopt -s nullglob

  for base in "${dirs[@]}"; do
    [[ -d "$base" ]] || continue
    echo "Checking: $base"
    for dir in "$base"/*/; do
      local name
      name="$(basename "$dir")"
      if ! pacman -Qq | grep -iqx "$name"; then
        printf "  -> Unmapped candidate: %s\n" "$dir"
      fi
    done
  done

  shopt -u nullglob
}

purge-orphan() {
  local target="$1"
  if [[ -z "$target" || ${#target} -lt 2 ]]; then
    echo "[-] Error: Target identifier must be at least 2 characters." >&2
    return 1
  fi

  echo "[*] Staging artifacts matching target: ${target}"
  local -a targets_to_delete

  local xdg_dirs=(
    "${XDG_CONFIG_HOME:-$HOME/.config}"
    "${XDG_DATA_HOME:-$HOME/.local/share}"
    "${XDG_CACHE_HOME:-$HOME/.cache}"
    "${XDG_STATE_HOME:-$HOME/.local/state}"
  )

  shopt -s nullglob
  for base in "${xdg_dirs[@]}"; do
    if [[ -d "$base" ]]; then
      for match in "$base"/"$target"*; do
        targets_to_delete+=("$match")
      done
    fi
  done
  shopt -u nullglob

  if (( ${#targets_to_delete[@]} == 0 )); then
    echo "[-] No residual artifacts found matching: ${target}"
    return 0
  fi

  echo -e "\n[!] The following residual paths are staged for permanent deletion:"
  for path in "${targets_to_delete[@]}"; do
    echo "  -> ${path}"
  done

  read -r -p "Permanently remove these residual items? (y/N): " reply
  echo ""
  if [[ ! "$reply" =~ ^[Yy]$ ]]; then
    echo "[-] Aborted. No items were removed."
    return 0
  fi

  for item in "${targets_to_delete[@]}"; do
    echo "  -> Removing: $item"
    rm -rf "$item"
  done

  echo "[+] Purge completed for: ${target}"
}
EOF

source ~/.bashrc
```
```bash
# 1. Uninstall Apps
uninstall-app "xxx"

# 2. Find Potential Leftover Directories
find-orphan

# 3. Clean Leftover
purge-orphan "yyy"

# 4. Clear Package Manager Build Files and Downloads
sudo pacman -Rns $(pacman -Qtdq) 2>/dev/null || true && \
paccache -rk0 -ruk0 && \
yay -Sc --noconfirm && \
rm -rf ~/.cache/yay/*
```



# Disk Test
### Speed Test
##### 1. Path
```bash
cd /home/kerem/Desktop
```

##### 2. Write Speed
```bash
dd if=/dev/zero of=testfile bs=1G count=1 oflag=direct
```

##### 3. Read Speed
```bash
dd if=testfile of=/dev/null bs=1G count=1 iflag=direct
```

##### 4. Cleanup
```bash
rm testfile
```

### Health Test
##### 1. Install
```bash
pacman -S smartmontools
```

##### 2. Health Summary
```bash
smartctl -H /dev/sdX
```

##### 3. Detailed Percentage
```bash
smartctl -A /dev/sdX
```

##### 4. Results
```bash
Media_Wearout_Indicator=
100-90: Brand new/Healthy
50-20: Old, but working
Below 10: Critical

Reallocated_Sector_Ct=
should be 0
```


# HDD >> SSD
### 1. Partition (Disks)
##### Boot from Arch Linux ISO
```bash
lsblk -f

sgdisk --zap-all /dev/sdX  # Removes GPT + MBR tables only
wipefs --all /dev/sdX      # Removes RAID/LVM signatures
blkdiscard -f /dev/sdX     # Resets SSD cells
```

##### parted (MBR|GPT)
```bash
parted /dev/sdX --align optimal
> mklabel msdos|gpt
> mkpart primary ext4|fat32 1MiB 513MiB
> set 1 boot on
> mkpart primary ext4 513MiB 100%
> quit
```

##### Format the partitions
```bash
mkfs.ext4 /dev/sdX1 | mkfs.fat -F32 /dev/sdX1   # UEFI bios
mkfs.ext4 /dev/sdX2 | mkfs.ext4 -E lazy_itable_init=0,lazy_journal_init=0 -c -c /dev/sdX2   # Slow Format & Bad-Sector Scan
```

### 2. Migration (Cloning the System)
##### Mount
```bash
mkdir -p /mnt/new_ssd
mkdir -p /mnt/old_hdd

# Mount the NEW SSD parts
mount /dev/sda2 /mnt/new_ssd
mkdir /mnt/new_ssd/boot
mount /dev/sda1 /mnt/new_ssd/boot

# Mount the OLD HDD (Root partition)
mount /dev/sdb2 /mnt/old_hdd
mount /dev/sdb1 /mnt/old_hdd/boot
```

##### Copy Data
```bash
rsync -aAXv --delete --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found","/swapfile"} /mnt/old_hdd/ /mnt/new_ssd/
```

##### Fstab
```bash
genfstab -U -p /mnt/new_ssd >> /mnt/new_ssd/etc/fstab
nano /mnt/new_ssd/etc/fstab
> # Comment out old ones
```

### 3. Bootloader
##### Syslinux (MBR)
```bash
arch-chroot /mnt/new_ssd
```
```bash
pacman -S syslinux
mkdir -p /boot/syslinux
cp -r /usr/lib/syslinux/bios/*.c32 /boot/syslinux
extlinux --install /boot/syslinux
dd bs=440 count=1 conv=notrunc if=/usr/lib/syslinux/bios/mbr.bin of=/dev/sda
nano /boot/syslinux/syslinux.cfg
> UI menu.c32
> PROMPT 0
> TIMEOUT 30
> DEFAULT arch

> LABEL arch
>     MENU LABEL Arch Linux
>     LINUX /vmlinuz-linux
>     INITRD /initramfs-linux.img
>     APPEND root=UUID=XXXX-XXXX rw  # lsblk -f (sdX2)
```
```bash
exit
umount -R /mnt/new_ssd
reboot
```

### 4. Test
```bash
lsblk -f        # Verify mounts
findmnt         # Check mount tree

swapon --show   # Show swap (no swap now)
free -h         # RAM + swap
zramctl         # ZRAM status

cat /sys/module/zswap/parameters/compressor   # Should show: lz4

locale                            # language
localectl status                  # keyboard layout
timedatectl status                # date/time
```

### 5. Add Other Disks
##### Boot from SSD
```bash
# if ntfs
sudo pacman -S ntfs-3g

sgdisk --zap-all /dev/sdX  # Removes GPT + MBR tables only
wipefs --all /dev/sdX      # Removes RAID/LVM signatures
```

##### parted (MBR|GPT)
```bash
parted /dev/sdX --align optimal
> mklabel gpt
> mkpart primary ext4|ntfs 1MiB 100%
> quit
```

##### Format the partitions
```bash
| Format | Fast Format                         | Slow Format                                                                    |
| ------ | ----------------------------------- | ------------------------------------------------------------------------------ |
| ext4   | mkfs.ext4 -L "Label" /dev/sdX1      | mkfs.ext4 -E lazy_itable_init=0,lazy_journal_init=0 -c -c -L "Label" /dev/sdX1 |
| ntfs   | mkfs.ntfs -Q -L "Label" /dev/sdX1   | mkfs.ntfs -L "Label" /dev/sdX1                                                 |
| fat32  | mkfs.fat -F 32 -L "Label" /dev/sdX1 | mkfs.fat -F 32 -c -L "Label" /dev/sdX1                                         |
```

##### Fstab
```bash
lsblk -f

nano /etc/fstab
> # HDD (000GB)
> UUID=XX-XX-XX-XX-XX    /mnt/XXX  ext4     defaults,noatime                                                    0  2
> UUID=XXXX-XXXX         /mnt/XXX  exfat    defaults,nofail,uid=1000,gid=1000,dmask=022,fmask=133               0  0
> UUID=XXXXXXXXXXXXXXXX  /mnt/XXX  ntfs3    defaults,noatime,uid=1000,gid=1000,umask=000                        0  0  # New-Fast
> UUID=XXXXXXXXXXXXXXXX  /mnt/XXX  ntfs-3g  defaults,nosuid,nodev,nofail,uid=1000,gid=1000,dmask=022,fmask=133  0  0  # Stable-Slow


systemctl daemon-reload
mount -a
```

##### Permissions (ext4)
```bash
chown -R kerem:users /mnt/HDD
chmod 755 /mnt/HDD
```

# /home/kerem/HDD >> /mnt/HDD
### 1. Create Folders
```bash
mkdir -p /mnt/HDD
mkdir -p /mnt/PS3
```

### 2. Umount Disks
```bash
umount /home/kerem/Data_HDD
umount /home/kerem/Data_PS3
```

### 3. Fstab
```bash
lsblk -f

nano /etc/fstab
> # HDD (000GB)
> UUID=XX-XX-XX-XX-XX    /mnt/XXX  ext4     defaults,noatime                                                    0  2
> UUID=XXXX-XXXX         /mnt/XXX  exfat    defaults,nofail,uid=1000,gid=1000,dmask=022,fmask=133               0  0
> UUID=XXXXXXXXXXXXXXXX  /mnt/XXX  ntfs3    defaults,noatime,uid=1000,gid=1000,umask=000                        0  0  # New-Fast
> UUID=XXXXXXXXXXXXXXXX  /mnt/XXX  ntfs-3g  defaults,nosuid,nodev,nofail,uid=1000,gid=1000,dmask=022,fmask=133  0  0  # Stable-Slow

systemctl daemon-reload
mount -a
```

### 4. Permissions (ext4)
```bash
chown -R kerem:users /mnt/HDD
chmod 755 /mnt/HDD
```

### 5. Delete Old Folders
```bash
rmdir /home/kerem/Data_HDD
rmdir /home/kerem/Data_PS3
```


# Swapfile >> zRAM
### 1. Swapfile Remove
```bash
swapoff /swapfile
rm /swapfile
nano /etc/fstab
> /swapfile    none    swap    defaults    0 0  # DELETE that line
```

### 2. zRAM Install
```bash
pacman -S zram-generator
nano /etc/systemd/zram-generator.conf
> [zram0]
> zram-size = 1536             # (1.5 GB x 1024 = 1536 MB)
> compression-algorithm = lz4  # lz4 (less CPU) | zstd (high compress)
> swap-priority = 100
> fs-type = swap

nano /boot/syslinux/syslinux.cfg
> APPEND root=UUID=XXXX-XXXX rw zswap.enabled=0
```

### 3. zRAM + Swapfile (optional)
##### swapfile
```bash
swapoff -a

fallocate -l 6G /swapfile
chmod 600 /swapfile
mkswap /swapfile

nano /etc/fstab
> /swapfile    none    swap    defaults,priority=0    0 0
```

##### swappiness (optional)
```bash
nano /etc/sysctl.d/99-swappiness.conf
> vm.swappiness=10
sysctl --system

cat /proc/sys/vm/swappiness
```

### 4. Reload
```bash
reboot

systemctl daemon-reload
systemctl start /dev/zram0
swapon -a

zramctl
# output should be:
NAME       ALGORITHM  DISKSIZE  DATA  COMPR  TOTAL  STREAMS  MOUNTPOINT
/dev/zram0 lz4        2.5G      4K    74B    12K    2        [SWAP]

swapon --show   # Show swap
free -h         # RAM + swap
```