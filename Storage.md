# Storage

Mounts, filesystems and devices, read from the kernel's own mount table, `/dev` and sysfs, with
no `df` or `lsblk` output in between. (Those two, and `findmnt`, have adapters of their own when
you type them: `df | where available < 10GiB` answers `ono.filesystem/1` records; see
[External Command Adapters](External-Command-Adapters).) Every mutation is attempted for real through the syscalls, the
fstab or the mount units — and, unprivileged, every one of them answers a structured refusal.

| Command | Status | Notes |
|---|---|---|
| `get mount` | works | the mount table with structured options |
| `get filesystem` | works | capacity, mounted or not; one row per superblock |
| `get device` | works | block and character devices from `/dev` and sysfs |
| `mount filesystem` / `unmount filesystem` | works | `mount(2)` / `umount2(2)`, need `CAP_SYS_ADMIN` |
| `set mount` | works | remount, needs privilege |
| `add mount` / `remove mount` | works | persistent definitions, need privilege |
| `start mount` / `stop mount` | works | mount units through the service manager |
| `watch mount`, `trace mount`, `enter mount` | works | |

## Mounts

```text
local://~ > get mount | take 4
TARGET    SOURCE     FILESYSTEM  READ_ONLY
/run      tmpfs      tmpfs       false
/         /dev/sda2  ext4        false
/dev      devtmpfs   devtmpfs    false
/dev/shm  tmpfs      tmpfs       false
```

The selector is a mount point: `get mount /`. Mount options arrive as structured data, never as
a comma-soup string, which is the entire reason this command exists.

The mount table is read as the kernel writes it, as bytes *(since v0.7.1)*: a mount point whose
name is not UTF-8 keeps its exact bytes in `target`, and the other mounts read as usual.

```text
get mount | where read_only == true | select target source
get mount | where filesystem == "tmpfs" | count
get mount / | inspect
```

## Filesystems and capacity

```text
local://~ > get filesystem | take 3
SOURCE     TYPE            SIZE        USED   AVAILABLE  TARGET
tmpfs      tmpfs      12.16 GiB    1.84 MiB   12.16 GiB  /run
/dev/sda2  ext4      392.12 GiB  155.05 GiB  219.83 GiB  /
devtmpfs   devtmpfs   30.37 GiB         0 B   30.37 GiB  /dev
```

A filesystem is a superblock, and `get filesystem` answers once per superblock *(since v0.6.4)*:
a bind mount of one filesystem at two points is one row, and two `tmpfs` mounts are two rows,
because each has a superblock of its own. The count matches what the mount table's device
numbers say.

This is your `df -h`, except the numbers are byte sizes you can do arithmetic on:

```text
local://~ > get filesystem | select target {used_pct: used / size} | take 3
TARGET  USED_PCT
/run    0.00014809250887221594
/       0.3954202462824774
/dev    0
```

Dividing a byte size by a byte size gives a ratio, correctly. Multiply by `100` if you want it
to look like a percentage — there is no formatting helper for that yet.

```text
get filesystem | where available < 5GiB | select target available size
get filesystem | where type == "ext4" | select source target size
get filesystem | each used | reduce ($acc + @) --initial 0B
```

Watch out for the pseudo-filesystems: plenty of them report a size of zero, so
`used / size` will hand you a division-by-zero error unless you filter first with
`where size > 0B`. Unreadable mounts also report `io.permission_denied` on the error channel
while the rest of the stream carries on — which is the intended behaviour, just noisy on a
machine full of container overlays.

`--mounted true` / `--mounted false` restricts to mounted or unmounted filesystems, and is
honoured: an unmounted filesystem has no `target`, a mounted one always has.

## Devices

```text
local://~ > get device --kind block | take 3
PATH         KIND   MAJOR  MINOR        SIZE  SUBSYSTEM
/dev/loop0   block      7      0    4.00 KiB  block
/dev/loop1   block      7      1   66.79 MiB  block
/dev/loop10  block      7     10  616.03 MiB  block

local://~ > get device | where path == "/dev/null"
PATH       KIND  MAJOR  MINOR  SIZE  SUBSYSTEM
/dev/null  char      1      3  null  mem

local://~ > get device | group kind | select key count
KEY    COUNT
char     189
block     27
```

`ono.device/1` is `path`, `kind` (`block` or `char`), `major`, `minor`, `size` (null for a
character device) and `subsystem`. `--kind block|char` restricts the listing. `lsblk` remains
excellent; this is the same sysfs, as data.

## Mounting and unmounting

```text
local://~ > mount filesystem tmpfs /tmp/mnt-case --type tmpfs --option size=1m --read-only
TARGET                           OPERATION             STATUS  CHANGED  DURATION
ono.filesystem/1[tmpfs, /tmp...  ono.filesystem.mount  failed  false       193us

local://~ > unmount filesystem / | to json
[{"target":"ono.mount/1[/]","operation":"ono.filesystem.unmount","status":"failed","changed":false,
"message":"/: Operation not permitted","error":{"code":"Ono-Sendai-E0302","name":"io.permission_denied", …}, …}]
```

(One line of JSON, shortened and wrapped here.)

