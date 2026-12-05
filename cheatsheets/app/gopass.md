---
description: "Gopass is a port of GNU pass written in Go. It functions similarly, saving passwords to encrypted files on the local machine, but improves on pass in a number of ways, including allowing AGE encryption instead of GPG."
last_updated: "2026-12-05"
tags: ["app", "security", "secrets"]
---

## Table of Contents <!-- omit in toc -->

- [About](#about)
- [Usage](#usage)
- [Examples](#examples)
  - [Initialize a store](#initialize-a-store)
  - [Add and generate secrets](#add-and-generate-secrets)
  - [Copy a password or OTP code](#copy-a-password-or-otp-code)
  - [Mount a shared store](#mount-a-shared-store)
  - [Manage recipients](#manage-recipients)
  - [Sync all stores](#sync-all-stores)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

## About

`gopass` is a `pass`-compatible password manager written in Go. It adds multiple mounted stores, recipient management, built-in OTP, templates and password audits.

## Usage

General syntax:

```shell
gopass [COMMAND] [OPTIONS] [ARGS]
```

| Command                              | Description                                     |
| ------------------------------------ | ----------------------------------------------- |
| `gopass init`                        | Set up a new store (interactive)                |
| `gopass init --store [name]`         | Create a store and mount it under a name        |
| `gopass clone [git-url] [mount]`     | Clone an existing store (optionally as a mount) |
| `gopass ls`                          | List all entries, including mounted stores      |
| `gopass [name]`                      | Shortcut for `gopass show [name]`               |
| `gopass show [name]`                 | Display a secret                                |
| `gopass show -c [name]`              | Copy the first line to the clipboard            |
| `gopass show -o [name]`              | Print only the password                         |
| `gopass cat [name]`                  | Print the raw secret (also handles binary data) |
| `gopass find [text]`                 | Search entry names                              |
| `gopass grep [text]`                 | Search inside decrypted secrets                 |
| `gopass insert [name]`               | Add a secret                                    |
| `gopass insert [name] [key]`         | Add a single key to a secret, such as `totp`    |
| `gopass edit [name]`                 | Edit a secret in `$EDITOR`                      |
| `gopass generate [name] [length]`    | Generate and store a random password            |
| `gopass generate -c [name] [length]` | Generate and copy to the clipboard              |
| `gopass create`                      | Guided wizard for a new secret (if configured)  |
| `gopass mv [old] [new]`              | Move or rename an entry                         |
| `gopass cp [old] [new]`              | Copy an entry                                   |
| `gopass rm [name]`                   | Delete an entry                                 |
| `gopass rm -r [folder]`              | Delete a folder recursively                     |
| `gopass otp [name]`                  | Show a TOTP/HOTP code                           |
| `gopass otp -c [name]`               | Copy the OTP code to the clipboard              |
| `gopass mounts`                      | List mounted stores                             |
| `gopass mounts add [name] [path]`    | Mount a store                                   |
| `gopass mounts remove [name]`        | Unmount a store                                 |
| `gopass recipients`                  | List recipients of all stores                   |
| `gopass recipients add [key-id]`     | Add a recipient (re-encrypts secrets)           |
| `gopass recipients remove [key-id]`  | Remove a recipient                              |
| `gopass sync`                        | Pull and push every store's remote              |
| `gopass sync --store [name]`         | Sync one store only                             |
| `gopass audit`                       | Check for weak or leaked passwords              |
| `gopass templates`                   | List and edit templates                         |
| `gopass doctor`                      | Diagnose your setup                             |
| `gopass help [command]`              | Show help for a command                         |

## Examples

### Initialize a store

```shell
gopass init
```

### Add and generate secrets

```shell
gopass insert work/db/prod
gopass generate web/example.com 24
```

### Copy a password or OTP code

```shell
gopass show -c web/example.com
gopass otp -c work/github
```

Add an OTP secret to an existing entry:

```shell
gopass insert work/github totp
```

### Mount a shared store

```shell
gopass clone git@example.com:team/secrets.git team
gopass mounts
```

### Manage recipients

```shell
gpg --import < teammate.pub.asc
gopass recipients add teammate@example.com
gopass recipients
```

### Sync all stores

```shell
gopass sync
```

## Troubleshooting

- **Command not found for an entry:** Use `gopass show [name]` explicitly. The `gopass [name]` shortcut can collide with command names.
- **Setup behaves oddly:** Run `gopass doctor` to check your configuration and backends.
- **New recipient cannot decrypt:** Import their public key into GPG first, then run `gopass recipients add`.
- **Clipboard copy fails:** Install a clipboard tool such as `xclip` or `wl-clipboard`.
- **Clone defaults are confusing:** Pass the crypto and sync backends explicitly, for example `--crypto gpgcli` or `--sync gitcli`. The `clone` command accepts both options.
- **Existing `pass` store:** `gopass` is compatible with `pass` and can use `~/.password-store`.

## Links

- [gopass website](https://www.gopass.pw/)
- [gopass man page](https://man.archlinux.org/man/extra/gopass/gopass.1.en)
- [gopass Github](https://github.com/gopasspw/gopass)
