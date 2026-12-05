---
description: "Pass is the standard UNIX password manager. Each password lives inside of a GPG-encrypted file whose filename is the title of the website or resource that requires the password. It can be used as a local password manager/secrets vault, and integrates well with scripts and programs that need to load secrets."
last_updated: "2026-12-05"
tags: ["app", "security", "secrets"]
---

## Table of Contents <!-- omit in toc -->

- [About](#about)
- [Usage](#usage)
  - [Environment variables](#environment-variables)
  - [Files](#files)
- [Examples](#examples)
  - [Initialize a store](#initialize-a-store)
  - [Add and generate passwords](#add-and-generate-passwords)
  - [Copy a password to the clipboard](#copy-a-password-to-the-clipboard)
  - [Use multiple GPG keys](#use-multiple-gpg-keys)
  - [Sync with a git remote](#sync-with-a-git-remote)
  - [Search inside passwords](#search-inside-passwords)
  - [Use secrets in scripts](#use-secrets-in-scripts)
  - [Use a different store location](#use-a-different-store-location)
  - [Use extensions](#use-extensions)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

## About

`pass` is a simple password manager that stores each password in a GPG-encrypted file inside a directory tree at `~/.password-store`. If the store is a git repository, every change is committed automatically. Sub-folders can be separate nested git repositories, and `pass` uses the innermost one.

## Usage

General syntax:

```shell
pass [COMMAND] [OPTIONS] [ARGS]
```

| Command                                              | Description                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------------- |
| `pass init [gpg-id...]`                              | Create a store encrypted for one or more GPG keys                 |
| `pass init -p [folder] [gpg-id]`                     | Use a different GPG key for a sub-folder                          |
| `pass init -p [folder] ""`                           | Remove the folder's own `.gpg-id` so it uses the parent key       |
| `pass`                                               | List all passwords (same as `pass ls`)                            |
| `pass ls [folder]`                                   | List passwords in a folder (alias `list`)                         |
| `pass [name]`                                        | Show a password (same as `pass show [name]`)                      |
| `pass show -c [name]`                                | Copy the first line to the clipboard (clears after 45 s)          |
| `pass show -c[N] [name]`                             | Copy line number N to the clipboard                               |
| `pass show -q [name]`                                | Show as a QR code                                                 |
| `pass show -q[N] [name]`                             | Show line number N as a QR code                                   |
| `pass find [text]`                                   | Find entries by name (alias `search`)                             |
| `pass grep [options] [text]`                         | Search inside decrypted passwords (options go to `grep`)          |
| `pass insert [name]`                                 | Add a password (prompts twice, no echo; alias `add`)              |
| `pass insert -m [name]`                              | Add a multiline entry (finish with Ctrl+D)                        |
| `pass insert -e [name]`                              | Add a password with echo on                                       |
| `pass insert -f [name]`                              | Overwrite an existing entry without prompting                     |
| `pass edit [name]`                                   | Edit an entry in `$EDITOR` (falls back to `vi`)                   |
| `pass generate [name] [length]`                      | Generate a random password                                        |
| `pass generate -n [name] [len]`                      | Generate without symbols                                          |
| `pass generate -c [name] [len]`                      | Generate and copy to the clipboard                                |
| `pass generate -q [name] [len]`                      | Generate and show as a QR code                                    |
| `pass generate -i [name] [len]`                      | Replace only the first line of an existing entry                  |
| `pass generate -f [name] [len]`                      | Overwrite an existing entry without prompting                     |
| `pass mv [old] [new]`                                | Rename or move an entry (alias `rename`; `-f` overwrites)         |
| `pass cp [old] [new]`                                | Copy an entry (alias `copy`; `-f` overwrites)                     |
| `pass rm [name]`                                     | Remove an entry (aliases `remove`, `delete`)                      |
| `pass rm -r [folder]`                                | Remove a folder recursively                                       |
| `pass rm -f [name]`                                  | Remove without prompting                                          |
| `pass git [args]`                                    | Run git inside the store (`pass git init` also does first commit) |
| `pass git config --bool --add pass.signcommits true` | Sign every commit made by `pass`                                  |
| `pass help` / `pass version`                         | Usage and version info                                            |

A trailing `/` on the destination of `mv` or `cp` always means a directory. Moved or copied entries are re-encrypted for the keys of their new location.

### Environment variables

| Variable                                  | Purpose                                                            |
| ----------------------------------------- | ------------------------------------------------------------------ |
| `PASSWORD_STORE_DIR`                      | Store location (default `~/.password-store`)                       |
| `PASSWORD_STORE_KEY`                      | Override the GPG key(s) set by `init` (space-separated)            |
| `PASSWORD_STORE_GPG_OPTS`                 | Extra options passed to every GPG call                             |
| `PASSWORD_STORE_CLIP_TIME`                | Seconds before the clipboard is restored (default 45)              |
| `PASSWORD_STORE_X_SELECTION`              | Selection passed to `xclip` (default `clipboard`)                  |
| `PASSWORD_STORE_UMASK`                    | Umask for files `pass` modifies (default `077`)                    |
| `PASSWORD_STORE_GENERATED_LENGTH`         | Default length for `generate`                                      |
| `PASSWORD_STORE_CHARACTER_SET`            | Characters used by `generate` (interpreted by `tr`)                |
| `PASSWORD_STORE_CHARACTER_SET_NO_SYMBOLS` | Characters used by `generate -n`                                   |
| `PASSWORD_STORE_ENABLE_EXTENSIONS`        | Set to `true` to enable extensions                                 |
| `PASSWORD_STORE_EXTENSIONS_DIR`           | Extensions location (default `$PASSWORD_STORE_DIR/.extensions`)    |
| `PASSWORD_STORE_SIGNING_KEY`              | Require signed `.gpg-id` and extension files (40-char fingerprint) |
| `EDITOR`                                  | Editor used by `pass edit`                                         |

### Files

- `~/.password-store` is the default store directory.
- `~/.password-store/.gpg-id` holds the GPG key IDs, one per line. A `.gpg-id` file in a sub-folder overrides the parent for that folder.
- `~/.password-store/.extensions` holds extension scripts.

## Examples

### Initialize a store

```shell
pass init you@example.com
```

### Add and generate passwords

```shell
pass insert Email/example.com
pass insert -m Business/example-site
pass generate -n Email/example.com 24
pass generate -i Email/example.com 24
```

### Copy a password to the clipboard

```shell
pass show -c Email/example.com
pass show -c2 Email/example.com
```

### Use multiple GPG keys

```shell
pass init alice@example.com bob@example.com
pass init -p Team alice@example.com bob@example.com
```

### Sync with a git remote

```shell
pass git init
pass git remote add origin git@example.com:pass-store.git
pass git push -u --all
pass git pull
pass git push
```

### Search inside passwords

```shell
pass find example
pass grep -i "api key"
```

### Use secrets in scripts

```shell
export API_TOKEN=$(pass show Work/api-token | head -n 1)
pass show Work/db | sed -n 2p
```

### Use a different store location

```shell
PASSWORD_STORE_DIR=~/work-store pass init you@example.com
PASSWORD_STORE_DIR=~/work-store pass ls
```

### Use extensions

Extensions are scripts named `COMMAND.bash` in `~/.password-store/.extensions`. They run only when enabled:

```shell
export PASSWORD_STORE_ENABLE_EXTENSIONS=true
```

TOTP is not built into `pass`. The separate `pass-otp` extension adds `pass otp`, and many users install it for this.

## Troubleshooting

- **`pass init` has not been run:** Run `pass init [gpg-id]` first. No other command works until you do.
- **GPG prompts for a passphrase every time:** Use `gpg-agent`, which `pass` recommends for batch decryption.
- **Clipboard copy fails:** Install `xclip` (X11) or `wl-clipboard` (Wayland).
- **`ls` or `find` fails:** Both rely on the `tree` program, so install it.
- **QR code does not display:** Install `qrencode`.
- **Wrong key after changing recipients:** Re-run `pass init` with the new ID. Existing files are re-encrypted.
- **Git push fails on the first try:** Set the upstream once with `pass git push -u --all`.
- **Extension command not found:** Set `PASSWORD_STORE_ENABLE_EXTENSIONS=true` and make sure the script is executable.
- **Temporary files during `edit`:** `pass edit` uses `/dev/shm` when it can, and warns if it falls back to `TMPDIR`.

## Links

- [pass man page and project page](https://git.zx2c4.com/password-store/about/)
