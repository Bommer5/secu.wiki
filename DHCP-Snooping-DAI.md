SW-01(config)# ip dhcp snooping

SW-01(config)# no ip dhcp snooping information option

SW-01(config)# ip dhcp snooping vlan 1

SW-01(config)# interface G0/3

SW-01(config-if)# ip dhcp snooping trust

SW-01(config-if)# ip dhcp snooping limit rate 100