`mount filesystem <source> <target> [--type] [--option …] [--read-only]` is `mount(2)`, one
`--option` per mount option, never one joined string; `unmount filesystem <target>` is
`umount2(2)`, and takes the mount through the pipeline too (`get mount / | unmount filesystem`).
Both need `CAP_SYS_ADMIN`, so as an ordinary user each answers one `failed` row with
`io.permission_denied` and exit status 1 — that refusal is what the acceptance suite proves; the
privileged success path is not exercised there. A directory that is no mount point is
`io.not_found`: "nothing is mounted at /tmp/mnt-case".

The remaining verbs follow the same shape and refuse the same way unprivileged:

```text
set mount / --read-only                     # remount with different options
add mount tmpfs /tmp/mnt-case --type tmpfs  # a persistent definition
remove mount /                              # remove a persistent definition
start mount /                               # activate a mount unit
stop mount /                                # deactivate one
```

## Planning a storage change, and the way back

Every one of those commands can be planned first — `plan` in front of it reads the targets,
works out what the change would touch and which recovery points could cover it, and changes
nothing:

```text
local://~ > plan set mount / --read-only
PLAN / bfae  rev 1  sealed

intent
  set mount / --read-only

targets
  /

planned
   1  ~ set mount / --read-only  mount:/

impact
  direct        /
  related       1 direct dependent
  unknown       ? its `filesystem`

protection
  PARTIALLY_PROTECTED ½

  by domain
    application-persistent  preserve-exact    UNPROTECTED    !
    kernel-runtime          restore-semantic  COMPENSATABLE  ⇝
…
verification
  mount / exists

approval
  none required

PLAN NOT EXECUTED
```

Protection is decided per domain. A remount is COMPENSATABLE in the kernel — remounting with
the old options puts it back — while the data the applications write in the meantime is not
covered. On ZFS and Btrfs, Ono has recovery providers that take a snapshot of the dataset or
subvolume a plan touches before `apply` runs; elsewhere, a file the plan would change is copied
into Ono's own recovery store. Three caveats come with it: a snapshot lives on the pool it
protects and is no backup; a snapshot of a parent dataset covers no child dataset; and a Btrfs
snapshot is not recursive across nested subvolumes, so Ono takes one per subvolume.
`get recovery` lists the recovery points that exist, `inspect recovery <id>` says what one holds
and what restoring it would need, and `recover <plan>` plans the way back.
[Changing Things](Changing-Things) has the full cycle.

## Tracing, entering, watching

```text
local://~ > trace mount /
/
+-- backed-by -> /dev/sda2
+-- filesystem -> filesystem/5d6c1406-0b18-4cb7-8f0b-2a6aec04847e
+-- root -> process/2079 dbus-daemon
|   +-- parent -> process/2057 systemd
|   |   +-- child -> process/2079 dbus-daemon (already shown)
…
```

The device behind the mount, its filesystem, the processes whose root or working directory is on
it (`root`, `cwd`), and its propagation peers: a `peer` edge to every other mount in the same
`shared:N` group of the mount table, with the group number on the edge. A private mount has no
peers and draws none. `trace mount` takes no `--depth`.

```text
local://~ > enter mount /
local://mount// > get mount | select target filesystem
TARGET  FILESYSTEM
/       ext4
local://mount// > watch mount | take 1 | select kind source | to json
[{"kind":"snapshot","source":"poll"}]
```

`watch mount` polls the mount table (no `--every` option; the interval is the runtime's
default) and each event carries the `mount` record. See [Live Watching](Live-Watching).

## Recipes

```text
# which filesystem is about to ruin my evening
get filesystem | where available < 5GiB | select target available size

# how full is everything, sorted by pain
get filesystem | where size > 0B | select target {pct: used / size} | sort pct desc

# anything mounted read-only that should not be
get mount | where read_only == true | select target source filesystem

# every tmpfs and what it costs
get filesystem | where type == "tmpfs" | select target size used

# the block devices and their sizes
get device --kind block | where size != null | select path size

# what is on this mount
trace mount /
```

## Storage as a place

```text
local://~ > enter storage; look
STORAGE / example   local/storage

 exits
   filesystems    50
   mounts         53
   devices        27
   directories    unknown — available on request

 55 more neighbours not shown — `near` lists them
```

Entering a *directory* moves the place and the working directory together, and the place says
what it is mounted from:

```text
local://~ > enter /etc
local/directory//etc:///etc > look
/etc / example   local/directory//etc

 boundary
   local path     /
   filesystem     ext4
   source         /dev/sda2
   remote         no

 exits
   children       241
   mount          1
   openers        unknown — available on request
   owner          unknown — available on request

 233 more neighbours not shown — `near` lists them
```

`owner unknown — available on request` means what it says *(since v0.6.4, issue #206)*: a plain
`look` does not read the account database for it, and `follow owner` (or `near --type user`) asks
and moves to the user that owns the directory, `root` here.

Entering a process or a socket moves neither, and `PWD` never carries a non-directory place. See
[Spatial Navigation](Spatial-Navigation).

---

Next: [Running Unix Programs](Running-Unix-Programs).
