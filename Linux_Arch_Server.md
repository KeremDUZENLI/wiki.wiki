pacman -S openssh
systemctl enable --now sshd



nmcli connection show
ip route | grep default



nmcli connection modify "Wired connection 1" connection.id "dell-server"
nmcli connection modify "dell-server" ipv4.addresses 172.XX.XXX.XXX/XX
nmcli connection modify "dell-server" ipv4.gateway 172.XX.XXX.1
nmcli connection modify "dell-server" ipv4.dns "1.1.1.1 8.8.8.8"
nmcli connection modify "dell-server" ipv4.method manual
nmcli connection up "dell-server"



ssh-copy-id -i ~/.ssh/id_rsa.pub Kerem@172.22.204.241
ssh Kerem@172.22.204.241



pacman -S tigervnc
vncpasswd            # view-only password (n)



mkdir -p ~/.vnc

nano ~/.vnc/xstartup
> #!/bin/sh
> unset SESSION_MANAGER
> unset DBUS_SESSION_BUS_ADDRESS
> exec startlxqt



chmod +x ~/.vnc/xstartup

vncserver :1 -geometry 1680x1050 -depth 24