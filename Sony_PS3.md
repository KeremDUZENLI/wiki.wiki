# SONY PS3 CFW
### 1) 4.92 Sony PS3 Official Firmware (~197MB)
##### Download
```bash
http://dus01.ps3.update.playstation.net/update/ps3/image/us/2025_0305_c179ad173bbc08b55431d30947725a4b/PS3UPDAT.PUP
```

##### PC
```bash
USB (MBR)(FAT32)
PS3/UPDATE/PS3UPDAT.PUP
```

##### PS3
```bash
USB (Right Port)
Settings > System Update > Update via Storage Media
```


### 2) Patch
##### Date and Time Settings
```bash
Settings > Date and Time Settings > Set Automatically > On
Settings > Date and Time Settings > Date and Time > Set via Internet
```

##### System Settings
```bash
Settings > System Settings > Automatic Update > Off
Settings > System Settings > Display [What's New] > Off
```

##### Internet Browser
```bash
Internet Browser > Tools > Confirm Browser Close > Off
Internet Browser > Tools > Home Page > Use Blank Page
Internet Browser > Tools > Delete...
```

##### Internet
```bash
https://ps3toolset.com
```

##### Flash Memory [dump.bin] (16MB)
```bash
System Manager > Flash Memory > Save Flash Memory Backup > /dev_usb000
```

##### Flash Memory Patch [nofsm_patch_492.bin] (7MB)
```bash
System Manager > Flash Memory Patch > Load Patch via HTTP
System Manager > Flash Memory Patch > Apply loaded Patch
```

##### Reboot
```bash
Turn Off the System
``` 


### 3) 4.92.2 Evilnat Cobra 8.5 [PEX] (~200MB)
##### Download
```bash
https://www.psx-place.com/threads/4-92-2-evilnat-w-cobra-v8-5-cex-pex-d-pex.39743/
```

##### PC
```bash
USB (MBR)(FAT32)
PS3/UPDATE/PS3UPDAT.PUP
```

##### PS3
```bash
USB (Right Port)
Settings > System Update > Update via Storage Media
```

# TOOLS
### IRISMAN 4.91 (~24MB)
##### Download
```bash
https://store.brewology.com/ahomebrew.php?brewid=250
```

##### PC
```bash
USB (MBR)(FAT32)
/IRISMAN 4.91.pkg
```

##### PS3
```bash
USB (Right Port)
Game > Package Manager > Install Package Files > Standard > IRISMAN 4.91.pkg
```
```bash
Game > IRISMAN v4.91 > Start > Tools > File Manager  # manuel copy
Game > IRISMAN v4.91 > Game X > Copy Game > from[/dev_usb000/PS3ISO] to[/dev_hdd0/PS3ISO]
```

### multiMAN 4.91 (~32MB)
##### Download
```bash
https://store.brewology.com/multiman.php
```

##### PC
```bash
USB (MBR)(FAT32)
/multiMAN 4.91.pkg
```

##### PS3
```bash
USB (Right Port)
Game > Package Manager > Install Package Files > Standard > multiMAN 4.91.pkg
```
```bash
mmCM > Settings > Theme Audio > Disable
```

### webMAN 1.47.48n (~14MB)
##### Download
```bash
https://store.brewology.com/ahomebrew.php?brewid=310
```

##### PC
```bash
USB (MBR)(FAT32)
/webMAN 1.47.48n.pkg
```

##### PS3
```bash
USB (Right Port)
Game > Package Manager > Install Package Files > Standard > webMAN 1.47.48n.pkg
```
```bash
Game > webMAN Installer > L1 + X (Full)
```
```bash
Game > webMAN Games > webMAN Setup > PS3 webMAN [Setup]
--------------------------------------------------
Scan for content
> /dev_usb00x (uncheck)
--------------------------------------------------
> Enable dynamic fan control (68°C)
> PS2 Emulator (50%)
> CPU/RSX/FAN Chart
--------------------------------------------------
webman MOD Setup
> BEEP (uncheck)
> Disable startup notification of WebMAN on the XMB (check)
> Pwd: XXX
--------------------------------------------------
> Disable content scan on startup
> Disable multiMAN covers : ICON0.PNG
--------------------------------------------------
XMB/In-Game PAD SHORTCUTS
> GAME MENU : START / L2+R2 (uncheck)
--------------------------------------------------
```
```bash
Game > webMAN Games > webMAN Setup > Block PSN Servers
```

