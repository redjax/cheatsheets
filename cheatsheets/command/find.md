---
description: "Find is used to search for files and directories in a directory hierarchy based on name, type, size, time, and other attributes."
tags: ["command", "cli"]
last_updated: "2026-12-02"
---
## Table of Contents <!-- omit in toc -->

- [About](#about)
- [Usage](#usage)
- [Examples](#examples)
  - [Find and delete files](#find-and-delete-files)
  - [Run a command on each match](#run-a-command-on-each-match)
  - [Search file contents with grep](#search-file-contents-with-grep)
  - [Exclude a directory](#exclude-a-directory)
  - [Safe handling of odd filenames](#safe-handling-of-odd-filenames)
- [Troubleshooting](#troubleshooting)
- [Links](#links)

# Find <!-- omit in toc -->

## About

`find` is used to search for files and directories in a directory hierarchy based on name, type, size, time, and other attributes.

## Usage

General syntax:

```shell
find [path/to/search] [OPTIONS] [EXPRESSION]
```

| Command                               | Description                                             |
| ------------------------------------- | ------------------------------------------------------- |
| `find . -name "file.txt"`             | Find by exact name (case-sensitive)                     |
| `find . -iname "*.txt"`               | Find by name (case-insensitive)                         |
| `find . -path "*/src/*"`              | Match against the full path                             |
| `find . -regex ".*\.\(jpg\|png\)"`    | Match the full path with a regex                        |
| `find . -type f`                      | Files only                                              |
| `find . -type d`                      | Directories only                                        |
| `find . -type l`                      | Symlinks only                                           |
| `find . -empty`                       | Empty files or directories                              |
| `find . -size +100M`                  | Larger than 100 MB (`-` for smaller, no sign for exact) |
| `find . -mtime -7`                    | Modified in the last 7 days                             |
| `find . -mtime +30`                   | Modified more than 30 days ago                          |
| `find . -mmin -60`                    | Modified in the last 60 minutes                         |
| `find . -newer [file]`                | Modified more recently than a file                      |
| `find . -user [name]`                 | Owned by a user                                         |
| `find . -group [name]`                | Owned by a group                                        |
| `find . -perm 644`                    | Exact permissions                                       |
| `find . -perm -u+x`                   | Has at least these permission bits                      |
| `find . -maxdepth [num]`              | Limit how deep to descend                               |
| `find . -mindepth [num]`              | Skip results above a depth                              |
| `find . -not -name "*.log"`           | Negate a condition (also `!`)                           |
| `find . -name "*.js" -o -name "*.ts"` | OR conditions (default is AND)                          |
| `find . -prune`                       | Don't descend into a matched directory                  |
| `find . -print0`                      | Null-separated output (use with `xargs -0`)             |
| `find . -ls`                          | Detailed listing of matches                             |
| `find . -exec [cmd] {} \;`            | Run a command once per match                            |
| `find . -exec [cmd] {} +`             | Run a command with many matches at once                 |
| `find . -delete`                      | Delete matches                                          |

## Examples

### Find and delete files

Delete all `.tmp` files (preview first by removing `-delete`):

```shell
find . -type f -name "*.tmp" -delete
```

### Run a command on each match

Change permissions on all shell scripts:

```shell
find . -type f -name "*.sh" -exec chmod +x {} +
```

### Search file contents with grep

Find files containing text, limited to `.md` files:

```shell
find . -type f -name "*.md" -exec grep -l "search text" {} +
```

### Exclude a directory

Skip `node_modules` while searching:

```shell
find . -path "./node_modules" -prune -o -type f -name "*.js" -print
```

### Safe handling of odd filenames

```shell
find . -type f -name "*.log" -print0 | xargs -0 rm
```

## Troubleshooting

- **`Permission denied` noise:** Hide errors with `find / -name "file" 2>/dev/null`.
- **Wildcard expands in the shell:** Quote patterns, for example `-name "*.txt"`.
- **Options seem ignored:** Order matters. Put `-maxdepth` before tests like `-name`.
- **`-delete` removed too much:** Always run the command without `-delete` first.
- **`-exec` syntax error:** End `\;` with a backslash, or use `+`.

## Links

- [GNU findutils manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html)
