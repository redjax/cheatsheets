---
description: "Gopass is a port of GNU pass written in Go. It functions similarly, saving passwords to encrypted files on the local machine, but improves on pass in a number of ways, including allowing AGE encryption instead of GPG."
last_updated: "2026-12-05"
tags: ["app", "security", "secrets"]
---

## Table of Contents <!-- omit in toc -->

- [About](#about)
- [Usage](#usage)
  - [Setup and stores](#setup-and-stores)
  - [Reading and searching](#reading-and-searching)
  - [Writing and generating](#writing-and-generating)
  - [OTP, automation and git](#otp-automation-and-git)
  - [Recipients and audits](#recipients-and-audits)
- [Examples](#examples)
  - [Set up or initialize a store](#set-up-or-initialize-a-store)
  - [Add and generate secrets](#add-and-generate-secrets)
  - [Read fields and copy secrets](#read-fields-and-copy-secrets)
  - [Save and use TOTP codes](#save-and-use-totp-codes)
  - [Use secrets in scripts](#use-secrets-in-scripts)
  - [Create a secret with a wizard](#create-a-secret-with-a-wizard)
- [Create Wizard Templates](#create-wizard-templates)
  - [Add a wizard template](#add-a-wizard-template)
  - [Template structure](#template-structure)
  - [Attribute fields](#attribute-fields)
  - [Attribute types](#attribute-types)
  - [File naming](#file-naming)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

## About

`gopass` is a `pass`-compatible password manager written in Go. It adds multiple mounted stores, recipient management, built-in OTP, templates and password audits. It uses GPG by default and also supports `age`. Each secret is one encrypted file, and every change is a git commit when the store uses git.

## Usage

General syntax:

```shell
gopass [GLOBAL OPTIONS] [COMMAND] [OPTIONS] [ARGS]
```

### Setup and stores

| Command                           | Description                                                |
| --------------------------------- | ---------------------------------------------------------- |
| `gopass setup`                    | Guided first-run wizard (create or join a team)            |
| `gopass setup --crypto age`       | Set up with `age` instead of GPG                           |
| `gopass init`                     | Initialize a new store (interactive)                       |
| `gopass init --store [name]`      | Initialize a sub-store with the given name                 |
| `gopass init --crypto [backend]`  | Choose crypto backend: `age`, `gpgcli`, `plain`            |
| `gopass init --storage [backend]` | Choose storage backend: `gitfs`, `gogit`, `fs`, and others |
| `gopass clone [git-url] [mount]`  | Clone an existing store (optionally as a mount)            |
| `gopass mounts`                   | List mounted stores                                        |
| `gopass mounts add [name] [path]` | Mount a store                                              |
| `gopass mounts remove [name]`     | Unmount a store                                            |
| `gopass convert --store [name]`   | Convert a store to different crypto/storage backends       |
| `gopass config`                   | Print the whole configuration                              |
| `gopass config [key] [value]`     | Set a config value (`--store [name]` for one store)        |
| `gopass doctor`                   | Diagnose your setup (`-v` shows passing checks too)        |
| `gopass fsck`                     | Check store integrity and fix permissions and configs      |
| `gopass update`                   | Check for and install updates                              |
| `gopass version`                  | Show version and build info                                |
| `gopass help [command]`           | Show help for a command                                    |

### Reading and searching

| Command                       | Description                                               |
| ----------------------------- | --------------------------------------------------------- |
| `gopass`                      | No args: interactive shell with tab completion            |
| `gopass ls`                   | List all entries, including mounted stores                |
| `gopass ls --flat`            | Print a flat list instead of a tree                       |
| `gopass ls --folders`         | Print a flat list of folders                              |
| `gopass ls --limit [N]`       | Limit tree depth                                          |
| `gopass ls --json`            | Output the list as JSON                                   |
| `gopass [name]`               | Shortcut for `gopass show [name]`                         |
| `gopass show [name]`          | Display a secret                                          |
| `gopass show [name] [key]`    | Print one field of a key/value secret, such as `username` |
| `gopass show -c [name]`       | Copy the first line to the clipboard (clears after 45 s)  |
| `gopass show -C [name]`       | Copy the password and still show the whole secret         |
| `gopass show -o [name]`       | Print only the password (safe inside `$( )`)              |
| `gopass show -n [name]`       | Do not parse the output                                   |
| `gopass show -r [rev] [name]` | Show a past revision (`-1` is the oldest revision)        |
| `gopass show --qr [name]`     | Print the password as a QR code                           |
| `gopass show -s [name]`       | Never display unsafe content such as the password         |
| `gopass cat [name]`           | Print the raw secret (also handles binary data)           |
| `gopass find [text]`          | Search entry names (`-r` for regex, `-j` for JSON)        |
| `gopass grep [text]`          | Search inside decrypted secrets (`-r` for RE2 regex)      |
| `gopass history [name]`       | Show an entry's change history (`-p` includes passwords)  |

### Writing and generating

| Command                              | Description                                                               |
| ------------------------------------ | ------------------------------------------------------------------------- |
| `gopass insert [name]`               | Add a secret                                                              |
| `gopass insert [name] [key]`         | Add a single key to a secret, such as `totp`                              |
| `gopass insert -m [name]`            | Insert using `$EDITOR` (multiline)                                        |
| `gopass insert -a [name]`            | Append data from stdin to an existing secret                              |
| `gopass insert -f [name]`            | Overwrite without prompting (good for piped input)                        |
| `gopass edit [name]`                 | Edit a secret in `$EDITOR`                                                |
| `gopass edit -c [name]`              | Edit, and create the secret if it doesn't exist                           |
| `gopass generate [name] [length]`    | Generate and store a random password                                      |
| `gopass generate -c [name] [length]` | Generate and copy to the clipboard                                        |
| `gopass generate -p [name] [length]` | Generate and print to the terminal                                        |
| `gopass generate -s [name] [length]` | Include symbols                                                           |
| `gopass generate -g xkcd [name]`     | Use a generator: `cryptic`, `memorable`, `xkcd`, `external`               |
| `gopass generate -e [name]`          | Open the secret for editing after generating                              |
| `gopass generate -f [name]`          | Force overwrite of an existing password                                   |
| `gopass pwgen [length]`              | Print random passwords without storing them                               |
| `gopass create`                      | Prompting wizard for a new secret, driven by wizard templates             |
| `gopass create -s [store]`           | Run the wizard against a specific store (`--store`)                       |
| `gopass create -f`                   | Overwrite existing entries (`--force`)                                    |
| `gopass create -p`                   | Print the password to STDOUT (`--print`)                                  |
| `gopass mv [old] [new]`              | Move or rename an entry (the man page calls it `move`)                    |
| `gopass cp [old] [new]`              | Copy an entry (the man page calls it `copy`)                              |
| `gopass rm [name]`                   | Delete an entry (the man page calls it `delete`)                          |
| `gopass rm -r [folder]`              | Delete a folder recursively                                               |
| `gopass merge [dest] [src...]`       | Merge several secrets into one (`-d` removes the sources)                 |
| `gopass link [from] [to]`            | Create a symlink to another entry (does not cross mounts)                 |
| `gopass reorg`                       | Reorganize the tree by editing a text file                                |
| `gopass fscopy [src] [dest]`         | Copy a file into or out of the store                                      |
| `gopass fsmove [src] [dest]`         | Move a file into or out of the store (wipes the source)                   |
| `gopass templates`                   | List secret templates (`.pass-template`, a different system from wizards) |
| `gopass templates show [name]`       | Show a secret template                                                    |
| `gopass templates edit [name]`       | Create or edit a secret template                                          |
| `gopass templates remove [name]`     | Remove a secret template                                                  |
| `gopass process [file]`              | Process a template file and fill in its variables                         |

### OTP, automation and git

| Command                           | Description                                                 |
| --------------------------------- | ----------------------------------------------------------- |
| `gopass otp [name]`               | Show a TOTP/HOTP code                                       |
| `gopass otp -c [name]`            | Copy the OTP code to the clipboard                          |
| `gopass otp -C [name]`            | Copy the code and also show it                              |
| `gopass otp -o [name]`            | Print only the token (for scripts)                          |
| `gopass otp -p [name]`            | Chain the token onto the password                           |
| `gopass otp --snip [name]`        | Scan a QR code on screen and save it into the entry         |
| `gopass otp --qr [file] [name]`   | Write the entry's OTP QR code to a file                     |
| `gopass env [name] [cmd...]`      | Run a command with secret keys as environment variables     |
| `gopass env --stdin [name] [cmd]` | Pipe the secret's password to the command's stdin           |
| `gopass env --file [name] [cmd]`  | Expose secrets as temp files (`KEY_FILE=/path`)             |
| `gopass git [git-args]`           | Run a git command inside a store (`--store [name]`)         |
| `gopass pull` / `gopass push`     | Pull or push a store's remote (`--store [name]`)            |
| `gopass sync`                     | Pull and push every store's remote                          |
| `gopass sync --store [name]`      | Sync one store only                                         |
| `gopass age`                      | Manage `age` identities (built-in commands for the backend) |
| `gopass secret-service`           | Run a D-Bus Secret Service daemon backed by gopass          |
| `gopass alias`                    | Print defined domain aliases                                |

### Recipients and audits

| Command                             | Description                                             |
| ----------------------------------- | ------------------------------------------------------- |
| `gopass recipients`                 | List recipients of all stores (`--json`, `--pretty`)    |
| `gopass recipients add [key-id]`    | Add a recipient (re-encrypts secrets)                   |
| `gopass recipients remove [key-id]` | Remove a recipient                                      |
| `gopass audit`                      | Check for weak or leaked passwords                      |
| `gopass audit --full`               | Print full details of all findings                      |
| `gopass audit --format [fmt]`       | Output as `text`, `csv`, `html` or `json` (`-o [file]`) |

Global options that work with `show` and other commands: `--nosync` (skip auto-sync), `--nofuzzysearch` (don't fuzzy-match missing names), and `-y` (answer yes to prompts).

## Examples

### Set up or initialize a store

```shell
gopass setup
gopass setup --crypto age
gopass init
```

### Add and generate secrets

```shell
gopass insert work/db/prod
gopass generate web/example.com 24
gopass generate -g xkcd web/wifi
printf '%s' "$NEW_TOKEN" | gopass insert -f ci/github-token
```

### Read fields and copy secrets

```shell
gopass show web/example.com
gopass show work/db/prod username
gopass show -c web/example.com
gopass show -o ci/github-token
gopass show -r -1 web/example.com
```

### Save and use TOTP codes

The OTP value must be an `otpauth://` URL, on its own line or on a line with the key `totp`. A bare base32 secret is not enough.

Scan a QR code that is on your screen straight into an entry:

```shell
gopass otp --snip work/github
```

Or edit the entry and add a line by hand:

```shell
gopass edit work/github
# add:  totp: otpauth://totp/GitHub:you?secret=BASE32SECRET&issuer=GitHub
```

Or add the key from the command line:

```shell
gopass insert work/github totp
```

Then use it:

```shell
gopass otp work/github
gopass otp -c work/github
gopass otp -o work/github
```

### Use secrets in scripts

```shell
export GITHUB_TOKEN=$(gopass show -o ci/github-token)
gopass env db/prod psql -U admin mydb
gopass env --stdin ci/registry docker login -u bot --password-stdin ghcr.io
gopass env --file ci/tls ./run.sh
```

Environment variables are visible to other processes of the same user, so prefer `--stdin` or `--file` when that matters.

### Create a secret with a wizard

`gopass create` asks you for each field and saves the answers into one secret. The menu lists every wizard template in `.gopass/create/`. See [Create Wizard Templates](#create-wizard-templates) to write your own.

```shell
gopass create
```

## Create Wizard Templates

`gopass` has two separate template systems:

- **Wizard templates** are YAML files used by `gopass create`. They prompt you for each field.
- **Secret templates** are `.pass-template` files managed with `gopass templates`. They pre-fill a new secret from variables such as `{{ .Content }}`, `{{ .Name }}`, and `{{ .Path }}`, and never prompt.

`gopass create` reads files ending in `.yml` from `.gopass/create/` inside the selected store (the root store by default). On first run, gopass writes two built-in templates there (website login and PIN code). You can edit them or add your own alongside. See the [gopass create docs](https://github.com/gopasspw/gopass/blob/master/docs/commands/create.md#templates) for the full reference.

### Add a wizard template

Create a YAML file in `.gopass/create/` and commit it:

```shell
cd "$(gopass config mounts.path)"
mkdir -p .gopass/create
$EDITOR .gopass/create/s3-wasabi.yml
gopass git add .gopass/create/s3-wasabi.yml
gopass git commit -m "Add Wasabi S3 template"
gopass git push
```

If `gopass config mounts.path` prints a path starting with `~`, replace it with your home directory. A quoted `~` is not expanded by the shell, so `cd` and `mkdir` would target the wrong place.

An example for an S3-compatible provider, with the secret key as the password and the other values as fields:

```yaml
priority: 5
name: "S3 - Wasabi"
prefix: "s3/wasabi"
name_from:
  - "name"
welcome: "Creating a Wasabi S3 secret"
attributes:
  - name: "name"
    type: "string"
    prompt: "Entry name (e.g. backup-client)"
    min: 1
  - name: "password"
    type: "password"
    prompt: "Secret access key"
    always_prompt: true
  - name: "aws_access_key_id"
    type: "string"
    prompt: "Access key ID"
    min: 1
  - name: "aws_endpoint_url"
    type: "string"
    prompt: "Endpoint URL (e.g. [https://s3.us-east-1.wasabisys.com](https://s3.us-east-1.wasabisys.com))"
    min: 1
  - name: "aws_default_region"
    type: "string"
    prompt: "Region (e.g. us-east-1)"
    min: 1
  - name: "bucket"
    type: "string"
    prompt: "Bucket"
```

For another provider, copy the file and change `name`, `prefix`, `priority`, and the example values. For AWS, delete the `aws_endpoint_url` block so no empty endpoint variable is exported. Use the secret like this:

```shell
gopass show -o s3/wasabi/backup-client
gopass show s3/wasabi/backup-client aws_access_key_id
gopass env s3/wasabi/backup-client aws s3 ls s3://my-bucket
```

Attribute names become the keys in the secret. `gopass env` capitalizes them when it exports them, so `aws_access_key_id` becomes `AWS_ACCESS_KEY_ID`.

### Template structure

Each template file is a YAML document with these top-level fields:

| Field        | Type     | Required | Description                                                                                                                         |
| ------------ | -------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`       | string   | yes      | Name shown in the wizard's selection menu, such as `"Website login"`                                                                |
| `priority`   | int      | no       | Sort order in the menu. Lower numbers appear first. Default `0`. The built-in templates use `0` (website) and `1` (PIN)             |
| `prefix`     | string   | yes      | Directory in the store where the new secret is saved, such as `"websites"` for `websites/<name>`                                    |
| `name_from`  | []string | no       | Attribute names whose values are joined to form the secret's file name. If empty, you are prompted for a path. Values are sanitized |
| `welcome`    | string   | no       | Message printed at the start of the wizard. Supports Unicode and emoji                                                              |
| `attributes` | list     | yes      | Ordered list of attribute definitions                                                                                               |

A skeleton with every common option:

```yaml
priority: 5
name: "AWS"
prefix: "aws"
name_from:
  - "org"
  - "user"
welcome: "🧪 Creating AWS credentials"
attributes:
  - name: "org"
    type: "string"
    prompt: "Organization"
    min: 1
  - name: "user"
    type: "string"
    prompt: "User"
    min: 1
  - name: "password"
    type: "password"
    prompt: "Password"
    charset: "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%&*"
    min: 10
    strict: true
  - name: "comment"
    type: "string"
    prompt: "Comments"
```

### Attribute fields

| Field           | Type   | Applies to                 | Description                                                                                                                                               |
| --------------- | ------ | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`          | string | all                        | Key under which the value is stored in the secret's YAML body. Also the label when `prompt` is omitted                                                    |
| `type`          | string | all                        | Input behavior: `string`, `hostname`, `password`, or `multiline`                                                                                          |
| `prompt`        | string | all                        | Text shown to the user. Defaults to `name` with the first letter upper-cased                                                                              |
| `min`           | int    | string, hostname, password | Minimum length. Validation is skipped when `0` (the default), so omit it to make a field optional. For generated passwords, it is passed to the generator |
| `max`           | int    | string, hostname, password | Maximum length. Validation is skipped when `0` (the default)                                                                                              |
| `charset`       | string | password                   | Character set for generated passwords. When omitted, the standard mixed-class generator is used                                                           |
| `always_prompt` | bool   | password                   | If `true`, skip the "Generate Password?" question and always ask you to type one. Default `false`                                                         |
| `strict`        | bool   | password                   | If `true` (and `charset` is set), every character class in `charset` must appear at least once. Same as `gopass generate --strict`                        |

### Attribute types

| Type        | Behavior                                                                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `string`    | Prompts for one line of text. Stored as-is under the attribute's `name`                                                                                                                                                        |
| `hostname`  | Like `string`, but extracts the hostname from a URL (`https://example.com/login` becomes `example.com`), uses it in `name_from` if listed there, and stores a `password-change-url` if the built-in `pwrules` database has one |
| `password`  | Asks "Generate Password?". If yes, generates one (using `charset` and `strict`). If no, asks you to type it twice and checks `min` and `max`. Stored as the first line of the secret, not as a YAML key                        |
| `multiline` | Opens `$EDITOR` (or `core.editor` from `gopass config`) and writes the whole editor content to the secret body. Good for SSH keys, certificates, and notes                                                                     |

Examples:

```yaml
- name: "username"
  type: "string"
  prompt: "Username"
  min: 1
  max: 64

- name: "url"
  type: "hostname"
  prompt: "Website URL"
  min: 1

- name: "password"
  type: "password"
  prompt: "PIN"
  charset: "0123456789"
  min: 4
  max: 8
  always_prompt: true

- name: "notes"
  type: "multiline"
  prompt: "Additional notes"
```

### File naming

Wizard files must end in `.yml` or `.yaml`, and gopass ignores other extensions. There is no enforced naming convention. The built-in templates use `<priority>-<prefix>.yml`, such as `0-websites.yml` and `1-pin.yml`, which keeps directory listings in menu order.

## Troubleshooting

- **Command not found for an entry:** Use `gopass show [name]` explicitly. The `gopass [name]` shortcut can collide with command names.
- **Setup behaves oddly:** Run `gopass doctor -v` to check your configuration and backends.
- **New recipient cannot decrypt:** Import their public key into GPG first, then run `gopass recipients add`.
- **Clipboard copy fails:** Install a clipboard tool such as `xclip` or `wl-clipboard`.
- **Clone defaults are confusing:** Pass the backends explicitly, for example `--crypto gpgcli` or `--storage gitfs`. The `clone` command accepts both options.
- **OTP shows an error:** Check that the entry has a full `otpauth://` URL, on its own line or on a `totp:` line.
- **`gopass create` doesn't list my wizard:** Check that the file is in `.gopass/create/` inside the selected store and ends in `.yml` or `.yaml`. Make sure the YAML is valid, and pass `--store` if the template lives in a non-root store.
- **Wizard files ended up in a folder named `~`:** The path was quoted with a literal `~`, so the shell didn't expand it. Move the files into the real store and delete the stray folder.
- **A template didn't prompt me:** `.pass-template` files and `gopass templates` only pre-fill values. Use a wizard template in `.gopass/create/` to be prompted.
- **The wizard offers to generate my password:** Add `always_prompt: true` to the `password` attribute.
- **Existing `pass` store:** `gopass` is compatible with `pass` and can use `~/.password-store`.
- **Debian or Ubuntu install:** Don't install the `gopass` package from the official Debian or Ubuntu repositories, because it is an unrelated project. Use the gopass apt repository.
- **Secret names are not encrypted:** Entry paths are plain text, so keep sensitive data out of names.

## Links

- [gopass website](https://www.gopass.pw/)
- [gopass man page](https://man.archlinux.org/man/extra/gopass/gopass.1.en)
- [gopass create docs](https://github.com/gopasspw/gopass/blob/master/docs/commands/create.md#templates)
- [gopass Github](https://github.com/gopasspw/gopass)