##### WEB
```bash
http://192.168.1.XXX/setup.ps3
```
```bash
# edit [/dev_hdd0/tmp/wm_res/VshFpsCounter.yaml]

version: 3
overlay:
    displayMode: XMB_GAME # Available options XMB_GAME, XMB, GAME 
    type:
      xmb:
        position: TOP_LEFT # Available options TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT
        showFPS: On
        showCpuInfo: On
        showGpuInfo: On
        showRamInfo: On
        showFanSpeed: On
        showFirmware: Off
        showAppName: Off
        showClockSpeeds: On
        temperatureType: CELSIUS # Available options BOTH, CELSIUS, FAHRENHEIT
        textSize: 12.0
        showPlayTime: Off

      game:
        position: TOP_LEFT # Available options TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT
        showFPS: On
        showCpuInfo: On
        showGpuInfo: On
        showRamInfo: On
        showFanSpeed: On
        showFirmware: Off
        showAppName: Off
        showClockSpeeds: On
        temperatureType: CELSIUS # Available options BOTH, CELSIUS, FAHRENHEIT
        textSize: 12.0
        showPlayTime: On

```
```bash
printf "/dev_hdd0/plugins/webftp_server.sprx\n/dev_hdd0/tmp/wm_res/VshFpsCounter.sprx\n" > boot_plugins.txt

move it to '/dev_hdd0/'
```

##### Shortcuts
```bash
SELECT + START   = System Info
SELECT + L3      = Refresh XML
L3 + R3          = FPS

L2 + R2 + CIRCLE = File Manager
R2 + TRIANGLE    = Disable Syscalls 
```


# SETTINGS
### Settings
##### System Settings
```bash
Automatic Update > Off
System Name > PS3_20xx
Display [What's New] > Off
Disc Auto-Start > Off
```

##### Theme Settings
```bash
Theme > Classic
Color > ...
Background > Classic
Font > Rounded
```

##### Date and Time Settings
```bash
Date and Time > Set via Internet
Set Automatically > On
Date Format > DD/MM/YYYY
Time Format > 12-Hour Clock
```

##### Network Settings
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

### Custom Firmware Tools
##### Basic Tools
```bash
xRegistry Tools
> PS3 Region: USA
> DVD Region: Region 1
> BD Region: Region A
> DVD TV System: NTSC

Fix CBOMB
```

##### Cobra Tools
```bash
Toggle Gameboot > Disable
Toggle Coldboot > Original
Toggle Coldboot Animation > Disable
Toggle XMB Waves > Enable   # Themes
```

##### PSN Tools
```bash
Toggle PSN Protection > Enable
```

##### Account Tools
```bash
# offline mode
Create accountID
Activate account

# online mode
Remove accountID
Disable account
```

##### Dump Tools
```bash
Clean Log File  # optional
Dump ERK        # hard drive password
```

##### CEX2DEX Tools
```bash
Show Information
> Firmware: 4.92 CEX
> IDPS: Original
> TargetID: CEX
> VSH: CEX
> XMB Host: CEX
> Debug Settings: CEX
```

##### Service Tools
```bash
Advanced Service Tools
> Toogle HDD Space  # %8 extra total space
```

##### Updates
```bash
Fixes 4.92 [v1.02]
PS1/PS2 EMU Updater Cobra [v1.0]
xai_plugin Updater [PEX/DPEX][v1.24]
```

##### Factory Reset
```bash
/dev_flash2/etc/xRegistry.sys  # delete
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

### IMAGE
```bash
pacman -S imagemagick
```
```bash
magick "XXX.jpg" -resize 300x300 -define jpeg:extent=90kb "XXX.jpg"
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
# TO ACTIVATE
nmcli connection add type ethernet ifname enp0s25 con-name "PS3_Direct" ip4 10.1.1.1/24

nmcli connection up "PS3_Direct"
```
```bash
# TO DELETE
nmcli connection delete "PS3_Direct"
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

### SOUND
```bash
pactl load-module module-loopback latency_msec=1
```
```bash
alsamixer
```
```bash
Line = 40%
Line Boost = 0%
Line Out = 100%
# Monitor = 100%
```
```bash
LXQt Settings > Session Settings
Autostart
Add
> Name: PS3 Audio
> Command: pactl load-module module-loopback latency_msec=1
> "Wait" unchecked
```
```bash
# Reset
pactl unload-module module-loopback
alsactl init
rm -rf ~/.config/alsa
```