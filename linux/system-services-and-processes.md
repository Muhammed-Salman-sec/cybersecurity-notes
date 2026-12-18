# Linux Services, Processes & System Info

## Services (systemd)

| Command | Description |
|---------|-------------|
| `systemctl status <service>` | Show the service's status and details |
| `systemctl start <service>` | Start a service |
| `systemctl stop <service>` | Stop a service |
| `systemctl restart <service>` | Restart a service |

Example with nginx:

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
```

## Processes

| Command | Description |
|---------|-------------|
| `ps aux` | List all running processes and their owners |
| `ps axjf` | Detailed process list shown as a parent/child tree |
| `pstree` | Show the process hierarchy as a tree |
| `top` | Live view of CPU and memory usage per process |
| `htop` | Interactive, easier-to-read alternative to `top` (install with `apt install htop`) |

## System resources

| Command | Description |
|---------|-------------|
| `free` | Show memory (RAM) usage (`free -h` for human-readable sizes) |
| `uptime` | Show how long the system has been running |

## Filtering processes

```bash
ps aux | grep ssh
```
