# 1 Pre-installation
### 1 Ram Test
```bash
pacman -S lshw dmidecode       # ram info
sudo lshw -class memory        # slot, size, speed, vendor
sudo dmidecode --type memory   # more detail

yay -S mbw                     # ram speed test
mbw -n 5 512                   # MiB: 512   Copy: 9000 MiB
```


### 1.5 Set the console keyboard layout and font
```bash
loadkeys trq
setfont lat2-16 -m 8859-9
```

### 1.6 Verify the boot mode
```bash
ls /sys/firmware/efi
```

### 1.7 Connect to the internet
```bash
ip addr show

iwctl
station wlan0 scan
station wlan0 get-networks
station wlan0 connect "SSID"
<Password>
exit

ping -c 3 archlinux.org
```

### 1.8 Update the system clock
```bash
timedatectl set-timezone Europe/Budapest
```

### 1.9 Partition the disks
```bash
lsblk -f

sgdisk --zap-all /dev/sdX  # Removes GPT + MBR tables only
wipefs --all /dev/sdX      # Removes RAID/LVM signatures

dd if=/dev/zero of=/dev/sdX bs=1M status=progress oflag=sync  # Clean All
```

##### parted (MBR|GPT)
```bash
parted /dev/sdX --align optimal
> mklabel msdos|gpt
> mkpart primary ext4|fat32 1MiB 513MiB
> set 1 boot on
> mkpart primary linux-swap 513MiB 2561MiB  # Optional
> mkpart primary ext4 2561MiB 100%
> quit

parted /dev/sdY --align optimal
> mklabel msdos|gpt
> mkpart primary ntfs 1MiB 100%
> quit
```

##### fdisk(MBR) | gdisk(GPT)
```bash
fdisk /dev/sdX
> p (print partition table)
> o (mbr) | g (gpt)

-----/mnt/boot-----
> n (new partition)
> Partition number: 1
> First sector:
> Last sector: +512M
> t (type)
> 83 (Linux)

-----/mnt-----
> n (new partition)
> Partition number: 2
> First sector:
> Last sector:
> t (type)
> 83 (Linux)

-----swap-----  # Optional
> n (new partition)
> Partition number: 3
> First sector:
> Last sector: +2G
> t (type)
> 82 (Linux swap)

> w


fdisk /dev/sdY
> p (print partition table)
> o (mbr) | g (gpt)

-----/mnt/SharedDisk-----
> n (new partition)
> Partition number: 1
> First sector:
> Last sector:
> t (type)
> 07 (NTFS)

> w
```

##### Encryption (optional)
```bash
fdisk /dev/sdX
> p (print partition table)
> g (gpt)

-----/boot/EFI-----
> n (new partition)
> Partition number: 1
> First sector:
> Last sector: +1G

-----/mnt/boot-----
> n (new partition)
> Partition number: 2
> First sector:
> Last sector: +1G

-----/mnt (volgroup0)-----
> n (new partition)
> Partition number: 3
> First sector:
> Last sector:

> t (type)
> 44 (Linux LVM)

> w
```

### 1.10 Format the partitions
```bash
mkfs.ext4 /dev/sdX1 | mkfs.fat -F32 /dev/sdX1  # UEFI bios
mkfs.ext4 /dev/sdX2 | mkfs.ext4 -E lazy_itable_init=0,lazy_journal_init=0 -c -c /dev/sdX2  # Slow Format & Bad-Sector Scan
mkswap /dev/sdX3

mkfs.ntfs -f /dev/sdY1
```

##### Encryption (optional)
```bash
mkfs.fat -F32 /dev/sdX1
mkfs.ext4 /dev/sdX2
cryptsetup luksFormat /dev/sdX3

cryptsetup open --type luks /dev/sdX3 lvm
pvcreate /dev/mapper/lvm
vgcreate volgroup0 /dev/mapper/lvm
lvcreate -L 30GB volgroup0 -n lv_root
lvcreate -L 100%FREE volgroup0 -n lv_home

vgdisplay | lvdisplay

modprobe dm_mod
vgscan
vgchange -ay

mkfs.ext4 /dev/volgroup0/lv_root
mkfs.ext4 /dev/volgroup0/lv_home
```


### 1.11 Mount the file systems
```bash
mount /dev/sdX2 /mnt
mount --mkdir /dev/sdX1 /mnt/boot | mount --mkdir /dev/sdX1 /mnt/boot/efi
swapon /dev/sdX3

mount --mkdir -t ntfs3 /dev/sdY1 /mnt/SharedDisk
```

##### Encryption (optional)
```bash
mount /dev/volgroup0/lv_root /mnt
mount --mkdir /dev/volgroup0/lv_home /mnt/home

mount --mkdir /dev/sdX2 /mnt/boot
```

# 2 Installation
### 2.1 Select the mirrors
```bash
reflector --country Hungary,Austria,Germany --age 12 --protocol https --sort rate --save /etc/pacman.d/mirrorlist

less /etc/pacman.d/mirrorlist
```

