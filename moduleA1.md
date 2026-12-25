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

настраивается внешний интерфейс enp7s1 (172.16.2.2/28), шлюз и DNS, проверяется пинг в интернет (ya.ru).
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

настраивается второй интерфейс enp7s2 (192.168.0.1/28) для локальной сети филиала.
```
mkdir -p /etc/net/ifaces/enp7s1 /etc/net/ifaces/enp7s2
echo "TYPE=eth" > /etc/net/ifaces/enp7s1/options
echo "TYPE=eth" > /etc/net/ifaces/enp7s2/options
echo "192.168.0.1/28" > /etc/net/ifaces/enp7s2/ipv4address
systemctl restart network
```
HQ-SRV

создаётся интерфейс enp7s1.100 (VLAN 100, 192.168.100.2/27), задаётся шлюз и DNS.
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

задаётся статический IP 192.168.0.2/28 на enp7s1, шлюз и DNS, проверяется пинг до 192.168.0.1.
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

создаётся интерфейс enp7s1.200 (VLAN 200) на получение адреса по DHCP.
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
HQ-RTR

ставится и запускается dhcp-server для enp7s2.200, создаются enp7s2.100 (192.168.100.1/27) и enp7s2.200 (192.168.200.1/24).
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
```
systemctl restart dhcpd
```
```
systemctl status dhcpd
```
!!!!!!!!!!!!проверка!!!!!!!!!!!!!
```
ip -c -br -4 a
```
HQ-CLI

перезапускается сеть и проверяется получение IP-адреса, шлюза и DNS по DHCP.
```
systemctl restart network
ip -c -br -4 a
ip -c r
cat /etc/resolv.conf
```
HQ-RTR

включается ip_forward, ставится iptables, настраивается NAT для сетей HQ и перезапускается dhcpd.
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

перезапускается сеть, проверяется пинг до 192.168.100.2 (HQ-SRV) и 77.88.8.8 (интернет).
```
systemctl restart network
ping -c3 192.168.100.2
ping -c3 77.88.8.8
```
HQ-SRV | BR-SRV

создаётся пользователь sshuser (UID 2026) с паролем и беспарольным sudo.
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

ставится sudo, создаётся пользователь net_admin с паролем и беспарольным sudo.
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

к VLAN 100 и 200 добавляется третий интерфейс enp7s2.999 (VLAN 999, 192.168.99.1/29).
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

проверяется таблица маршрутизации (ip -c r) и пинг до шлюза 192.168.100.1.
```
ip -c r
ping -c3 192.168.100.1
```
HQ-SRV

настраивается SSH на порт 2026 (только для sshuser, 2 попытки входа, баннер), проверяется вход.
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

настраивается SSH на порт 2026 (только для sshuser, 2 попытки входа, баннер), проверяется вход.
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

создаётся GRE-туннель gre1 (10.10.10.1/30) в сторону BR-RTR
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

создаётся ответный GRE-туннель gre1 (10.10.10.2/30), проверяется пинг до 10.10.10.1.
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

ставится пакет frr, включается демон ospfd и запускается служба frr
```
apt-get update && apt-get install -y frr
sed -i "s/ospfd=no/ospfd=yes/g" /etc/frr/daemons
systemctl enable --now frr.service
```
HQ-RTR

в vtysh настраивается OSPF (area 0) для туннеля и всех трёх сетей HQ с MD5-аутентификацией.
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

в vtysh настраивается OSPF для туннеля и сети филиала 192.168.0.0/28 с MD5-аутентификацией, проверяется соседство и маршруты.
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

повторный блок установки и запуска dhcp-server (дубль пункта 14).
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

включается ip_forward, ставится iptables и настраивается NAT для выхода филиала 192.168.0.0/28 в интернет.
```
sed -i "s/net.ipv4.ip_forward = 0/net.ipv4.ip_forward = 1/g" /etc/net/sysctl.conf
sysctl -p /etc/net/sysctl.conf
apt-get update && apt-get install -y iptables
iptables -t nat -A POSTROUTING -s 192.168.0.0/28 -o enp7s1 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables
systemctl enable --now iptables.service
```
HQ-SRV

настраивается и запускается DNS-сервер dnsmasq для домена au-team.irpo, проверяется пинг до br-srv.au-team.irpo.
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

серией команд host проверяются прямые и обратные DNS-записи всех узлов и ya.ru.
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

ставится пакет tzdata и задаётся часовой пояс Europe/Moscow.
```
apt-get update && apt-get install -y tzdata
```
```
timedatectl set-timezone Europe/Moscow
```
```
timedatectl
```
<img width="736" height="736" alt="image" src="https://github.com/user-attachments/assets/34f0db6e-ab63-4630-837e-ca9de07662bc" />
