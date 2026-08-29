# Storage

Mounts, filesystems and devices, read from the kernel's own mount table, `/dev` and sysfs rather
than from `df` or `lsblk` output. Every mutation is attempted for real through the syscalls, the
fstab or the mount units — and, unprivileged, every one of them answers a structured refusal.

| Command | Status | Notes |
|---|---|---|
| `get mount` | works | the mount table with structured options |
| `get filesystem` | works | capacity, mounted or not |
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

The selector is a mount point: `get mount /`. Mount options arrive as structured data rather
than as a comma-soup string, which is the entire reason this command exists.

```text
get mount | where read_only == true | select target source
get mount | where filesystem == "tmpfs" | count
get mount / | inspect
```

## Filesystems and capacity

```text
local://~ > get filesystem | take 4
SOURCE     TYPE            SIZE       USED  AVAILABLE  TARGET
tmpfs      tmpfs      12.16 GiB   3.78 MiB  12.15 GiB  /run
/dev/sda2  ext4      124.40 GiB  88.17 GiB  29.87 GiB  /
devtmpfs   devtmpfs   30.37 GiB        0 B  30.37 GiB  /dev
```

This is your `df -h`, except the numbers are byte sizes you can do arithmetic on:

```text
local://~ > get filesystem | select target {used_pct: used / size} | take 3
TARGET  USED_PCT
/run    0.0003034011044176707
/       0.7087556998570583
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
/dev/loop1   block      7      1   66.80 MiB  block
/dev/loop10  block      7     10  401.98 MiB  block

local://~ > get device | where path == "/dev/null"
PATH       KIND  MAJOR  MINOR  SIZE  SUBSYSTEM
/dev/null  char      1      3  null  mem

local://~ > get device | group kind | select key count
KEY    COUNT
char   544
block  25
```

`ono.device/1` is `path`, `kind` (`block` or `char`), `major`, `minor`, `size` (null for a
character device) and `subsystem`. `--kind block|char` restricts the listing. `lsblk` remains
excellent; this is the same sysfs, as data.

## Mounting and unmounting

```text
local://~ > mount filesystem tmpfs /tmp/mnt-case --type tmpfs --option size=1m --read-only
TARGET                           OPERATION             STATUS  CHANGED  DURATION
ono.filesystem/1[tmpfs, /tmp...  ono.filesystem.mount  failed  false       128us

local://~ > unmount filesystem / | to json
[{"changed":false,"error":{"code":"Ono-Sendai-E0302","help":"mounting and unmounting need
CAP_SYS_ADMIN; run this as root, or through a privilege broker the policy admits", …,
"name":"io.permission_denied", …},"operation":"ono.filesystem.unmount","status":"failed",
"target":"ono.mount/1[/] /dev/sda2"}]
```

`mount filesystem <source> <target> [--type] [--option …] [--read-only]` is `mount(2)`, one
`--option` per mount option rather than one joined string; `unmount filesystem <target>` is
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

## Tracing, entering, watching

```text
local://~ > trace mount /
/
+-- backed-by -> /dev/sda2
+-- filesystem -> filesystem/5d6c1406-0b18-4cb7-8f0b-2a6aec04847e
+-- root -> process/5843 dbus-daemon
|   +-- parent -> process/5821 systemd
```

The device behind the mount, its filesystem, and the processes whose root or working directory
is on it (`root`, `cwd`). Propagation peers are promised by the contract and not drawn yet.
`trace mount` takes no `--depth`.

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
STORAGE / PC12-Ubuntu   local/storage

 exits
   filesystems    45
   mounts         64
   devices        25
   directories    unknown — available on request
```

Entering a *directory* moves the place and the working directory together, and the place says
what it is mounted from:

```text
local://~ > enter /etc
local/directory//etc:///etc > look
/etc / PC12-Ubuntu   local/directory//etc

 boundary
   local path     /
   filesystem     ext4
   source         /dev/sda2
   remote         no
```

Entering a process or a socket moves neither, and `PWD` never carries a non-directory place. See
[Spatial Navigation](Spatial-Navigation).

---

Next: [Running Unix Programs](Running-Unix-Programs).
