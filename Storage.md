# Storage

Mounts and filesystems, read from the kernel's own mount table rather than from `df` output.
Two commands work; everything that changes storage is declared only.

| Command | Status | Notes |
|---|---|---|
| `get mount` | works | the mount table with structured options |
| `get filesystem` | works | capacity, mounted or not |
| `get device` | declared | no provider answers `device` |
| `mount filesystem` / `unmount filesystem` | declared | use `mount` / `umount` |
| `watch mount`, `trace mount`, `enter mount` | declared | |
| `set/add/remove/start/stop mount` | declared | |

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

`--mounted` restricts to mounted or unmounted filesystems, and — as with most provider options
in v0.2.0 — it is accepted and ignored. Filter with `where`.

## Devices

```text
local://~ > get device
ono: Ono-Sendai-E0102 no provider answers `device`
```

The target exists in the registry, the schema is written, and no provider answers it in this
build. `lsblk` remains excellent.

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
```

---

Next: [Running Unix Programs](Running-Unix-Programs).
