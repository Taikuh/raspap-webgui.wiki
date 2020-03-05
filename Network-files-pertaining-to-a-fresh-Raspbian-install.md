`/etc/dhcpcd.conf`: for managing IP addresses  
`/etc/network/interfaces`: try not to edit this file, it's been deprecated  
`/etc/rc.local`: not network per se, but can add lines to execute on boot up

## These contain default network setup that shouldn't need to be touched

`/etc/systemd/network/`  
`/usr/lib/systemd/network/`

## These files do not exist on a fresh Raspbian install

They also do are not automatically made upon `apt install`

`/etc/dnsmasq.conf`: allows Pi to act as DHCP and assign IP  
`/etc/hostapd/hostapd.conf`: configure wireless AP (aka hotspot) for Pi, usually using interface wlan0