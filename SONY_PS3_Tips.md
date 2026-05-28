# GAME PREPARE
### PS2
##### PS2 PNACHER
```bash
pacman -S base-devel meson ninja gtk4 glib2 libcdio
```
```bash
git clone https://github.com/Snaggly/PS2_Pnacher.git
```
```bash
cd PS2_Pnacher
meson setup build
```
```bash
cd build
sed -i '4i #include <cstdint>' ../include/PnachTools.h

ninja
ninja install
```
```bash
# Terminal Launch
io.github.Snaggly.PS2_Pnacher

# Start Menu Shortcut
cp /usr/local/share/applications/io.github.Snaggly.PS2_Pnacher.desktop ~/.local/share/applications/
```

##### PNACH
```bash
nano ~/Desktop/XXX.pnach
```
```bash
md5sum "XXX.iso"
```
```bash
curl -L -o ~/Desktop/SLUS-20362_1D2818AF.pnach https://raw.githubusercontent.com/PCSX2/pcsx2_patches/main/patches/SLUS-20362_1D2818AF.pnach
```


### PS3
##### DKEY | KEY
```bash
pacman -S vim
pacman -S rust
```
```bash
cat "XXX.dkey"
```
```bash
xxd -p -c 16 "XXX.key"
```

##### DECRYPT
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
out_dir="/home/kerem/Desktop/decrypted"

for iso in *_encrypted.iso; do
    # 1. Exclude anything with .trash in the name
    if [[ "$iso" == *".trash"* ]]; then
        continue
    fi

    # 2. Extract the base name (everything before _encrypted.iso)
    base="${iso%_encrypted.iso}"
    key_file="${iso%.iso}.key"
    out_iso="$out_dir/${base}"

    # 3. Check if the matching .key file actually exists
    if [[ -f "$key_file" ]]; then

        # 4. Extract the 32-character hex string from the 16-byte binary .key file
        dk_hex=$(xxd -p -c 16 "$key_file")
        
        echo -e "\n======================================"
        echo "🎮 Encrypted: $iso"
        echo "🔑 Key      : $dk_hex"
        echo "💾 Decrypted: $out_iso"
        echo "======================================"
        
        # 5. Run ps3dec to do the magic
        ps3dec "$iso" --output-name "$out_iso" --dk "$dk_hex" --skip

    else
        echo "⏭️  Skipping: $iso (No matching .key file found)"
    fi
done
```

##### VERIFY 
```bash
mkdir -p /mnt/DISCX
```
```bash
mount -t udf -o loop "XXX_encypted.iso" /mnt/DISCX
```
```bash
ls -l /mnt/DISCX

head -c 4 /mnt/DISCX/PS3_GAME/USRDIR/EBOOT.BIN
```
```bash
umount /mnt/DISCX

rmdir /mnt/DISCX
```
```bash
# Define our temporary mount folder
mnt_dir="/mnt/DISCX"

for iso in *.iso; do
    # 1. Skip the encrypted originals! We only want to test the new files.
    if [[ "$iso" == *"_encrypted.iso"* ]]; then
        continue
    fi

    echo -e "\n======================================"
    echo "🔍 Verifying: $iso"
    echo "======================================"

    # 2. Create the temporary mount folder
    sudo mkdir -p "$mnt_dir"

    # 3. Mount the ISO (The 2>/dev/null hides the "read-only" warning to keep the terminal clean)
    sudo mount -t udf -o loop "$iso" "$mnt_dir" 2>/dev/null

    # Check if it mounted successfully before trying to read it
    if mountpoint -q "$mnt_dir"; then
        
        # 4. Show the directory contents (just to prove it mounted)
        echo "📂 Disc Contents:"
        ls -l "$mnt_dir"
        echo ""

        # 5. Read the EBOOT.BIN header (We grab 3 bytes to look exactly for 'SCE')
        header=$(sudo head -c 3 "$mnt_dir/PS3_GAME/USRDIR/EBOOT.BIN")
        
        echo -n "📝 EBOOT Header: "
        if [[ "$header" == "SCE" ]]; then
            echo -e "\e[32m$header (✅ SUCCESS - Perfectly Decrypted!)\e[0m"
        else
            echo -e "\e[31m$header (❌ FAILED - Still Scrambled!)\e[0m"
        fi

        # 6. Unmount the ISO
        sudo umount "$mnt_dir"
    else
        echo -e "\e[31m❌ ERROR: Could not mount $iso\e[0m"
    fi

    # 7. Delete the temporary folder
    sudo rmdir "$mnt_dir"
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
pop-fe --ps3-pkg="XXX.pkg" \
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

