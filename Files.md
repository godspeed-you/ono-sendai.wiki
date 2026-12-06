# Files

The whole file family runs in this build: looking at files, and changing them. Every mutation
answers with one `ActionResult` row per target, a glob resolves to exact files before anything
acts, and a bulk deletion over the configured threshold refuses until you confirm. `cat`, `cp`,
`mv` and `rm` still work too — they are one word away, and sometimes the shortest word wins.

| Command | Status | Notes |
|---|---|---|
| `get file` | works | metadata for a path |
| `get dir` | works | directory entries |
| `find file` | works | walks a tree; `--name`, `--depth`, `--kind`, `--follow-symlinks` |
| `enter dir` | works | the filesystem context |
| `read file` | works | bytes, or text with `--encoding`; at most 128 MiB, no devices |
| `write file` | works | from the pipeline; `--overwrite`, `--append` |
| `copy file` / `move file` | works | `--recursive`, `--preserve`, `--overwrite` |
| `remove file` / `remove dir` | works | `--recursive`, `--confirm` |
| `set file` / `set dir` | works | `--mode`, `--owner`, `--group`, `--recursive` |
| `trace file` | works | which processes hold the file open; `--users` |
| `tail file` | works | `--lines`, `--follow` (on by default); lines of at most 1 MiB per value |
| `watch file` | works | inotify subscription, snapshots and changes; `--recursive` |
| `open file` | works | the associated handler, or `--with` |
| `enter file` | works | the file as the active object |

## `get file` — metadata as a record

```text
local://~ > get file /etc/hostname
NAME      KIND  SIZE  MODIFIED                    OWNER
hostname  file  12 B  2026-08-18 11:00:30 +02:00  root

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
| `owner` / `group` | `ref<…>` | the table shows the name; the numeric id survives when the name will not resolve |
| `mode` | `string` | `0644` |
| `modified` / `accessed` / `created` | `timestamp?` | `created` is null where the filesystem does not record it |
| `inode` | `int?` | |
| `device` | `ref<ono.device/1>` | |
| `target` | `path?` | the symlink target, null for everything else |

Identity is `(device, inode)`, not the path — hard links share an inode, and that is a fact
about the world, and no inconvenience.

Options: `--recursive` and `--follow-symlinks`.

```text
get file /etc --recursive | count
```

Directories you cannot read report per-entry errors on the error channel and the walk keeps
going, which is exactly what you want:

```text
ono: error: Ono-Sendai-E0302 io.permission_denied /etc/credstore: Permission denied
  target: /etc/credstore
