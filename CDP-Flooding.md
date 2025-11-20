sudo netplan apply

show processes cpu history


sh cdp neighbors


Charger le module pour gérer les VLANs
sudo modprobe 8021q

--- Configuration pour le VLAN Natif (IT / VLAN 1) ---
Le trafic natif n'est pas tagué, on met l'IP directement sur l'interface physique.
(Utilisez une IP libre du réseau IT, ex: .100)
sudo ip addr flush dev ens4
sudo ip addr add 10.1.1.100/24 dev ens4
sudo ip link set dev ens4 up

--- Configuration pour le VLAN Tagué (GUEST / VLAN 99) ---
On crée une interface virtuelle qui ajoute l'étiquette "99" sur les paquets.
sudo ip link add link ens4 name ens4.99 type vlan id 99
sudo ip addr add 10.1.99.100/24 dev ens4.99
sudo ip link set dev ens4.99 up

--- Ajout de la route par défaut ---
On dit à Linux de passer par le routeur du VLAN IT pour aller sur Internet
sudo ip route add default via 10.1.1.254