pop-fe --ps3-pkg="XXX.pkg" \
--title "XXX" \
--game_id "SLUS00000" \
"Disc1.cue" \
"Disc2.cue"
```
```bash
# GUI
python /opt/pop-fe/pop-fe-ps3.py
```



# IMAGE PREPARE
```bash
pacman -S imagemagick  # resize
pacman -S gthumb       # crop
```
```bash
magick "XXX.JPG" -resize 300x300 -define jpeg:extent=25kb "XXX.JPG"
```
```bash
find . -path "*/.Trash*" -prune -o -type f \( -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.png" -o -iname "*.webp" \) | while read -r img; do

  # Get the folder path and the file name without the extension
  dir=$(dirname "$img")
  filename=$(basename "$img")
  basename="${filename%.*}"
  
  # Set the output to always be an uppercase .JPG
  out="$dir/$basename.JPG"
  
  # Limit size to 25kb
  magick "$img" -resize 300x300 -define jpeg:extent=25kb "$out"
  
  # If the original file wasn't an uppercase .JPG (like a .png or a lowercase .jpg), delete it
  if [ "$img" != "$out" ]; then
    rm "$img"
  fi
  
  echo "Optimized: $out"
done
```

### RETRO
```bash
/dev_hdd0/game/BLES80608/USRDIR/covers_retro/
```
```bash
• FBA [FinalBurn Alpha / Arcade]
  YEAR : 1980
  CPU  : 16-bit Motorola 68000 @ 12 MHz
  DIR  : fba
  GAME : /dev_hdd0/ROMS/fba

• NES [Nintendo Entertainment System]
  YEAR : 1983
  CPU  : 8-bit Ricoh 2A03 @ 1.79 MHz
  DIR  : nes
  GAME : /dev_hdd0/ROMS/nes

• PCE [PC Engine / TurboGrafx-16]
  YEAR : 1987
  CPU  : 8-bit Hudson Soft HuC6280 @ 7.16 MHz
  DIR  : pce
  GAME : /dev_hdd0/ROMS/pce

• GENESIS [Sega Genesis / Mega Drive]
  YEAR : 1988
  CPU  : 16-bit Motorola 68000 @ 7.6 MHz
  DIR  : genesis
  GAME : /dev_hdd0/ROMS/genesis

• SNES [Super Nintendo]
  YEAR : 1990
  CPU  : 16-bit Ricoh 5A22 @ 3.58 MHz
  DIR  : snes
  GAME : /dev_hdd0/ROMS/snes

• PRB [PrBoom / DOOM Engine]
  YEAR : 1993
  CPU  : 32-bit Intel 386 @ 25 MHz
  DIR  : prb
  GAME : /dev_hdd0/ROMS/prb

• PSX [Sony PlayStation 1]
  YEAR : 1994
  CPU  : 32-bit MIPS R3000A @ 33.8 MHz
  DIR  : psx
  GAME : /dev_hdd0/PSXISO

• WSW [WonderSwan]
  YEAR : 1999
  CPU  : 16-bit NEC V30MZ @ 3.07 MHz
  DIR  : wsw
  GAME : /dev_hdd0/ROMS/wsw

• GBA [Nintendo - Game Boy Advance]
  YEAR : 2001
  CPU  : 32-bit ARM7TDMI @ 16.78 MHz
  DIR  : gba
  GAME : /dev_hdd0/ROMS/gba
```

### PLAYSTATION
```bash
/dev_hdd0/game/BLES80608/USRDIR/covers/
```
```bash
• PS2 [Sony PlayStation 2]
  YEAR : 2000
  CPU  : 128-bit "Emotion Engine" @ 294.9 MHz
  GAME : /dev_hdd0/PS2ISO

• PSP [Sony PlayStation Portable]
  YEAR : 2004
  CPU  : 32-bit MIPS R4000-based (1~333 MHz)
  GAME : /dev_hdd0/PSPISO

• PS3 [Sony PlayStation 3]
  YEAR : 2006
  CPU  : 64-bit Cell Broadband Engine @ 3.2 GHz
  GAME : /dev_hdd0/PS3ISO
```



# FILE TRANSFER
### PC
```bash
# Check IP
ip link

# Check IP Route
ip route
```

##### LAN
```bash
nmcli connection add type ethernet ifname enp0s25 con-name "PS3_LAN" ip4 10.1.1.1/24

nmcli connection up "PS3_LAN"
```

##### DELETE
```bash
nmcli connection delete "PS3_LAN"
```

### PS3
##### LAN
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

##### WIFI
```bash
IP Address     : 192.168.1.XXX
Subnet Mask    : 255.255.255.0
Default Router : 192.168.1.254  # ip route
Primary DNS    : 1.1.1.1        # DNS Cloudflare
Secondary DNS  : 8.8.8.8        # DNS Google
MTU            : Automatic
Proxy Server   : Do Not Use
UPnP           : Enable
```


### FILEZILLA
```bash
pacman -S filezilla
```
```bash
Edit > Settings > Transfers > Maximum simultaneous transfers: 1
```

##### LAN
```bash
Host     : 10.1.1.2
Username : XXX
Password : XXX
Port     : 21
Quickconnect
```

##### WIFI
```bash
Host     : 192.168.1.XXX
Username : XXX
Password : XXX
Port     : 21
Quickconnect
```



# LINUX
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


### FTP
```bash
pacman -S tree
```
```bash
mkdir -p /mnt/FTP
chown kerem: /mnt/FTP
```
```bash
rclone config create PS3_FTP ftp host 192.168.1.XXX user XXX pass XXX
```

##### TURN ON
```bash
rclone mount PS3_FTP: /mnt/FTP --vfs-cache-mode full &
```
```bash
tree -L 2 /mnt/FTP   # 2 levels deep
```

##### TURN OFF
```bash
fusermount -u /mnt/FTP
```


### SOUND
```bash
pactl load-module module-loopback latency_msec=50 \
  source_output_properties="'node.name=\"PS3_AUDIO\" media.name=\"PS3_AUDIO\" application.name=\"PS3_AUDIO\"'" \
  sink_input_properties="'node.name=\"PS3_AUDIO\" media.name=\"PS3_AUDIO\" application.name=\"PS3_AUDIO\"'"
```
```bash
# If pactl fails
pw-loopback -n "PS3_Audio" -l 50
```
```bash
alsamixer
```
```bash
# Monitor  : 20%
# Speaker  : 40%

Headphone  : 0%   (MM)
Speaker    : 0%   (MM)

Line       : 0%   (MM)
Line Boost : 0%
Line Out   : 70%

Capture    : 70%  # F5
```
```bash
alsactl store
```
```bash
Easy Effects > Input > input.PS3_Audio : Exclude

PulseAudio Volume Control > Recording > from : Built-in Audio Analog Stereo
PulseAudio Volume Control > Input Devices > Built-in Audio Analog Stereo : 25%
```
```bash
LXQt Settings > Session Settings
Autostart
Add
> Name    : PS3_AUDIO
> Command : pactl load-module module-loopback latency_msec=50 source_output_properties="'node.name=\"PS3_AUDIO\" media.name=\"PS3_AUDIO\" application.name=\"PS3_AUDIO\"'" sink_input_properties="'node.name=\"PS3_AUDIO\" media.name=\"PS3_AUDIO\" application.name=\"PS3_AUDIO\"'"
> "Wait"  : unchecked
```

##### RESET
```bash
pactl unload-module module-loopback
rm -rf ~/.config/alsa
alsactl init
```