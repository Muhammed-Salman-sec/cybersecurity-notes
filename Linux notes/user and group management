# Linux User & Group Management

Commands for creating, modifying, and removing users and groups. Most of these require `root` or `sudo`.

## Users

| Command | Description |
|---------|-------------|
| `useradd <user>` | Create a new user |
| `passwd <user>` | Set or change a user's password |
| `id <user>` | Show a user's UID, GID, and group memberships |
| `usermod -L <user>` | Lock a user account |
| `usermod -U <user>` | Unlock a user account |
| `userdel <user>` | Delete a user |
| `userdel -r <user>` | Delete a user **and** their home directory and files |

## Groups

| Command | Description |
|---------|-------------|
| `groupadd <group>` | Create a new group |
| `usermod -aG <group> <user>` | **Append** a user to a group (keeps existing groups) |
| `usermod -G <group1>,<group2> <user>` | Set the user's supplementary groups (**replaces** the current list) |
| `gpasswd -d <user> <group>` | Remove a user from a group |

> ⚠️ Always use `-aG` (with `-a`) when adding a user to a group. Using `-G` alone removes the user from every other supplementary group.

## Granting sudo privileges

```bash
sudo visudo
```

Opens `/etc/sudoers` in a safe editor that checks the syntax before saving. Editing the file directly with `vi /etc/sudoers` is risky because a syntax error can lock you out of `sudo`.

Alternative: add the user to the `sudo` group (Debian/Kali):

```bash
sudo usermod -aG sudo <user>
```

## Example workflow

```bash
sudo useradd -m alice          # create user with a home directory
sudo passwd alice              # set password
sudo groupadd pentesters       # create group
sudo usermod -aG pentesters alice
id alice                       # verify
```
