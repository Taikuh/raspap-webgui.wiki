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