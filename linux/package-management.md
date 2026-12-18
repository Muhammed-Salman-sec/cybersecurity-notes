# Linux Package Management (APT & dpkg)

Debian-based systems (Kali, Ubuntu) use **APT** (online) and **dpkg** (offline / low level).

## APT (installs from the internet)

| Command | Description |
|---------|-------------|
| `apt install <pkg>` | Install a package from the repositories |
| `apt search <keyword>` | Search for packages |
| `apt show <pkg>` | Show package details |
| `apt remove <pkg>` | Remove a package (keeps config files) |
| `apt purge <pkg>` | Remove a package **and** its config files |
| `apt list --upgradable` | List packages that can be upgraded |
| `apt install --only-upgrade <pkg>` | Upgrade only the specified package |
| `apt-cache depends <pkg>` | Show the dependencies a package needs |

## dpkg (works with local `.deb` files, no internet needed)

| Command | Description |
|---------|-------------|
| `dpkg -i <file.deb>` | Install a local `.deb` package |
| `dpkg -r <pkg>` | Remove a package |
| `dpkg -l` | List installed packages |
| `dpkg -l \| grep <name>` | Check whether a specific package is installed |

## Help pages

```bash
man <command>      # manual page for a command (press q to quit)
```

## Keeping the system up to date

```bash
sudo apt update          # refresh the package index
sudo apt upgrade         # upgrade installed packages
```

> `dpkg -i` does not resolve dependencies. If it fails because of missing dependencies, run `sudo apt -f install`.
