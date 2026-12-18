# Linux Networking Commands

## Network interfaces

| Command | Description |
|---------|-------------|
| `ip addr show` | Show IP addresses and state of all network interfaces |
| `ip link set eth0 down` | Bring the interface down (disable it) |
| `ip link set eth0 up` | Bring the interface up (enable it) |
| `ethtool -S eth0` | Show packet statistics (sent/received) for an interface |

> The interface name may differ on your system (`eth0`, `ens33`, `wlan0`, ...). Check it with `ip addr show`.

## Network service

```bash
systemctl status networking      # show the network service status
sudo systemctl restart networking
```

> Some newer systems use **NetworkManager** instead. In that case use `systemctl status NetworkManager`.

## DNS settings

| Command | Description |
|---------|-------------|
| `cat /etc/resolv.conf` | Show the configured DNS servers |
| `sudo vi /etc/resolv.conf` | Edit the DNS configuration |

Example entry in `/etc/resolv.conf`:

```
nameserver 8.8.8.8
```

> On many systems this file is managed automatically (by NetworkManager or systemd-resolved), so manual changes may be overwritten.
