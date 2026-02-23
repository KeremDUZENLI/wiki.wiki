# Settings
### Game Settings
```bash
PS - Upscaler  : Normal
PS - Smoothing : On

PSP Remaster - Screen Mode : Normal
PSP Remaster - 3D Display  : Off
PSP Remaster - Ad Hoc Mode : Off
```

### System Settings
```bash
Automatic Update     : Off
System Name          : PS3_20xx
Display [What's New] : Off
Disc Auto-Start      : Off
```

### Theme Settings
```bash
Theme      : Classic
Color      : ...
Background : Classic
Font       : Rounded
```

### Date and Time Settings
```bash
Date and Time     : Set via Internet
Set Automatically : On
Date Format       : DD/MM/YYYY
Time Format       : 12-Hour Clock
```

### Power Save Settings
```bash
Controller Auto-Off : After 10 Minutes
```

### Display Settings
```bash
Video Output Settings            : 480p|720p|1080p
Screensaver                      : After 5 Minutes
Cross Color Reduction Filter     : Off
RGB Full Range (HDMI)            : Full
Y Pb/Cb Pr/Cr Super-White (HDMI) : On
Deep Color Output (HDMI)         : Off
```

### Network Settings
```bash
Internet Connection Settings > Custom > Wireless > Scan
Ip Address Setting > Manual

IP Address     : 192.168.1.XXX
Subnet Mask    : 255.255.255.0
Default Router : 192.168.1.254  # ip route
Primary DNS    : 94.140.14.14   # AdGuard DNS - Primary
Secondary DNS  : 94.140.14.15   # AdGuard DNS - Secondary
MTU            : Automatic
Proxy Server   : Do Not Use
UPnP           : Enable
```



# Custom Firmware Tools
### Basic Tools
```bash
xRegistry Tools
> PS3 Region    : USA
> DVD Region    : Region 1
> BD Region     : Region A
> DVD TV System : NTSC

Fix CBOMB
```


### Cobra Tools
```bash
Toggle Gameboot           : Disable
Toggle Coldboot           : Original
Toggle Coldboot Animation : Disable
Toggle XMB Waves          : Enable   # Themes
```


### PSN Tools
```bash
Toggle PSN Protection : Enable
```


### Account Tools
##### Offline
```bash
Create accountID
Activate account
```

##### Online
```bash
Remove accountID
Disable account
```


### Dump Tools
```bash
Clean Log File  # optional
Dump IDs        # IDs.txt      (IDPS, PSID, MAC)
Dump Flash      # dump.bin     (16MiB)
Dump ERK        # eid_root_key (hard drive password)
```


### CEX2DEX Tools
```bash
Show Information
> Firmware       : 4.92 CEX
> IDPS           : Original
> TargetID       : CEX
> VSH            : CEX
> XMB Host       : CEX
> Debug Settings : CEX
```


### Service Tools
```bash
Advanced Service Tools
> Toogle HDD Space  # %8 extra total space
```


### Updates
```bash
Fixes 4.92 [v1.02]
PS1/PS2 EMU Updater Cobra [v1.0]
xai_plugin Updater [PEX/DPEX][v1.24]
```


### Factory Reset
```bash
/dev_flash2/etc/xRegistry.sys  # delete
```



# Prepare Data
### PS3
##### DKEY
```bash
pacman -S rust
```
```bash
git clone https://github.com/Redrrx/ps3dec.git
```
```bash
cd ps3dec
cargo build --release
```
```bash
cp target/release/ps3decrs /usr/local/bin/ps3dec
```
```bash
cd ..
rm -rf ps3dec
```
```bash
ps3dec "XXX.iso" --output-name "XXX_dec" --dk "32_CHAR_DKEY"
```
```bash
for iso in *.iso; do
    # 1. Exclude anything with .trash in the name
    if [[ "$iso" == *".trash"* ]]; then
        continue
    fi

    # 2. Extract the base name (removes the .iso extension)
    base="${iso%.iso}"
    dkey_file="${base}.dkey"

    # 3. Check if the matching .dkey file exists
    if [[ -f "$dkey_file" ]]; then
        # Read the key and strip any invisible newlines (fixes the 33-byte issue)
        dk_hex=$(tr -d '\n\r ' < "$dkey_file")
        
        # Set the output name to "OriginalName_dec.iso"
        out_iso="${base}_dec.iso"
        
        echo -e "\n======================================"
        echo "Decrypting: $iso"
        echo "Using Key:  $dk_hex"
        echo "Output:     $out_iso"
        echo "======================================"
        
        # Run ps3dec
        ps3dec "$iso" --output-name "$out_iso" --dk "$dk_hex"
    else
        echo "Skipping $iso (No matching .dkey file found)"
    fi
done
```


