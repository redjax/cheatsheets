---
description: "Pass is the standard UNIX password manager. Each password lives inside of a GPG-encrypted file whose filename is the title of the website or resource that requires the password. It can be used as a local password manager/secrets vault, and integrates well with scripts and programs that need to load secrets."
last_updated: "2026-12-05"
tags: ["app", "security", "secrets"]
---

## Table of Contents <!-- omit in toc -->

- [About](#about)
- [Usage](#usage)
- [Examples](#examples)
  - [Initialize a store](#initialize-a-store)
  - [Add and generate passwords](#add-and-generate-passwords)
  - [Copy a password to the clipboard](#copy-a-password-to-the-clipboard)
  - [Sync with a git remote](#sync-with-a-git-remote)
  - [Search inside passwords](#search-inside-passwords)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

## About

`pass` is a simple password manager that stores each password in a GPG-encrypted file inside a directory tree at `~/.password-store`. If the store is a git repository, every change is committed automatically.

## Usage

General syntax:

```shell
pass [COMMAND] [OPTIONS] [ARGS]
```

| Command                          | Description                                                       |
| -------------------------------- | ----------------------------------------------------------------- |
| `pass init [gpg-id]`             | Create a store encrypted for a GPG key                            |
| `pass init -p [folder] [gpg-id]` | Use a different GPG key for a sub-folder                          |
| `pass`                           | List all passwords (same as `pass ls`)                            |
| `pass ls [folder]`               | List passwords in a folder                                        |
| `pass [name]`                    | Show a password (same as `pass show [name]`)                      |
| `pass show -c [name]`            | Copy the first line to the clipboard (clears after 45 s)          |
| `pass show -c[N] [name]`         | Copy line number N to the clipboard                               |
| `pass show -q [name]`            | Show as a QR code                                                 |
| `pass find [text]`               | Find entries by name (alias `search`)                             |
| `pass grep [text]`               | Search inside decrypted passwords (options go to `grep`)          |
| `pass insert [name]`             | Add a password (prompts twice, no echo)                           |
| `pass insert -m [name]`          | Add a multiline entry (finish with Ctrl+D)                        |
| `pass insert -e [name]`          | Add a password with echo on                                       |
| `pass edit [name]`               | Edit an entry in `$EDITOR`                                        |
| `pass generate [name] [length]`  | Generate a random password                                        |
| `pass generate -n [name] [len]`  | Generate without symbols                                          |
| `pass generate -c [name] [len]`  | Generate and copy to the clipboard                                |
| `pass generate -i [name] [len]`  | Replace only the first line of an existing entry                  |
| `pass mv [old] [new]`            | Rename or move an entry (alias `rename`)                          |
| `pass cp [old] [new]`            | Copy an entry (alias `copy`)                                      |
| `pass rm [name]`                 | Remove an entry (aliases `remove`, `delete`)                      |
| `pass rm -r [folder]`            | Remove a folder recursively                                       |
| `pass rm -f [name]`              | Remove without prompting                                          |
| `pass git [args]`                | Run git inside the store (`pass git init` also does first commit) |
| `pass help` / `pass version`     | Usage and version info                                            |

Useful environment variables: `PASSWORD_STORE_DIR` (store location), `PASSWORD_STORE_CLIP_TIME` (clipboard timeout), `PASSWORD_STORE_GENERATED_LENGTH` (default length), `PASSWORD_STORE_ENABLE_EXTENSIONS` (set to `true` to enable extensions).

## Examples

### Initialize a store

```shell
pass init you@example.com
```

### Add and generate passwords

```shell
pass insert Email/example.com
pass generate -n Email/example.com 24
```

### Copy a password to the clipboard

```shell
pass show -c Email/example.com
```

### Sync with a git remote

```shell
pass git init
pass git remote add origin git@example.com:pass-store.git
pass git push -u --all
```

### Search inside passwords

```shell
pass grep -i "api key"
```

## Troubleshooting

- **`pass init` has not been run:** Run `pass init [gpg-id]` first. No other command works until you do.
- **GPG prompts for a passphrase every time:** Use `gpg-agent`, which `pass` recommends for batch decryption.
- **Clipboard copy fails:** Install `xclip` (X11) or `wl-clipboard` (Wayland).
- **`ls` or `find` fails:** Both rely on the `tree` program, so install it.
- **Wrong key after changing recipients:** Re-run `pass init` with the new ID. Existing files are re-encrypted.
- **Git push fails on the first try:** Set the upstream once with `pass git push -u --all`.

## Links

- [pass man page and project page](https://git.zx2c4.com/password-store/about/)
