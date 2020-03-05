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