### 2.2 Install essential packages
```bash
pacstrap -K /mnt base base-devel linux linux-firmware networkmanager network-manager-applet dosfstools mtools nano
```

# 3 Configure the system
### 3.1 Fstab
```bash
parted /dev/sdX1 set 1 boot on  # If not done yet

genfstab -U -p /mnt >> /mnt/etc/fstab
nano /mnt/etc/fstab
> UUID=XXXX-XXXX  /SharedDisk  ntfs3  defaults,noatime,uid=1000,gid=1000  0  0
```

```bash
sudo pacman -S arch-install-scripts        # desktop env
sudo genfstab -U / | sudo tee /etc/fstab   # re-generate
```

### 3.2 Chroot
```bash
arch-chroot /mnt
```

### 3.3 Time
```bash
ln -sf /usr/share/zoneinfo/Europe/Budapest /etc/localtime
hwclock --systohc
```

### 3.4 Localization
```bash
nano /etc/locale.gen
> en_US.UTF-8 UTF-8
> tr_TR.UTF-8 UTF-8
locale-gen

nano /etc/locale.conf
> LANG=en_US.UTF-8
> LC_NUMERIC=tr_TR.UTF-8
> LC_TIME=tr_TR.UTF-8
> LC_MONETARY=tr_TR.UTF-8
> LC_PAPER=tr_TR.UTF-8
> LC_MEASUREMENT=tr_TR.UTF-8

nano /etc/vconsole.conf
> KEYMAP=trq
> FONT=lat2-16
> FONT_MAP=8859-9
```

### 3.5 Network configuration
```bash
echo HostName > /etc/hostname

nano /etc/hosts
> 127.0.0.1   localhost
> ::1         localhost
> 127.0.1.1   HostName.localdomain HostName

systemctl enable NetworkManager
```

### 3.6 Packages
```bash
pacman -S linux-headers sudo git openssh os-prober lvm2
systemctl enable sshd
```

##### CPU
```bash
pacman -S intel-ucode   # Intel
pacman -S amd-ucode     # AMD
```

##### GPU
```bash
lspci | grep -E "VGA|3D"

pacman -S mesa                  # OpenGL/Vulkan for Intel & AMD

pacman -S intel-media-driver    # VA‑API for Intel GPUs
pacman -S xf86-video-intel      # Intel drivers

pacman -S libva-mesa-driver   	# VA‑API for AMD GPUs

pacman -S nvidia nvidia-utils nvidia-settings 	# NVIDIA proprietary drivers
nvidia-xconfig
systemctl enable nvidia-persistenced
```

```bash
# For old NVIDIA drivers
su - UserName

nano /etc/pacman.conf
> [multilib]
> Include = /etc/pacman.d/mirrorlist
pacman -Sy
pacman -S lib32-zlib lib32-libglvnd

cd ~
git clone https://aur.archlinux.org/nvidia-470xx-utils.git
cd nvidia-470xx-utils
makepkg -si
rm -rf ~/nvidia-470xx-utils

cd ~
git clone https://aur.archlinux.org/lib32-nvidia-470xx-utils.git
cd lib32-nvidia-470xx-utils
makepkg -si
rm -rf ~/lib32-nvidia-470xx-utils

sudo nvidia-xconfig
systemctl enable nvidia-persistenced

su - root
```

##### AUDIO
```bash
pacman -S pipewire pipewire-pulse wireplumber alsa-utils

systemctl --user enable pipewire
systemctl --user enable pipewire-pulse
systemctl --user enable wireplumber
```

### 3.7 Root password
```bash
passwd
useradd -m -g users -G wheel UserName
passwd UserName

EDITOR=nano visudo
> %wheel ALL=(ALL:ALL) ALL
```

### 3.8 Boot loader
##### Syslinux (MBR)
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

##### Systemd-boot (GPT)
```bash
# bootctl
bootctl install
bootctl --version
bootctl list
```

```bash
# bootctl config
nano /boot/loader/loader.conf
> default arch
> timeout 3
> editor no
> console-mode 2   # 0-5
```

```bash
# bootctl boot list
mkdir -p /boot/loader/entries

nano /boot/loader/entries/arch.conf
> title   Arch Linux
> linux   /vmlinuz-linux
> initrd  /initramfs-linux.img
> options root=PARTUUID=YYYY-YYYY rw   # 'blkid /dev/sdX2' (PARTUUID)

nano /boot/loader/entries/windows.conf
> title   Windows 11
> loader  /EFI/Microsoft/Boot/bootmgfw.efi
```

```bash
# efibootmanager boot list (optional)
pacman -S efibootmgr

efibootmgr -v

efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Arch Linux" --loader '\EFI\systemd\systemd-bootx64.efi'
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Windows Boot Manager" --loader '\EFI\Microsoft\Boot\bootmgfw.efi'

efibootmgr --bootorder 0000,0001


# !efibootmanager boot list delete
efibootmgr --bootnum 0001 --delete-bootnum
efibootmgr --bootnum 0002 --delete-bootnum
```

