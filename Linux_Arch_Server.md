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


