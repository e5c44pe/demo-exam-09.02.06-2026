# demo-exam-09.02.06-2026
<img width="650" height="668" alt="image" src="https://github.com/user-attachments/assets/24c9b4d9-efb7-4248-983e-14cafaf97fe1" />

<img width="686" height="461" alt="image" src="https://github.com/user-attachments/assets/b44070e3-4c26-49d3-8272-17c6f80e5aae" />

<img width="1134" height="607" alt="image" src="https://github.com/user-attachments/assets/4d8daf20-a0a8-47b6-b3f3-257cac984683" />


Вот топология данного экзамена а далее :
Инструкция по выполнению демонстрационного экзамена 09.02.06 (2026 год)

ISP

задаётся имя хоста isp
```
hostnamectl set-hostname isp; exec bash
sed -i "s/HOSTNAME=.*/HOSTNAME=isp/g" /etc/sysconfig/network
```

HQ-RTR

задаётся имя хоста hq-rtr.au-team.irpo
```
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
sed -i "s/HOSTNAME=.*/HOSTNAME=hq-rtr.au-team.irpo/g" /etc/sysconfig/network
```
BR-RTR

задаётся имя хоста br-rtr.au-team.irpo
```
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
sed -i "s/HOSTNAME=.*/HOSTNAME=br-rtr.au-team.irpo/g" /etc/sysconfig/network
```
HQ-SRV

задаётся имя хоста hq-srv.au-team.irpo
```
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
sed -i "s/HOSTNAME=.*/HOSTNAME=hq-srv.au-team.irpo/g" /etc/sysconfig/network
```
BR-SRV

задаётся имя хоста hq-srv.au-team.irpo
```
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
sed -i "s/HOSTNAME=.*/HOSTNAME=br-srv.au-team.irpo/g" /etc/sysconfig/network
```
HQ-CLI

задаётся имя хоста hq-cli.au-team.irpo
```
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
sed -i "s/HOSTNAME=.*/HOSTNAME=hq-cli.au-team.irpo/g" /etc/sysconfig/network
```
ISP

настраиваются интерфейсы (enp7s1 по DHCP, 172.16.1.1/28, 172.16.2.1/28), включается ip_forward, ставится iptables и настраивается NAT для выхода офисов в интернет.
```
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
echo "BOOTPROTO=dhcp" >> /etc/net/ifaces/enp7s1/options
mkdir -p /etc/net/ifaces/enp7s2
mkdir -p /etc/net/ifaces/enp7s3
echo "TYPE=eth" > /etc/net/ifaces/enp7s2/options
echo "TYPE=eth" > /etc/net/ifaces/enp7s3/options
echo "172.16.1.1/28" > /etc/net/ifaces/enp7s2/ipv4address
echo "172.16.2.1/28" > /etc/net/ifaces/enp7s3/ipv4address
sed -i "s/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/g" /etc/net/sysctl.conf
systemctl restart network
```
!!!!!!!!!!!проверка!!!!!!!!!!!
```
ip -c -br -4 a
ping -c3 ya.ru
sysctl net.ipv4.ip_forward
```
!!!!!!!!!!!установка пакетов!!!!!!!!!!!
```
apt-get update && apt-get install -y iptables
```
```
iptables -t nat -F
iptables -t nat -A POSTROUTING -s 172.16.1.0/28 -o enp7s1 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 172.16.2.0/28 -o enp7s1 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl restart iptables.service
```
```
iptables -t nat -L -n -v
```
HQ-RTR