```

## `get dir` — the entries

```text
local://~ > get dir /etc | take 3
NAME          KIND         SIZE  MODIFIED                    OWNER
tmpfiles.d    dir      4.00 KiB  2026-04-23 03:17:50 +02:00  root
printcap      symlink      18 B  2026-08-18 11:04:43 +02:00  root
e2scrub.conf  file        685 B  2026-02-13 13:17:00 +01:00  root
```

`--all` includes dotfiles, `--recursive` descends. With no path it lists the current filesystem
context. This is the one you want most of the time — `get file /etc` describes the directory
*itself*, which surprises everyone exactly once.

A file name is text from outside, and it is drawn inert *(new in v0.7)*: a control character,
DEL, a bidirectional override or an invisible format character in a name is shown as a visible
escape, so a name cannot move the cursor or recolour the terminal. The value itself is unchanged,
and `to json` writes it as a JSON escape:

```text
local://~/tree > get dir odd | select name
NAME
bell\u{7}name
red\u{1b}[31mx

local://~/tree > get dir odd | select name | to json
[{"name":"bell\u0007name"},{"name":"red\u001b[31mx"}]
```

Tab completion inserts a file name that is not a bare word quoted, the way the language reads
it, so `get file my` + Tab writes `get file "my notes.md"` and a name holding a space or a `;`
can no longer split the line *(new in v0.7)*.

## `find file` — walking a tree

```text
find file /var/log | count
find file . | where size > 10MiB | sort size desc | take 10
```

Its four options are honoured. `--name` takes a glob, `--depth` bounds the descent, `--kind`
keeps one file kind, and `--follow-symlinks` walks through links — off by default because a
tree with links can cycle. Following, a directory is listed under *every* link that reaches it,
and only a true cycle (a directory that is its own ancestor on the walk path) is cut: the link
closing it is listed, nothing beneath it (ADR-0120):

```text
local://~/tree > find file . --name "*.md" | select path
PATH
./a.md
./link.md
./sub/c.md
./sub/deep/d.md

local://~/tree > find file . --kind dir | select path
PATH
.
./sub
./sub/deep
```

`where` still does everything the options do not — a regex on the name, a size, a kind — and
time comparisons work now that `now()` and timestamp literals exist:

```text
find file . | where name ~= /\.md$/
find file . | where size > 10MiB
find file . | where modified > now() - 1h
find file . | where modified < 2026-01-01T00:00:00Z
```

## Globs resolve before anything acts

A glob in a native selector is expanded by the shell to the exact files it matches, and the
command then acts on those and nothing else. `explain` shows you the resolved list:

```text
local://~/tree > get file *.md | select path kind
PATH     KIND
a.md     file
link.md  symlink

local://~/tree > explain remove file *.md
PIPELINE
1. remove file a.md link.md
   command      ono.file.remove
   provider     linux.fs
```

The rest of that `explain` output carries a `MUTATION` block naming the risk (`destructive`).
Word-mode expansion for external programs (`echo *.md`) is unchanged.

The external `find` is untouched by all this — it is findutils, and with a typed stage after it
(`find . -name "*.md" | select path size`) its adapter hands over `ono.file/1` records. See
[External Command Adapters](External-Command-Adapters).

## Standing in a directory

```text
local://~ > enter dir /etc
local:///etc > get dir | count
local:///etc > leave
local://~ >
```

`cd` also works and does the same thing to the working directory; `enter dir` pushes a context
frame you can pop. See [Context and Navigation](Context-and-Navigation).

## Reading and writing content

Content is bytes until you say otherwise. `read file` yields bytes — which print as text at a
terminal and hex-encode through `to json` — and `--encoding utf-8` makes it a string:

```text
local://~/tree > read file a.md
x
local://~/tree > read file a.md | to json
["78"]
local://~/tree > read file a.md --encoding utf-8 | to json
["x"]
```

The content becomes one value, so `read file` takes at most 128 MiB *(since v0.7.1)*. A larger
file is refused before a byte is read, and a character device, a block device or a socket is
refused because it has no end to bound (a FIFO is still read):

```text
local://~/tree > read file big.img
ono: error: Ono-Sendai-E1102 resource.byte_limit big.img holds more than 134217728 bytes, the most `read file` takes into one value
  target: big.img
  help: `tail file` reads the end of a large file line by line, and `get file` describes it without reading it

local://~/tree > read file /dev/zero
ono: error: Ono-Sendai-E0402 provider.unsupported /dev/zero is a character device, and `read file` reads files: a device or a socket has no end its content can be bounded by
  target: /dev/zero
  help: read a device with a program made for it, and bound what it produces downstream
```

The bound is fixed; raising `limits.materialize_bytes` does not move it. Over a link the far agent
reads at most one frame (1 MiB) into the value and refuses a FIFO, and an observing client needs
the `file.read` grant for file content at all (see [Remote Links](Remote-Links)).

`write file` takes its content from the pipeline. It creates, refuses to replace unless told
to, and appends on request:

```text
local://~/tree > let s = "hello"; $s | write file out.txt
TARGET               OPERATION       STATUS   CHANGED  DURATION
ono.file/1[out.txt]  ono.file.write  success  true        270us

local://~/tree > let s = "again"; $s | write file out.txt
TARGET               OPERATION       STATUS  CHANGED  DURATION
ono.file/1[out.txt]  ono.file.write  failed  false       229us

local://~/tree > let s = "again"; $s | write file out.txt --overwrite | select status changed
STATUS   CHANGED
success  true
```

The failed row is `io.already_exists` through `to json`, and the pipeline exits 1. Structured
data goes through `to` first: `get process | take 2 | to json | write file p.json --overwrite`.

When you want structure *out* of a file, parse it explicitly — with `read file` or with `cat`,
it makes no difference to `from`:

```text
read file config.json | from json | where enabled == true
cat data.csv | from csv | sort amount desc | take 10
```

## Copy, move, remove, set

Every one of them answers with `ActionResult` rows, one per target, and a `failed` row makes
the exit status 1:

```text
local://~/tree > copy file a.md copy.md; move file copy.md moved.md
TARGET            OPERATION      STATUS   CHANGED  DURATION
ono.file/1[a.md]  ono.file.copy  success  true        248us
TARGET               OPERATION      STATUS   CHANGED  DURATION
ono.file/1[copy.md]  ono.file.move  success  true        118us

local://~/tree > set file moved.md --mode 0600 | select status changed
STATUS   CHANGED
success  true

local://~/tree > remove file *.tmp
TARGET             OPERATION        STATUS   CHANGED  DURATION
ono.file/1[a.tmp]  ono.file.remove  success  true        213us
ono.file/1[b.tmp]  ono.file.remove  success  true        213us

local://~/tree > remove file nope.txt
TARGET                OPERATION        STATUS  CHANGED  DURATION
ono.file/1[nope.txt]  ono.file.remove  failed  false       185us
```

`set file` changes `--mode` (four octal digits), `--owner` and `--group`, with `--recursive`
for a tree; `set dir` is the same for a directory. A second `set file … --mode 0600` on a file
that already has that mode answers `changed: false`. Files may also arrive through the
pipeline: `get file a.md | remove file`.

`remove dir` on a non-empty directory fails without `--recursive`. And a broad deletion asks
first — in a script that means it refuses until you write `--confirm`:

```text
local://~/tree > set config safety.confirm.bulk_threshold = 1; remove file a.md b.txt
ono: error: Ono-Sendai-E0701 safety.confirmation_required `remove file` would act on 2 objects, which is more than the bulk threshold of 1
  help: nothing was changed. Write `--confirm` to act on all 2 (spec §17.4), or narrow the selection
```

The threshold defaults to 100 (`safety.confirm.bulk_threshold`, see
[Configuration](Configuration)).

## A change you can take back

Put `plan` in front of a `remove file`, `write file`, `copy file … --overwrite`, `move file` or
`set file` and Ono reads the targets, decides how the change can be protected, and stops:

```text
local://~/tree > plan remove file app.log
PLAN / 4b6b  rev 1  sealed

intent
  remove file app.log

targets
  /home/operator/tree/app.log

planned
   1  − remove file app.log  /home/operator/tree/app.log
        proposed  − remove /home/operator/tree/app.log  GUARANTEED
   2    copy /home/operator/tree/app.log into the Ono recovery store

impact
  direct        /home/operator/tree/app.log
  unknown       ? its `openers`

protection
  PROTECTED ↔  byte-consistent

  by domain
    filesystem-persistent  preserve-exact    PROTECTED      ↔
…
verification
  file /home/operator/tree/app.log exists == false

approval
  none required

PLAN NOT EXECUTED
```

Step 2 is the protection: before the file goes, `apply` copies it byte for byte into Ono's
recovery store (the `ono.recovery.file-copy` provider), so the removal is PROTECTED. Afterwards,
`get recovery` lists the copies that exist, `inspect recovery <id>` says what one holds and what
restoring it would need, `recover <plan>` plans the way back, and `remove recovery <id>`
releases a copy you no longer want. `plan write file …` gets the same protection for the
content it would replace. The whole cycle — plan, protect, apply, verify, recover — is in
[Changing Things](Changing-Things).

When the recovery store cannot be opened, the plan's coverage lists `ono.recovery.file-copy` as
unavailable with the store's error, and the plan is `unprotected` *(since v0.6.6, issue #144)*.

## Following, watching, tracing

`tail file` emits the last lines and keeps following by default, so bound it or turn the
follow off:

```text
local://~/tree > tail file app.log --lines 2 | take 2
VALUE
two
three

local://~/tree > tail file app.log --lines 1 --follow false
VALUE
three
```

An unbounded `tail file` into a pipe is refused with the fix in the message (E0801), like every
live stream. Since v0.4 the follow is **inotify-driven**: the kernel says when the file moved,
and a one-second sweep is the fallback for a filesystem inotify cannot watch — and the bound on
how long a log rotation can go unnoticed on a silent one. A file replaced under the tail is
picked up at its new inode; a file that shrinks is read again from its start.

Both ends are bounded *(since v0.7.1)*. The existing lines are read backwards from the end of the
file, at most 128 MiB of them, and a line longer than 1 MiB — in the file or appended while
following — arrives as consecutive values of at most 1 MiB each, with no byte dropped. `tail
file` refuses a device or a socket as `read file` does, so it is the way to reach the end of a
file too large to read whole.

`watch file <path>` (with `--recursive` for a tree) emits `ono.file-event/1` values whose
`source` is now `subscription` rather than `poll`, and the field is still there so you always
know which you got:

```text
local://~/tree > watch file app.log | take 1 | select source | to json
[{"source":"subscription"}]
```

`trace file` shows which processes hold a file open, from `/proc/<pid>/fd`:

```text
local://~ > trace file /dev/null
/dev/null
+-- holder -> process/2079 dbus-daemon
|   +-- parent -> process/2057 systemd
|   |   +-- child -> process/2079 dbus-daemon (already shown)
|   |   +-- child -> process/2080 pipewire
…
```

A file nobody holds traces to a graph with one node and no edges — the graph never invents an
edge. `open file <path>` hands the file to its associated handler (`--with <program>` names
one), and `enter file <path>` makes it the active object so `read file --encoding utf-8` and
`get file` need no path.

As a place in the [spatial interface](Spatial-Navigation), a file lists its `owner` as
`available on request`, and a plain `look` leaves it at that. `follow owner` asks for it *(since
v0.6.4)* and moves to the user that owns the file, as do `follow owner --resolve` and
`near --type user`:

```text
local://~ > jump file//etc/hostname; follow owner; look
root / example   local/user/root

 exits
   groups         1
   processes      unknown — available on request
   files          unsupported — no provider answers for the `files` of a User
```

## Recipes

```text
# the biggest things under a tree
find file /var | where size > 100MiB | sort size desc | take 20 | select path size

# how much space a tree really takes
find file /var/log | each size | reduce ($acc + @) --initial 0B

# what changed in the last day
find file . | where modified > now() - 1d | select path modified

# what changed most recently
find file . | sort modified desc | take 20 | select path modified

# save a report, then read it back as data
get process | select pid name memory | to json | write file procs.json --overwrite
read file procs.json --encoding utf-8 | from json | sort memory desc | take 3

# world-writable regular files (symlinks are always 0777, so exclude them)
find file /etc | where kind == "file" | where mode ~= /[2367]$/ | select path mode

# every symlink and where it points
get dir /etc | where kind == "symlink" | select name target
```

---

Next: [Users, Groups and Environment](Users-Groups-and-Environment), or back to
[Data Transforms](Data-Transforms).
