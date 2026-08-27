# Files

The file family is where the gap between the contract and this build is widest, so let us get
that out of the way first: **Ono v0.2.0 can look at files, and cannot change them.** Reading,
writing, copying, moving and deleting are declared, documented and unimplemented. Keep using
`cat`, `cp`, `mv` and `rm` — they are one word away and they work.

| Command | Status | Notes |
|---|---|---|
| `get file` | works | metadata for a path |
| `get dir` | works | directory entries |
| `find file` | works | walks a tree (options ignored, see below) |
| `enter dir` | works | the filesystem context |
| `read file` | declared | use `cat` |
| `write file` | declared | use `>` or a program |
| `copy file` / `move file` | declared | use `cp` / `mv` |
| `remove file` / `remove dir` | declared | use `rm` |
| `set file` / `set dir` | declared | use `chmod` / `chown` |
| `trace file` | declared | |
| `tail file` | declared | use `tail -f` |
| `watch file` | declared | |
| `open file` | declared | use `xdg-open` |
| `enter file` | declared | |

## `get file` — metadata as a record

```text
local://~ > get file /etc/hostname
NAME      KIND  SIZE  MODIFIED                    OWNER
hostname  file  12 B  2026-08-18 11:00:30 +02:00  ono.user/1 {uid: 0}

local://~ > get file /etc/hostname | select path kind size mode
PATH           KIND  SIZE  MODE
/etc/hostname  file  12 B  0644
```

The schema `ono.file/1`:

| Field | Type | Notes |
|---|---|---|
| `path` | `path` | how you reached it — a reference, not the identity |
| `name` | `string` | final component |
| `kind` | `enum` | `file dir symlink socket fifo device other` |
| `size` | `bytesize?` | apparent size |
| `owner` / `group` | `ref<…>` | numeric id survives when the name will not resolve |
| `mode` | `string` | `0644` |
| `modified` / `accessed` / `created` | `timestamp?` | `created` is null where the filesystem does not record it |
| `inode` | `int?` | |
| `device` | `ref<ono.device/1>` | |
| `target` | `path?` | the symlink target, null for everything else |

Identity is `(device, inode)`, not the path — hard links share an inode, and that is a fact
about the world rather than an inconvenience.

Options: `--recursive` (works) and `--follow-symlinks`.

```text
get file /etc --recursive | count
```

Directories you cannot read report per-entry errors on the error channel and the walk keeps
going, which is exactly what you want:

```text
ono: Ono-Sendai-E0302 /etc/credstore: Permission denied
```

## `get dir` — the entries

```text
local://~ > get dir /etc | take 3
NAME          KIND         SIZE  MODIFIED                    OWNER
tmpfiles.d    dir      4.00 KiB  2026-04-23 03:17:50 +02:00  ono.user/1 {uid: 0}
printcap      symlink      18 B  2026-08-18 11:04:43 +02:00  ono.user/1 {uid: 0}
e2scrub.conf  file        685 B  2026-02-13 13:17:00 +01:00  ono.user/1 {uid: 0}
```

`--all` includes dotfiles, `--recursive` descends. With no path it lists the current filesystem
context. This is the one you want most of the time — `get file /etc` describes the directory
*itself*, which surprises everyone exactly once.

## `find file` — walking a tree

```text
find file /var/log | count
find file . | where size > 10MiB | sort size desc | take 10
```

**All four of its options are declared and ignored in v0.2.0**: `--name`, `--depth`, `--kind`
and `--follow-symlinks`. `find file . --name "*.md"` returns everything under `.`, not the
Markdown files. Filter with `where` instead, which is more powerful anyway:

```text
find file . | where name ~= /\.md$/
find file . | where kind == "dir"
find file . | where size > 10MiB
```

Filtering by *time* is the one thing `where` cannot do in v0.2.0: there is no timestamp literal
(`2026-01-01T00:00:00Z` parses as a field path), a string will not compare against a timestamp,
and `now()` is not callable. Sorting by time works fine, so `sort modified desc | take 20` is
the workaround.

## Globs are for programs, not for selectors

```text
local://~ > echo ftest/*.md
ftest/x.md

local://~ > get file ftest/*.md
ono: Ono-Sendai-E0301 ftest/*.md: No such file or directory
```

Word-mode glob expansion happens for external commands. A native command's selector receives
the word as typed, and the file provider then looks for a file literally called `*.md`. The
specification wants globs resolved to exact objects before anything acts on them; this build
does not do it yet. Use `find file` plus `where`.

## Standing in a directory

```text
local://~ > enter dir /etc
local:///etc > get dir | count
local:///etc > leave
local://~ >
```

`cd` also works and does the same thing to the working directory; `enter dir` pushes a context
frame you can pop. See [Context and Navigation](Context-and-Navigation).

## Working with content

Content is a byte thing, so it belongs to the Unix side of the house:

```text
cat /etc/hostname
tail -f /var/log/syslog
grep -r TODO src/
echo "hello" > note.txt
```

And when you want structure out of a file, parse it explicitly:

```text
cat config.json | from json | where enabled == true
cat data.csv | from csv | sort amount desc | take 10
```

## Recipes

```text
# the biggest things under a tree
find file /var | where size > 100MiB | sort size desc | take 20 | select path size

# how much space a tree really takes
find file /var/log | each size | reduce ($acc + @) --initial 0B

# what changed most recently (time comparison is not available; sorting is)
find file . | sort modified desc | take 20 | select path modified

# world-writable regular files (symlinks are always 0777, so exclude them)
find file /etc | where kind == "file" | where mode ~= /[2367]$/ | select path mode

# every symlink and where it points
get dir /etc | where kind == "symlink" | select name target
```

---

Next: [Users, Groups and Environment](Users-Groups-and-Environment), or back to
[Data Transforms](Data-Transforms).
