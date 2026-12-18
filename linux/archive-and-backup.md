# Linux Archiving & Compression

## tar (archive)

| Command | Description |
|---------|-------------|
| `tar -cvf archive.tar <files/dir>` | **C**reate an archive (`v` = verbose, `f` = file name) |
| `tar -tvf archive.tar` | List the contents of an archive |
| `tar -xvf archive.tar` | E**x**tract an archive |
| `tar -czvf archive.tar.gz <dir>` | Create a gzip-compressed archive |
| `tar -xzvf archive.tar.gz` | Extract a gzip-compressed archive |

## gzip / gunzip (compression)

| Command | Description |
|---------|-------------|
| `gzip <file>` | Compress a file (creates `<file>.gz`) |
| `gunzip <file>.gz` | Decompress a `.gz` file |

> `tar` only bundles files together; it does not compress by itself. Adding `-z` makes it compress with gzip.

## Example: backup a directory

```bash
tar -czvf backup.tar.gz /home/user/projects
```
