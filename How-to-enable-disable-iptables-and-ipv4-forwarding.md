https://github.com/raspberrypi/documentation/blob/aaf97e8c5c85e1aeb33bdd5e4119e6330a2e2f51/configuration/wireless/access-point-routed.md#enable-routing-and-ip-masquerading

```bash
# install needed packages
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent

# /etc/sysctl.d/routed-ap.conf
net.ipv4.ip_forward=1

sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
# and whatever other iptables rules

sudo netfilter-persistent save
# saves to /etc/iptables
```

Just remove the files or rename to disable. Then save. And reboot.