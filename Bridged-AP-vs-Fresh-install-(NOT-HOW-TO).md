According to Vincent and Epoch  
https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=260711#p1591260

## New software used

`systemd-networkd`: set up bridge and adds eth0 (already installed but disabled on FRESH install)  
`hostapd`: sets up the AP and adds wlan0 to bridge  

## Already-running software used

`dhcpcd`: prevents eth0 and wlan0 from getting IP

## Added config files

`/etc/systemd/network/bridge-br0.netdev`  
`/etc/systemd/network/bridge-br0.network`  
`/etc/systemd/network/br0-member-eth0.network`  
`/etc/hostapd/hostapd.conf`

## Modified config files

`/etc/dhcpcd.conf`
