# IP
### IP Check
```bash
nmcli connection show
ip route | grep default
```

### Static IP
```bash
nmcli connection modify "Wired connection 1" connection.id "dell-server"
nmcli connection modify "dell-server" ipv4.addresses 172.22.204.241/24
nmcli connection modify "dell-server" ipv4.gateway 172.22.204.1
nmcli connection modify "dell-server" ipv4.dns "1.1.1.1 8.8.8.8"
nmcli connection modify "dell-server" ipv4.method manual
nmcli connection up "dell-server"
```



# SSH
### Activate
```bash
pacman -S openssh
systemctl enable --now sshd
```

### Copy
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub Kerem@172.22.204.241
```

### Connect
```bash
ssh Kerem@172.22.204.241
```



# TigerVNC
### Linux
```bash
pacman -S tigervnc

vncpasswd   # view-only password (n)
```

##### x0vncserver 
```bash
x0vncserver -display :0 -rfbauth ~/.config/tigervnc/passwd &
```

##### vncserver
```bash
nano /etc/tigervnc/vncserver.users
> :1=Kerem
```
```bash
mkdir -p ~/.vnc

nano ~/.vnc/config
> rfbauth=/home/Kerem/.config/tigervnc/passwd
```
```bash
systemctl daemon-reload
systemctl enable --now vncserver@:1.service
```
```bash
systemctl status vncserver@:1.service
```
```bash
systemctl restart vncserver@:1.service   # just for restart
rm -f /tmp/.X1-lock /tmp/.X11-unix/X1    # clean leftovers
vncserver -list                               # servers list
```


### PC
```bash
https://github.com/TigerVNC/tigervnc/releases
```

##### x0vncserver 
```bash
172.22.204.241:5900
```

##### vncserver
```bash
172.22.204.241:5901
```