настраивается внешний интерфейс enp7s1 (172.16.1.2/28), шлюз и DNS, проверяется пинг в интернет (ya.ru).
```
mkdir -p /etc/net/ifaces/enp7s1
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
echo "172.16.1.2/28" > /etc/net/ifaces/enp7s1/ipv4address
echo "default via 172.16.1.1" > /etc/net/ifaces/enp7s1/ipv4route
echo "nameserver 77.88.8.8" > /etc/net/ifaces/enp7s1/resolv.conf
systemctl restart network
```
```
ip -c -br -4 a
ip -c r
cat /etc/resolv.conf
ping -c3 ya.ru
```
BR-RTR
```
mkdir -p /etc/net/ifaces/enp7s1
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
echo "172.16.2.2/28" > /etc/net/ifaces/enp7s1/ipv4address
echo "default via 172.16.2.1" > /etc/net/ifaces/enp7s1/ipv4route
echo "nameserver 77.88.8.8" > /etc/net/ifaces/enp7s1/resolv.conf
systemctl restart network
```
```
ip -c -br -4 a
ip -c r
cat /etc/resolv.conf
ping -c3 ya.ru
```
BR-RTR
```
mkdir -p /etc/net/ifaces/enp7s1 /etc/net/ifaces/enp7s2
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
echo "TYPE=eth" > /etc/net/ifaces/enp7s2/options
echo "192.168.0.1/28" > /etc/net/ifaces/enp7s2/ipv4address
systemctl restart network
```
HQ-SRV
```
mkdir -p /etc/net/ifaces/enp7s1 /etc/net/ifaces/enp7s1.100
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
cat <<EOF > /etc/net/ifaces/enp7s1.100/options
TYPE=vlan
HOST=enp7s1
VID=100
EOF
echo "192.168.100.2/27" > /etc/net/ifaces/enp7s1.100/ipv4address
echo "default via 192.168.100.1" > /etc/net/ifaces/enp7s1.100/ipv4route
echo "nameserver 77.88.8.8" > /etc/net/ifaces/enp7s1.100/resolv.conf
systemctl restart network
```
```
ip -c -br -4 a
ip -c r
cat /etc/resolv.conf
```
BR-SRV
```
mkdir -p /etc/net/ifaces/enp7s1
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
echo "192.168.0.2/28" > /etc/net/ifaces/enp7s1/ipv4address
echo "default via 192.168.0.1" > /etc/net/ifaces/enp7s1/ipv4route
echo "nameserver 77.88.8.8" > /etc/net/ifaces/enp7s1/resolv.conf
systemctl restart network
```
```
ip -c -br -4 a
ip -c r
cat /etc/resolv.conf
ping -c3 192.168.0.1
```
HQ-CLI
```
mkdir -p /etc/net/ifaces/enp7s1 /etc/net/ifaces/enp7s1.200
cat <<EOF > /etc/net/ifaces/enp7s1/options
TYPE=eth
BOOTPROTO=static
EOF
cat <<EOF > /etc/net/ifaces/enp7s1.200/options
TYPE=vlan
HOST=enp7s1
VID=200
BOOTPROTO=dhcp
EOF
systemctl restart network
```
```
ip -c -br a
```
---HQ-RTR---
```
apt-get update && apt-get install -y dhcp-server
```
```
sed -i "s/DHCPDARGS=/DHCPDARGS='enp7s2.200'/g" /etc/sysconfig/dhcpd
```
```
cat <<EOF > /etc/dhcp/dhcpd.conf
option domain-name "au-team.irpo";
option domain-name-servers 192.168.100.2;
default-lease-time 6000;
max-lease-time 72000;
authoritative;
subnet 192.168.200.0 netmask 255.255.255.0 {
  range 192.168.200.2 192.168.200.254;
  option routers 192.168.200.1;
}
EOF
```
```
systemctl enable --now dhcpd.service
```
```
mkdir -p /etc/net/ifaces/enp7s2 /etc/net/ifaces/enp7s2.100 /etc/net/ifaces/enp7s2.200
```
```
echo "TYPE=eth" > /etc/net/ifaces/enp7s2/options
```
```
cat <<EOF > /etc/net/ifaces/enp7s2.100/options
TYPE=vlan
HOST=enp7s2
VID=100
EOF
echo "192.168.100.1/27" > /etc/net/ifaces/enp7s2.100/ipv4address
```
```
cat <<EOF > /etc/net/ifaces/enp7s2.200/options
TYPE=vlan
HOST=enp7s2
VID=200
EOF
echo "192.168.200.1/24" > /etc/net/ifaces/enp7s2.200/ipv4address
```
```
systemctl restart network
```
!!!!!!!!!!!!проверка!!!!!!!!!!!!!
```
ip -c -br -4 a
```
HQ-CLI
```
systemctl restart network
ip -c -br -4 a
ip -c r
cat /etc/resolv.conf
```
HQ-RTR
```
sed -i "s/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/g" /etc/net/sysctl.conf
sysctl -p /etc/net/sysctl.conf
apt-get update && apt-get install -y iptables
iptables -t nat -A POSTROUTING -s 192.168.100.0/27 -o enp7s1 -j MASQUERADE
iptables -t nat -A POSTROUTING -s 192.168.200.0/24 -o enp7s1 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables.service
systemctl restart dhcpd
systemctl status dhcpd
```
!!!!должно написать ЗЕЛЕНЫМ ACTIVE(RUNNING)!!!!

