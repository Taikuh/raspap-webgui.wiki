# Saving the config across reboots

https://github.com/raspberrypi/documentation/blob/aaf97e8c5c85e1aeb33bdd5e4119e6330a2e2f51/configuration/wireless/access-point-routed.md#enable-routing-and-ip-masquerading

## Install packages

```bash
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent
```

## Enable Routed AP and save config

```bash
# /etc/sysctl.d/routed-ap.conf
<<<
net.ipv4.ip_forward=1  # change takes place immediately
>>>

sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
# and whatever other iptables rules

# Save config to /etc/iptables; auto read on boot?
sudo netfilter-persistent save
```

## Disable Routed AP / Revert to Fresh config

```bash
# /etc/sysctl.d/routed-ap.conf
<<<
net.ipv4.ip_forward=0  # change takes place immediately
>>>

# TODO// subcommands and options to remove rules
#sudo iptables

# Save
sudo netfilter-persistent save
```

## Foolproof save config

Because `netfilter-persistent save` saves the current live iptables rules, it could be saving faulty rules that the user or other programs manually have written.  It could be prudent to write separate rule sets in config files and copy them into the `netfilter-persistent` save path.  However, this would reset any persistent rules that the user or other programs would manually want to save.

# Current method

## Run once during install

`common.sh` writes the following lines into `rc.local` before the `exit 0` line:

```bash
'echo 1 > \/proc\/sys\/net\/ipv4\/ip_forward #RASPAP'
'iptables -t nat -A POSTROUTING -j MASQUERADE #RASPAP'
'iptables -t nat -A POSTROUTING -s 192.168.50.0\/24 ! -d 192.168.50.0\/24 -j MASQUERADE #RASPAP'
```

`102.168.50.0`: the static IP of `uap0`

## OpenVPN config

index.php > $page = openvpn_conf > DisplayOpenVPNConfig() > $_POST = SaveOpenVPNSettings > SaveOpenVPNConfig() > `configauth.sh`

`configauth.sh` adds the following lines into `rc.local` if they aren't in already:

```bash
"iptables -t nat -A POSTROUTING -o tun0 -j MASQUERADE #RASPAP"
"iptables -A FORWARD -i tun0 -o $interface -m state --state RELATED,ESTABLISHED -j ACCEPT #RASPAP"
"iptables -A FORWARD -i wlan0 -o tun0 -j ACCEPT #RASPAP"
```

`$interface`: `wlan0`  
The third argument of `configauth.sh`, called by SaveOpenVPNConfig(), which is just RASPI_WIFI_CLIENT_INTERFACE, which defaults to `wlan0` as per config.php

## Editing and Removing

Besides the uninstall script, raspap doesn't seem to edit nor remove any of these rules once they are written to rc.local.