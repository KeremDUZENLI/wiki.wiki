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