##### GRUB (MBR)
```bash
pacman -S grub
grub-install --target=i386-pc --boot-directory=/mnt/boot /dev/sdX --recheck
grub-mkconfig -o /boot/grub/grub.cfg
```

##### GRUB (GPT)
```bash
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB --recheck
grub-mkconfig -o /boot/grub/grub.cfg
```

##### Encryption (optional)
```bash
pacman -S grub efibootmgr

nano /etc/default/grub
> GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 cryptdevice=/dev/sdXp3:volgroup0 quiet"

mount --mkdir /dev/sdXp1 /boot/EFI

grub-install --target=x86_64-efi --bootloader-id=grub_uefi --recheck
cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo
grub-mkconfig -o /boot/grub/grub.cfg
```

### 3.9 GUI
```bash
pacman -S xorg xorg-xrandr
```

##### GNOME
```bash
pacman -S gnome 
pacman -S gdm
systemctl enable gdm
```

##### Xfce
```bash
pacman -S xfce4 
pacman -S lightdm lightdm-gtk-greeter
systemctl enable lightdm
```

##### LXQt
```bash
pacman -S lxqt lxqt-session breeze-icons
pacman -S sddm
systemctl enable sddm
```

```bash
pacman -S pcmanfm-qt       # Handles desktop wallpaper & icons
pacman -S xdg-user-dirs    # Auto-creates standard folders like Desktop
pacman -S lxqt-qtplugin    # Better integration for Qt apps

pacman -S gvfs             # File system integration (removable drives)
pacman -S picom            # Lightweight compositor (for smooth rendering)
```

### 3.10 Swap

| Total RAM | Swap Strategy    | Primary Swap       | Fallback Swap  | Compression | Swappiness |
| --------- | ---------------- | ------------------ | -------------- | ----------- | ---------- |
| ≤ 4 GB    | zram  + swapfile | zram = %50-75 RAM  | swapfile = 4GB | lz4         | 60         |
| 4-8 GB    | zswap + swapfile | swapfile = 4GB-8GB | —              | lz4         | 10         |
| > 8 GB    | zswap + swapfile | swapfile = 8GB     | —              | lz4         | 10         |

##### zram
```bash
pacman -S zram-generator
nano /etc/systemd/zram-generator.conf
> [zram0]
> zram-size = ram
> compression-algorithm = lz4   # lz4 (less CPU) | zstd (high compress)
> swap-priority = 100
> fs-type = swap

!Note: zswap.enabled=0
```

##### zswap
```bash
# Syslinux
nano /boot/syslinux/syslinux.cfg
>      APPEND root=UUID=XXXX-XXXX rw zswap.enabled=1 zswap.compressor=lz4 zswap.max_pool_percent=20

# Systemd-boot
nano /boot/loader/entries/arch.conf
> options root=PARTUUID=YYYY-YYYY rw zswap.enabled=1 zswap.compressor=lz4 zswap.max_pool_percent=20

# GRUB
nano /etc/default/grub
> GRUB_CMDLINE_LINUX_DEFAULT="zswap.enabled=1 zswap.compressor=lz4 zswap.max_pool_percent=20"
grub-mkconfig -o /boot/grub/grub.cfg
```

##### swapfile
```bash
fallocate -l 8G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
nano /etc/fstab
> /swapfile none swap defaults 0 0
```

##### swappiness (optional)
```bash
nano /etc/sysctl.d/99-swappiness.conf
> vm.swappiness=10
sysctl --system

cat /proc/sys/vm/swappiness
```

##### activate
```bash
systemctl daemon-reexec
```

### 3.11 Initramfs
```bash
sudo timedatectl set-ntp true
sudo localectl set-keymap --no-convert trq
sudo localectl set-x11-keymap --no-convert tr qwerty

locale
localectl status
```

```bash
nano /etc/mkinitcpio.conf
> MODULES=(lz4 lz4_compress)
> COMPRESSION="lz4"
```

```bash
sudo mkinitcpio -P
```

##### Encryption (optional)
```bash
nano /etc/mkinitcpio.conf
> HOOKS=(base udev autodetect modconf block encrypt lvm2 filesystems keyboard fsck)
mkinitcpio -P linux
```

# 4 Reboot
```bash
exit
umount -l /mnt
reboot
```

# 5 Post-installation
### test
```bash
lsblk -f        # Verify mounts
findmnt         # Check mount tree

swapon --show   # Show swap
free -h         # RAM + swap
zramctl         # ZRAM status

cat /sys/module/zswap/parameters/compressor   # Should show: lz4

locale                            # language
localectl status                  # keyboard layout
timedatectl status                # date/time
systemctl status NetworkManager   # internet

nvidia-settings                   # gpu
speaker-test -t wav -c 2 -l 1     # speakers
```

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