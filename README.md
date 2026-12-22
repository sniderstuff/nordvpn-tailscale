# nordvpn-tailscale

Download NordVPN CLI 

```bash
wget https://repo.nordvpn.com/deb/nordvpn/debian/pool/main/n/nordvpn-release/nordvpn-release_1.0.0_all.deb
```

Install the repo

```bash
sudo dpkg -i nordvpn-release_1.0.0_all.deb
sudo apt update
```

Install NordVPN without GUI

```bash
sudo apt install --no-install-recommends nordvpn
```
