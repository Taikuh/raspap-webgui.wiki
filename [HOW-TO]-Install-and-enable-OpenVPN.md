# installers/common.sh -> install_openvpn()

```bash
sudo apt-get install -y openvpn

# enable openvpn-client service on boot
sudo systemctl enable openvpn-client@client

# enable openvpn-client daemon
# create openvpn control scripts
sudo mkdir -p /etc/raspap/openvpn
sudo cp installers/configauth.sh /etc/raspap/openvpn/configauth.sh
```