HQ-CLI
```
systemctl restart network
ping -c3 192.168.100.2
ping -c3 77.88.8.8
```
HQ-SRV | BR-SRV
```
useradd sshuser -u 2026
passwd sshuser
```
```
usermod -aG wheel sshuser
echo "sshuser ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/sshuser
```
```
su - sshuser
id -u
sudo -i
exit
```
HQ-RTR | BR-RTR
```
apt-get update && apt-get install -y sudo
```
```
useradd net_admin
passwd net_admin
```
```
usermod -aG wheel net_admin
echo "net_admin ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/net_admin
```
```
su - net_admin
sudo -i
exit
```
 HQ-RTR
```
mkdir -p /etc/net/ifaces/enp7s2 /etc/net/ifaces/enp7s2.100 /etc/net/ifaces/enp7s2.200 /etc/net/ifaces/enp7s2.999
echo "TYPE=eth" > /etc/net/ifaces/enp7s2/options
```
```
cat <<EOF > /etc/net/ifaces/enp7s2.100/options
TYPE=vlan
HOST=enp7s2
VID=100
EOF
```
```
cat <<EOF > /etc/net/ifaces/enp7s2.200/options
TYPE=vlan
HOST=enp7s2
VID=200
EOF
```
```
cat <<EOF > /etc/net/ifaces/enp7s2.999/options
TYPE=vlan
HOST=enp7s2
VID=999
EOF
```
```
echo "192.168.100.1/27" > /etc/net/ifaces/enp7s2.100/ipv4address
echo "192.168.200.1/24" > /etc/net/ifaces/enp7s2.200/ipv4address
echo "192.168.99.1/29" > /etc/net/ifaces/enp7s2.999/ipv4address
```
```
systemctl restart network
```
```
ip -c -br -4 a
ip -c -d l
```
HQ-SRV
```
ip -c r
ping -c3 192.168.100.1
```
HQ-SRV
```
echo "Port 2026" >> /etc/openssh/sshd_config
echo "AllowUsers sshuser" >> /etc/openssh/sshd_config
echo "MaxAuthTries 2" >> /etc/openssh/sshd_config
echo "Banner /etc/openssh/banner" >> /etc/openssh/sshd_config
echo "Authorized access only" > /etc/openssh/banner
systemctl restart sshd.service
```
```
ssh user@127.0.0.1 -p 2026
```
```
ssh sshuser@127.0.0.1 -p 2026
```
 BR-SRV
