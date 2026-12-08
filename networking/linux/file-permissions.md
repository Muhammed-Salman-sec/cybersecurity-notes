# Linux File Permissions

## What is it?
Linux controls who can read, modify or execute files using a permission system. Every file and directory has an owner, a group, and a set of permissions. Misconfigured permissions are one of the most common security weaknesses on Linux systems.

## How does it work?
Running `ls -l` shows permissions like this:

-rwxr-xr--  1 muhammed  devs  1024  script.sh

The permission string is split into three groups:
| Part  | Who            | Example |
|-------|----------------|---------|
| `rwx` | Owner (user)   | read, write, execute |
| `r-x` | Group          | read, execute |
| `r--` | Others         | read only |

- **r (read)** = 4, **w (write)** = 2, **x (execute)** = 1
- Permissions can be written as numbers: `rwxr-xr--` = **754**

## Basic commands
| Command | Description |
|---------|-------------|
| `ls -l` | Show file permissions |
| `chmod 644 file.txt` | Owner: read/write, others: read only |
| `chmod +x script.sh` | Make a file executable |
| `chown user:group file` | Change file owner and group |
| `sudo` | Run a command with root privileges |

## Special permissions
- **SUID:** A program runs with its owner's privileges instead of the user's. If a root-owned program has SUID and is misconfigured, it can be abused for **privilege escalation**.
- Find SUID files: `find / -perm -4000 2>/dev/null`

## What I learned
- Permissions are the first line of defense on a Linux system.
- `chmod 777` gives everyone full access and should almost never be used.
- Attackers often look for misconfigured permissions and SUID files to gain root access.

## How to defend
- Follow the **principle of least privilege**: give only the permissions that are needed.
- Protect sensitive files, e.g. `/etc/shadow` should only be readable by root.
- Regularly audit SUID files and remove unnecessary ones.
- Avoid running services as root.