### PSX
##### BINMERGE
```bash
git clone https://github.com/putnam/binmerge
```
```bash
cd binmerge
chmod +x binmerge
```
```bash
mv binmerge /usr/local/bin/
```
```bash
cd ..
rm -rf binmerge
```
```bash
binmerge 'Disc1.cue' 'Disc1_Merged'
```
```bash
# if later change names manually
for f in *.cue; do binfile=$(ls *.bin | head -1); sed -i "s/FILE \".*\" BINARY/FILE \"$binfile\" BINARY/" "$f"; done
```

##### POP-FE
```bash
pacman -S python-pillow python-pycryptodome python-requests python-pypdf python-opencv python-gobject cairo mame-tools libsndfile tk
pip install rarfile PyPDF2 pygubu tkinterdnd2 --break-system-packages
```
```bash
git clone https://github.com/sahlberg/pop-fe
mv pop-fe /opt/
```
```bash
chmod +x /opt/pop-fe/pop-fe.py
ln -s /opt/pop-fe/pop-fe.py /usr/local/bin/pop-fe
```
```bash
pop-fe --psp-dir . \
--title "XXX" \
--game_id "SLUS00000" \
"Disc1.cue" \
"Disc2.cue"
```
```bash
# struct.error: 'I'
mkdir -p binmerge
ln -s /usr/local/bin/binmerge binmerge/binmerge
chmod +x binmerge/binmerge

pop-fe --psp-dir . \
--title "XXX" \
--game_id "SLUS00000" \
"Disc 1/Disc 1.cue" \
"Disc 2/Disc 2.cue"
```
```bash
# GUI
python /opt/pop-fe/pop-fe-ps3.py
```



# Linux
### USB (MBR)(FAT32)
```bash
sudo umount /dev/sdX1
```
```bash
sudo parted /dev/sdX
> mklabel msdos
> mkpart primary fat32 1MiB 100%
> set 1 lba on
> quit
```
```bash
sudo mkfs.vfat -F 32 -n "Verbatim" /dev/sdX1     # Fast Format
sudo mkfs.vfat -c -F 32 -n "Verbatim" /dev/sdX1  # Slow Format & Bad-Sector Scan
```

### USB (MBR)(NTFS)
```bash
sudo umount /dev/sdX1
```
```bash
sudo parted /dev/sdX
> mklabel msdos
> mkpart primary ntfs 1MiB 100%
> quit
```
```bash
sudo mkfs.ntfs -Q -L "Verbatim" /dev/sdX1  # Fast Format
sudo mkfs.ntfs -c -L "Verbatim" /dev/sdX1  # Slow Format & Bad-Sector Scan
```

### SOUND
```bash
pactl load-module module-loopback latency_msec=1
```
```bash
alsamixer
```
```bash
Line       : 40%
Line Boost : 0%
Line Out   : 100%
# Monitor  : 100%
```
```bash
LXQt Settings > Session Settings
Autostart
Add
> Name    : PS3 Audio
> Command : pactl load-module module-loopback latency_msec=1
> "Wait"  : unchecked
```

##### RESET
```bash
pactl unload-module module-loopback
alsactl init
rm -rf ~/.config/alsa
```


# File Transfer
### IMAGE
```bash
pacman -S imagemagick  # resize
pacman -S gthumb       # crop
```
```bash
magick "XXX.jpg" -resize 300x300 -define jpeg:extent=90kb "XXX.jpg"
```
```bash
find /mnt/PS3 -type f \( -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.png" -o -iname "*.webp" \) | while read -r img; do
  # Get the folder path and the file name without the extension
  dir=$(dirname "$img")
  filename=$(basename "$img")
  basename="${filename%.*}"
  
  # Set the output to always be a lowercase .jpg
  out="$dir/$basename.jpg"
  
  # Run your optimization command
  magick "$img" -resize 300x300 -define jpeg:extent=90kb "$out"
  
  # If the original file wasn't a lowercase .jpg (like a .png or .JPG), delete it
  if [ "$img" != "$out" ]; then
    rm "$img"
  fi
  
  echo "Optimized: $out"
done
```


### FILEZILLA
```bash
pacman -S filezilla
```
```bash
Edit > Settings > Transfers > Maximum simultaneous transfers: 1
```
```bash
Host: 192.168.1.XXX
Username: XXX
Password: XXX
Port: 21
Quickconnect
```


### LAN
##### PC
```bash
# CHECK IP
ip link

# Check IP Route
ip route
```
```bash
nmcli connection add type ethernet ifname enp0s25 con-name "PS3_Direct" ip4 10.1.1.1/24

nmcli connection up "PS3_Direct"
```

##### PS3
```bash
IP Address     : 10.1.1.2
Subnet Mask    : 255.255.255.0
Default Router : 10.1.1.1
Primary DNS    : 10.1.1.1
Secondary DNS  : 0.0.0.0
MTU            : Automatic
Proxy Server   : Do Not Use
UPnP           : Disable
```

##### FILEZILLA
```bash
Host     : 10.1.1.2
Username : XXX
Password : XXX
Port     : 21
Quickconnect
```

##### RESET
```bash
nmcli connection delete "PS3_Direct"
```