```
echo "Port 2026" >> /etc/openssh/sshd_config
echo "AllowUsers sshuser" >> /etc/openssh/sshd_config
echo "MaxAuthTries 2" >> /etc/openssh/sshd_config
echo "Banner /etc/openssh/banner" >> /etc/openssh/sshd_config
echo "Authorized access only" > /etc/openssh/banner
systemctl restart sshd.service
```
```
ssh user@127.0.0.1 -p 2026
```
```
ssh sshuser@127.0.0.1 -p 2026
```
HQ-RTR
```
mkdir -p /etc/net/ifaces/gre1
cat <<EOF > /etc/net/ifaces/gre1/options
TYPE=iptun
TUNTYPE=gre
TUNLOCAL=172.16.1.2
TUNREMOTE=172.16.2.2
TUNOPTIONS='ttl 64'
HOST=enp7s1
EOF
echo "10.10.10.1/30" > /etc/net/ifaces/gre1/ipv4address
systemctl restart network
ip -c -br -4 a
```
BR-RTR
```
mkdir -p /etc/net/ifaces/gre1
cat <<EOF > /etc/net/ifaces/gre1/options
TYPE=iptun
TUNTYPE=gre
TUNLOCAL=172.16.2.2
TUNREMOTE=172.16.1.2
TUNOPTIONS='ttl 64'
HOST=enp7s1
EOF
echo "10.10.10.2/30" > /etc/net/ifaces/gre1/ipv4address
systemctl restart network
```
```
ip -c -br -4 a
ping -c3 10.10.10.1
```
HQ-RTR BR-RTR
```
apt-get update && apt-get install -y frr
sed -i "s/ospfd=no/ospfd=yes/g" /etc/frr/daemons
systemctl enable --now frr.service
```
HQ-RTR
```
vtysh
```
```
configure terminal
router ospf
passive-interface default
network 10.10.10.0/30 area 0
network 192.168.100.0/27 area 0
network 192.168.200.0/24 area 0
network 192.168.99.0/29 area 0
exit
interface gre1
no ip ospf passive
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
end
wr mem
exit
```
 BR-RTR
```
vtysh
```
```
configure terminal
router ospf
passive-interface default
network 10.10.10.0/30 area 0
network 192.168.0.0/28 area 0
exit
interface gre1
no ip ospf passive
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 P@ssw0rd
end
wr mem
```
```
show ip ospf neighbor
show ip route ospf
show ip ospf interface
exit
```
HQ-RTR
```
apt-get update && apt-get install -y dhcp-server
sed -i "s/DHCPDARGS=/DHCPDARGS='enp7s2.200'/g" /etc/sysconfig/dhcpd
```
```
cat <<EOF > /etc/dhcp/dhcpd.conf
option domain-name "au-team.irpo";
option domain-name-servers 192.168.100.2;
default-lease-time 6000;
max-lease-time 72000;
authoritative;
subnet 192.168.200.0 netmask 255.255.255.0 {
  range 192.168.200.2 192.168.200.254;
  option routers 192.168.200.1;
}
EOF
```
```
systemctl enable --now dhcpd.service
```
BR-RTR
```
sed -i "s/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/g" /etc/net/sysctl.conf
sysctl -p /etc/net/sysctl.conf
apt-get update && apt-get install -y iptables
iptables -t nat -A POSTROUTING -s 192.168.0.0/28 -o enp7s1 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables.service
```
HQ-SRV
```
cat <<EOF > /etc/dnsmasq.conf
no-hosts
server=77.88.8.8
cache-size=1000
all-servers
no-negcache
interface=*
host-record=hq-rtr.au-team.irpo,192.168.100.1
host-record=hq-rtr.au-team.irpo,192.168.200.1
host-record=hq-rtr.au-team.irpo,192.168.99.1
host-record=hq-srv.au-team.irpo,192.168.100.2
host-record=hq-cli.au-team.irpo,192.168.200.2
address=/br-rtr.au-team.irpo/192.168.0.1
address=/br-srv.au-team.irpo/192.168.0.2
address=/docker.au-team.irpo/172.16.1.1
address=/web.au-team.irpo/172.16.2.1
EOF
```
```
apt-get update && apt-get install -y dnsmasq
systemctl enable --now dnsmasq.service
```
```
systemctl status dnsmasq.service
ping -c3 br-srv.au-team.irpo
```
HQ-CLI
```
host hq-rtr.au-team.irpo
host hq-srv.au-team.irpo
host hq-cli.au-team.irpo
host br-rtr.au-team.irpo
host br-srv.au-team.irpo
host docker.au-team.irpo
host web.au-team.irpo
host 192.168.99.1
host 192.168.100.1
host 192.168.200.1
host 192.168.100.2
host 192.168.200.2
host ya.ru
```
ISP , HQ-RTR , BR-RTR , HQ-SRV , HQ-CLI , BR-SRV
```
apt-get update && apt-get install -y tzdata
```
```
timedatectl set-timezone Europe/Moscow
```
