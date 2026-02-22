# 1- 4.92 Sony PS3 Official Firmware (~197MiB)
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



# 2- Patch (7MiB)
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

##### Flash Memory [dump.bin] (16MiB)
```bash
System Manager > Flash Memory > Save Flash Memory Backup > /dev_usb000
```

##### Flash Memory Patch [nofsm_patch_492.bin] (7MiB)
```bash
System Manager > Flash Memory Patch > Load Patch via HTTP
System Manager > Flash Memory Patch > Apply loaded Patch
```

##### Reboot
```bash
Turn Off the System
``` 



# 3- 4.92.2 Evilnat Cobra 8.5 [PEX] (~200MiB)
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



# 4- Tools
### IRISMAN 4.91 (~24MiB)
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


### multiMAN 4.91 (~32MiB)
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


### webMAN 1.47.48n (~14MiB)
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

Game > webMAN Games > webMAN Setup > Update webMAN MOD > Addons 
> PSP_Minis_Launcher.pkg
> PSP_Remasters_Launcher.pkg 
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
        position: TOP_RIGHT # Available options TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT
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