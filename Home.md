RT-1


en

conf t

hostname RT-1

ip domain name formation.lab

line console 0

 logging synchronous

 exit

int e0/1

 description WAN

 ip add dhcp

 ip nat outside

 no shut

 exit

int e0/0

 description LAN

 ip add 10.1.0.254 255.255.255.0

 ip nat inside

 duplex full

 speed 100

 no shut

 exit

ip access-list standard ACL_NAT

 permit 10.1.0.0 0.0.0.255

 exit

ip nat inside source list ACL_NAT interface e0/1 overload

ip dhcp pool POOL_LAN

 network 10.1.0.0 255.255.255.0

 dns-server 1.1.1.1

 default-router 10.1.0.254

 exit


end
wr




SW-1


en

conf t

hostname SW-1

ip domain name formation.lab

line console 0

 logging synchronous

 exit

no ip routing

int vlan 1

 ip address 10.1.0.241 255.255.255.0

 no shut

 exit

ip default-gateway 10.1.0.254

end

wr


ip dhcp excluded-address 10.1.0.1 10.1.0.50

ip dhcp excluded-address 10.1.0.100 10.1.0.254

ip dhcp pool POOL_FORMATION

network 10.1.0.0 255.255.255.0

default-router 10.1.0.254

dns-server 8.8.8.8

exit
end
wr

ip dhcp excluded-address 10.1.0.1 10.1.0.100

ip dhcp excluded-address 10.1.0.151 10.1.0.254

ip dhcp pool POOL_FORMATION

network 10.1.0.0 255.255.255.0

default-router 10.1.0.100

dns-server 8.8.8.8

exit
end
wr



sudo nano /etc/network/interfaces

auto eth0

iface eth0 inet static

    address 10.1.0.1

    netmask 255.255.255.0

    gateway 10.1.0.254

    up echo nameserver 1.1.1.1 > /etc/resolv.conf


sudo nano /etc/network/interfaces

auto eth0

iface eth0 inet static

    address 10.1.0.100

    netmask 255.255.255.0

    gateway 10.1.0.254

    up echo nameserver 1.1.1.1 > /etc/resolv.conf



si on veut une ip du dhcp on mets pas de config