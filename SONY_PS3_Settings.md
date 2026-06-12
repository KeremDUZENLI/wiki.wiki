# Settings
### Game Settings
```bash
PSP Remaster - Screen Mode : Normal
PSP Remaster - 3D Display  : Off
PSP Remaster - Ad Hoc Mode : Off

PS - Upscaler              : Full Screen
PS - Smoothing             : On
```

### System Settings
```bash
Automatic Update     : Off
System Name          : CECH-2503B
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
Y Pb/Cb Pr/Cr Super-White (HDMI) : Off
Deep Color Output (HDMI)         : Off
```

### Network Settings
```bash
Internet Connection Settings > Custom > Wireless > Scan
Ip Address Setting > Manual

IP Address     : 192.168.1.XXX
Subnet Mask    : 255.255.255.0
Default Router : 192.168.1.254  # ip route
Primary DNS    : 62.210.38.117  # 1.1.1.1 (Cloudflare)
Secondary DNS  : 0.0.0.0        # 8.8.8.8 (Google)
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
Toggle XMB Waves          : Disable   # Themes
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