## System
##### Installed Packages
```bash
pacman -Q           # all packages
pacman -Qdt         # not using
pacman -Q | wc -l   # total number
```

##### Installed Packages (chronological)
```bash
grep '\[ALPM\] installed' /var/log/pacman.log \
  | awk '{ print $1, $2, $(NF-1) }' \
  | while read date time pkg; do
      if pacman -Qq "$pkg" &>/dev/null; then
        echo "$date $time   $pkg"
      fi
    done
```

##### Remove Packages
```bash
sudo pacman -Rns lxqt lxqt-session breeze-icons
pacman -Qs lxqt
```

```bash
sudo systemctl disable sddm
sudo pacman -Rns sddm
pacman -Qs sddm
```

```bash
rm -rf ~/yay
```

## Fonts
##### Emoji Fonts
```bash
sudo pacman -Syu noto-fonts-emoji
fc-cache -fv
```

## Functionality
##### Touchpad Scroll Speed
sudo nano /etc/X11/xorg.conf.d/touchpad.conf
```
Section "InputClass"
  Identifier "slow touchpad scrolling"
  MatchIsTouchpad "on"
  MatchDevicePath "/dev/input/event*"
  Driver "libinput"
  Option "ScrollPixelDistance" "50"
EndSection
```

##### Numlock On Always
sudo pacman -S numlockx

sudo nano /etc/sddm.conf
```
[General]
Numlock=on
```

## Screen Brightness
##### External Monitors
```bash
sudo pacman -S ddcutil
sudo ddcutil detect
sudo ddcutil --bus=<bus-number> setvcp 10 50
```

##### Internal Monitors
```bash
sudo pacman -S brightnessctl
brightnessctl --list
brightnessctl -d <device-name> set 50%
```

##### Software Based Method
```bash
xrandr --listmonitors
xrandr --output HDMI-0 --brightness 1.0
xrandr --output VGA-0 --brightness 1.0
```

## Shortcuts
Preferences > LXQt Settings > Shortcut Keys

##### Meta + F
```
> Shortcut:    Meta + F
> Description: File Manager
> Command:     pcmanfm-qt
```

##### Meta + L
```
sudo pacman -S i3lock
```
```
> Shortcut:    windows + l
> Description: Lock Screen
> Command:     i3lock --color=000000
```

##### Meta + S
```
> Shortcut:    Meta + S
> Description: Launcher
> Command:     lxqt-runner
```

##### Meta + V
```
sudo pacman -S copyq

Preferences > LXQt Settings > Session Settings > Autostart
> Name: CopyQ
> Command: copyq
```
```
> Shortcut:    Meta + V
> Description: CopyQ
> Command:     copyq toggle
```

##### Shift + Meta + S
```
> Shortcut:    Shift + Meta + S
> Description: Screenshot
> Command:     screengrab --region
```

## LXQT
##### SDDM
sudo nano /usr/share/sddm/scripts/Xsetup
```bash
#!/bin/sh
# Xsetup - run as root before the login dialog appears
setxkbmap tr
```

##### Scaling
sudo nano ~/.Xresources
```bash
Xft.dpi: 144
```
xrdb -merge ~/.Xresources

##### Visualisation
picom --diagnostics
killall picom

sudo nano /etc/xdg/picom.conf
```bash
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

##### Windows Tiling
sudo nano /etc/xdg/openbox/rc.xml
```bash
<keyboard>
  <!-- Define the key to quit chain mode -->
  <chainQuitKey>Escape</chainQuitKey>

  <!-- Half-screen tiling: Win + KP_4 / KP_6 / KP_8 / KP_2 -->
  <keybind key="W-KP_4">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>0</x><y>0</y><width>50%</width><height>100%</height>
    </action>
  </keybind>

  <keybind key="W-KP_6">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>50%</x><y>0</y><width>50%</width><height>100%</height>
    </action>
  </keybind>

  <keybind key="W-KP_8">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>0</x><y>0</y><width>100%</width><height>50%</height>
    </action>
  </keybind>

  <keybind key="W-KP_2">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>0</x><y>50%</y><width>100%</width><height>50%</height>
    </action>
  </keybind>

  <!-- Quarter-screen tiling: Win + KP_7 / KP_9 / KP_1 / KP_3 -->
  <keybind key="W-KP_7">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>0</x><y>0</y><width>50%</width><height>50%</height>
    </action>
  </keybind>

  <keybind key="W-KP_9">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>50%</x><y>0</y><width>50%</width><height>50%</height>
    </action>
  </keybind>

  <keybind key="W-KP_1">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>0</x><y>50%</y><width>50%</width><height>50%</height>
    </action>
  </keybind>

  <keybind key="W-KP_3">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>50%</x><y>50%</y><width>50%</width><height>50%</height>
    </action>
  </keybind>

  <!-- Centered window: Win + KP_5 -->
  <keybind key="W-KP_5">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>20%</x><y>20%</y><width>60%</width><height>60%</height>
    </action>
  </keybind>

  <!-- Fullscreen window: Win + KP_0 -->
  <keybind key="W-KP_0">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>0</x><y>0</y><width>100%</width><height>100%</height>
    </action>
  </keybind>

</keyboard>
```
openbox --reconfigure