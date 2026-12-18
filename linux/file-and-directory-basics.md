# Linux File & Directory Basics

## Navigation

| Command | Description |
|---------|-------------|
| `pwd` | Print the current directory |
| `ls` | List directory contents (hidden files **not** shown) |
| `ls -al` | Detailed list, **including hidden files** |
| `ll` | Shortcut (alias) for `ls -l` on many systems |
| `cd <dir>` | Change directory |
| `cd ..` | Go up to the parent directory |

Example: `cd /usr/bin` moves into the directory that holds most executable commands on Kali.

## Creating, copying, moving, deleting

| Command | Description |
|---------|-------------|
| `mkdir <dir>` | Create a directory |
| `touch <file>` | Create an empty file (or update its timestamp) |
| `cp <src> <dest>` | Copy a file (the destination can have a new name) |
| `cp -r <src> <dest>` | Copy a directory recursively |
| `mv <src> <dest>` | Move or rename a file |
| `rm <file>` | Delete a file |
| `rm -rf <dir>` | Delete a directory and everything inside it, without asking |

> ⚠️ `rm -rf` is permanent and there is no recycle bin. Double-check the path, and never run `rm -rf /` or `rm -rf *` carelessly.

## Reading files

| Command | Description |
|---------|-------------|
| `cat <file>` | Print the whole file to the terminal (does not list directories) |
| `more <file>` | View a file page by page |
| `less <file>` | Like `more`, but you can scroll up and down |

## Pipes and command chaining

| Operator | Description |
|----------|-------------|
| `\|` (pipe) | Send the output of one command into another |
| `\| grep <text>` | Filter output for lines containing `<text>` |
| `;` | Run commands one after another, regardless of result |
| `&&` | Run the second command **only if** the first succeeds |
| `&` | Run the command in the background |

Examples:

```bash
ls -al | grep ".conf"
mkdir test && cd test
dpkg -l | grep nginx
```
