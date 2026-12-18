# Linux Permissions & Ownership

## Permission types

| Symbol | Meaning |
|:------:|---------|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

## Who the permissions apply to

| Symbol | Meaning |
|:------:|---------|
| `u` | User (owner) |
| `g` | Group |
| `o` | Other (everyone else) |
| `a` | All (`u`, `g`, and `o`) |

## chmod (change permissions)

| Command | Description |
|---------|-------------|
| `chmod 000 <path>` | Remove all access for everyone |
| `chmod ugo+rwx <path>` | Give read, write, and execute to everyone (full permissions) |
| `chmod -R <mode> <dir>` | Apply the change **recursively** to a directory and its contents |

### Numeric (octal) values

| Number | Permission |
|:------:|------------|
| 4 | read |
| 2 | write |
| 1 | execute |

Add them up per group. Example: `chmod 754 file` → owner `7` (rwx), group `5` (r-x), others `4` (r--).

> ⚠️ Avoid `chmod 777` and `ugo+rwx` on real systems. Giving everyone full access is a common security misconfiguration. Also note that `root` can still access a file with `000` permissions.

## chown / chgrp (change ownership)

| Command | Description |
|---------|-------------|
| `chown <user> <file>` | Change the file's owner |
| `chown <user>:<group> <file>` | Change owner and group together |
| `chgrp <group> <file>` | Change the file's group |

## Reading `ls -l` output

```
-rwxr-xr-- 1 alice dev 4096 Dec 18 file.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └─ other: r--
 │ │  └──── group: r-x
 │ └─────── user:  rwx
 └───────── file type (- file, d directory)
```
