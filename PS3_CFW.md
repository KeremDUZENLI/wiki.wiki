# SSD Replace
### 4.92 Sony Official
```bash
http://dus01.ps3.update.playstation.net/update/ps3/image/us/2025_0305_c179ad173bbc08b55431d30947725a4b/PS3UPDAT.PUP
```
```bash
USB (FAT32)
PS3/UPDATE/PS3UPDAT.PUP
```
```bash
USB Plug (Right)
Settings > System Update > Update via Storage Media
```

### ps3exploit
```bash
1. Internet Browser > Tools > Delete...
2. ps3toolset.com > System Manager
```


# Linux
### Sound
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
