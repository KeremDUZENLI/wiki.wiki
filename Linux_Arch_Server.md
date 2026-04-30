pacman -S openssh
systemctl enable --now sshd



nmcli connection show
ip route | grep default



nmcli connection modify "Wired connection 1" connection.id "dell-server"
nmcli connection modify "dell-server" ipv4.addresses 172.22.204.241/24
nmcli connection modify "dell-server" ipv4.gateway 172.22.204.1
nmcli connection modify "dell-server" ipv4.dns "1.1.1.1 8.8.8.8"
nmcli connection modify "dell-server" ipv4.method manual
nmcli connection up "dell-server"



ssh-copy-id -i ~/.ssh/id_rsa.pub Kerem@172.22.204.241
ssh Kerem@172.22.204.241



https://github.com/TigerVNC/tigervnc/releases



pacman -S tigervnc

vncpasswd            # view-only password (n)

x0vncserver -display :0 -rfbauth ~/.config/tigervnc/passwd &




sudo nano /etc/tigervnc/vncserver.users
:1=Kerem


mkdir -p ~/.vnc

nano ~/.vnc/config
session=lxqt
geometry=1680x1050
rfbauth=/home/Kerem/.config/tigervnc/passwd


sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@:1.service

sudo systemctl restart vncserver@:1.service     # just for restart
systemctl status vncserver@:1.service


sudo rm -f /tmp/.X1-lock /tmp/.X11-unix/X1


vncserver -list