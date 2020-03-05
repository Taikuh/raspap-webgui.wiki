Welcome to the raspap-webgui wiki!

# Network files pertaining to a fresh Raspbian install

/etc/dhcpcd.conf -- for managing IP addresses  
/etc/network/interfaces -- try not to edit this file, it's been deprecated  
/etc/rc.local -- not network per se, but can add lines to execute on boot up

## These contain default network setup that shouldn't need to be touched

/etc/systemd/network/  
/usr/lib/systemd/network/

## These files do not exist on a fresh Raspbian install

They also do are not automatically made upon `apt install`

/etc/dnsmasq.conf -- allows Pi to act as DHCP and assign IP  
/etc/hostapd/hostapd.conf -- configure wireless AP (aka hotspot) for Pi, usually using interface wlan0

# Bridged AP vs Fresh install (NOT HOW-TO)

According to Vincent and Epoch  
https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=260711#p1591260

## New software used

systemd-networkd -- set up bridge and adds eth0 (already installed but disabled on FRESH install)  
hostapd -- sets up the AP and adds wlan0 to bridge  

## Already-running software used

dhcpcd -- prevents eth0 and wlan0 from getting IP

## Added config files

/etc/systemd/network/bridge-br0.netdev  
/etc/systemd/network/bridge-br0.network  
/etc/systemd/network/br0-member-eth0.network  
/etc/hostapd/hostapd.conf

## Modified config files

/etc/dhcpcd.conf

# Software config paths and precedence

## `systemd-networkd`

### Paths

- `/usr/lib/systemd/network`: system network directory; /usr should be read-only
- `/run/systemd/network`: volatile runtime network directory
- `/etc/systemd/network`: local administration network directory

All files are collected from the above directories in that order. Files with identical filenames are replaced in that order; i.e., `/etc` has highest precedence.

Then the files are sorted and processed in lexical order.

### Disabling/masking configuration files

Mask or disable a config file entirely by placing a symlink with the same filename pointing to `/dev/null` in a directory with higher precedence.

```bash
ln -sf /dev/null "/etc/systemd/network/99-default.link"
```

### `*.d` drop-in directories

Given a file `bridge-br0.netdev`, you can have a `bridge-br0.netdev.d/` folder placed alongside it. These drop-in directories can have `*.conf` files that will be parsed after its parent file is parsed.

### On exit

On exit, existing devices and configs are left intact. So, they will still need to be manually disabled.

## dhcpcd

### Paths

`/etc/dhcpcd.conf`

`dhcpcd -f file` specifies a `.conf` file to use instead of the default `/etc/dhcpcd.conf`

## hostapd

## rc.local

## dnsmasq

## openvpn