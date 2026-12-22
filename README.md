# nordvpn-tailscale

Download NordVPN CLI 

```bash
wget https://repo.nordvpn.com/deb/nordvpn/debian/pool/main/n/nordvpn-release/nordvpn-release_1.0.0_all.deb
```

Install

```bash
sudo dpkg -i nordvpn-release_1.0.0_all.deb
sudo apt update
sudo apt install nordvpn
```
Note: for NordVPN CLI only do ```sudo apt install --no-install-recommends nordvpn```

Allow Tailscale traffic 

```bash
nordvpn allowlist add subnet 100.64.0.0/10
nordvpn allowlist add subnet 192.200.0.0/24
nordvpn allowlist add port 41641 protocol UDP
nordvpn set lan-discovery enable
```
