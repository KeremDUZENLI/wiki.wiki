##### Emoji Fonts
```bash
sudo pacman -Syu noto-fonts-emoji
fc-cache -fv
```

##### LXQt Config
```bash
picom --diagnostics
killall picom

nano /etc/xdg/picom.conf
```
backend = "xrender";

vsync = false;
fading = false;
blur-background = false;

shadow = false;
shadow-ignore-shaped = true;

opacity-rule = [];
frame-opacity = 1.0;
active-opacity = 1.0;
inactive-opacity = 1.0;

detect-client-opacity = false;
detect-rounded-corners = false;
```

picom &
```

##### LXQt Windows Tiling
```bash
sudo nano /etc/xdg/openbox/rc.xml



```