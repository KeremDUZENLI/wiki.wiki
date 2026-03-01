# Functionality
### Emoji Fonts
```bash
pacman -Syu noto-fonts-emoji
```
```bash
fc-cache -fv
```

### Audio Effects
```bash
pacman -S easyeffects lsp-plugins-lv2 jalv
```
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/JackHack96/PulseEffects-Presets/master/install.sh)"
```
```bash
Easy Effects > Preferences > Launch Service at System Startup
```

### Bluetooth
```bash
pacman -S bluez bluez-utils blueman
```
```bash
sudo systemctl enable bluetooth.service
```
```bash
systemctl status bluetooth.service
```

### Numlock On Always
```bash
pacman -S numlockx
```

##### SDDM
```bash
nano /etc/sddm.conf
> [General]
> Numlock=on
```

##### LightDM
```bash
nano /etc/lightdm/lightdm.conf
> [Seat:*]
> greeter-setup-script=/usr/bin/numlockx on
```

### Touchpad
##### Scroll Speed
```bash
nano /etc/X11/xorg.conf.d/touchpad.conf
```
```bash
Section "InputClass"
  Identifier "slow touchpad scrolling"
  MatchIsTouchpad "on"
  MatchDevicePath "/dev/input/event*"
  Driver "libinput"
  Option "ScrollPixelDistance" "50"
EndSection
```

##### Gestures
```bash
xinput list
```
```bash
gpasswd -a $USER input   # Adds current user to input group
newgrp input             # Activates the group
groups $USER             # Verify
```
```bash
pacman -S xdotool wmctrl touchegg
systemctl enable touchegg.service --now
```

###### Touche Method
```bash
yay -S touche
```
```bash
Touche > Pinch > 2 fingers
> xdotool key ctrl+KP_Subtract  (repeat)
> xdotool key ctrl+KP_Add       (repeat)
```

###### Manuel Method
```bash
nano ~/.config/touchegg/touchegg.conf
```
```bash
<touchégg>
  <application>

    <gesture type="PINCH" fingers="2" direction="IN">
      <action type="RUN_COMMAND">
        <command>xdotool key ctrl+KP_Subtract</command>
        <repeat>true</repeat>
        <animation>NONE</animation>
        <decreaseCommand></decreaseCommand>
      </action>
    </gesture>

    <gesture type="PINCH" fingers="2" direction="OUT">
      <action type="RUN_COMMAND">
        <command>xdotool key ctrl+KP_Add</command>
        <repeat>true</repeat>
        <animation>NONE</animation>
        <decreaseCommand></decreaseCommand>
      </action>
    </gesture>

  </application>
</touchégg>
```

### Screen Brightness
##### Internal Monitors
```bash
pacman -S brightnessctl
brightnessctl --list
brightnessctl -d <device-name> set 50%
```

##### External Monitors
```bash
pacman -S ddcutil
ddcutil detect
ddcutil --bus=<bus-number> setvcp 10 50
```

##### Software-Based Method
```bash
xrandr --listmonitors
xrandr --output HDMI-0 --brightness 1.0
xrandr --output VGA-0 --brightness 1.0
```

### Monitor Setup
```bash
pacman -S arandr
```
```bash
ARandR > Layout > Save As > Monitor_Setup.sh
```
```bash
chmod +x ~/.screenlayout/Monitor_Setup.sh
```
```bash
rm ~/.config/lxqt/lxqt-config-monitor.conf
```
```bash
Preferences > LXQt Settings > Session Settings > Autostart
> Name    : Monitor_Setup
> Command : /home/kerem/.screenlayout/Monitor_Setup.sh
> "Wait"  : unchecked

! LXQt Autostart > Monitor Settings : Off
```

##### Lock Screen (lightdm)
```bash
sudo cp ~/.screenlayout/Monitor_Setup.sh /usr/bin/Monitor_Setup
```
```bash
sudo chmod +x /usr/bin/Monitor_Setup
```
```bash
nano /etc/lightdm/lightdm.conf
> [Seat:*]
> display-setup-script=/usr/bin/Monitor_Setup
```

##### LXQt (Fancy Application Menu)
```bash
nano ~/.config/lxqt/panel.conf
> [fancymenu]
# copy

> [fancymenu2]
type=fancymenu
alignment=Left
# paste
```



# Shortcuts
Preferences > LXQt Settings > Shortcut Keys

### Meta + F
```bash
> Shortcut    : Meta + F
> Description : File Manager
> Command     : pcmanfm-qt
```

### Meta + L
```bash
pacman -S i3lock
```
```bash
> Shortcut    : windows + l
> Description : Lock Screen
> Command     : i3lock --color=000000
```

### Meta + S
```bash
> Shortcut    : Meta + S
> Description : Launcher
> Command     : lxqt-runner
```

### Meta + V
```bash
pacman -S copyq
```
```bash
Preferences > LXQt Settings > Session Settings > Autostart
> Name    : CopyQ
> Command : copyq
> "Wait"  : checked
```
```bash
> Shortcut    : Meta + V
> Description : CopyQ
> Command     : copyq toggle
```

### Shift + Meta + S
```bash
> Shortcut    : Shift + Meta + S
> Description : Screenshot
> Command     : screengrab --region
```

# LXQT
### SDDM
```bash
nano /usr/share/sddm/scripts/Xsetup
```
```bash
#!/bin/sh
# Xsetup - run as root before the login dialog appears
setxkbmap tr
```

### Scaling
```bash
nano ~/.Xresources
```
```bash
Xft.dpi: 144
```
```bash
xrdb -merge ~/.Xresources
```

### Visualisation
```bash
picom --diagnostics
killall picom
```
```bash
nano /etc/xdg/picom.conf
```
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
```bash
picom &
```

### Windows Tiling
```bash
nano /etc/xdg/openbox/rc.xml   # system-wide
nano ~/.config/openbox/rc.xml  # current-user (dominant)
```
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

  <!-- Centered window: Win + KP_Delete -->
  <keybind key="W-KP_Delete">
    <action name="UnmaximizeFull"/>
    <action name="Raise"/>
    <action name="MoveResizeTo">
      <x>10%</x><y>10%</y><width>80%</width><height>80%</height>
    </action>
  </keybind>

</keyboard>
```
```bash
openbox --reconfigure
```

### Disable Desktop Scrolling
```bash
pacman -S wmctrl

wmctrl -n 1
```
```bash
nano /etc/xdg/openbox/rc.xml   # system-wide
nano ~/.config/openbox/rc.xml  # current-user (dominant)
```
```bash
<desktops>
  <number>1</number>
  <firstdesk>1</firstdesk>
  <names></names>
  <popupTime>0</popupTime>
</desktops>

<mouse>
  <screenEdgeWarpTime>0</screenEdgeWarpTime>

  <!--
  <context name="Desktop">
    <mousebind button="Up" action="Click">
      <action name="GoToDesktop"><to>previous</to></action>
    </mousebind>
    <mousebind button="Down" action="Click">
      <action name="GoToDesktop"><to>next</to></action>
    </mousebind>
  </context>
  -->
</mouse>

<screen>
  <desktopChangeLoop>no</desktopChangeLoop>
</screen>
</openbox_config>
```
```bash
openbox --reconfigure
```