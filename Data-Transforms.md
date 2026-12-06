# Data Transforms

The verbs that live in the middle of a pipeline. The transforms are expression-mode heads, so
bare field names need no quoting (`to`, `from` and `format` read words, see
[The Language](The-Language)), and all of them run in this build — `tail`, `join` and `diff`
included, with the caveats noted at the bottom.

| Command | Status | What it does |
|---|---|---|
| `where` | works | keep values whose predicate is exactly `true` |
| `select` | works | project fields, or compute new ones |
| `sort` | works | order a finite input by an expression |
| `group` | works | group by an expression, yielding Group records |
| `take` | works | the first N; also how you bound an unbounded stream |
| `skip` | works | drop the first N |
| `each` | works | evaluate an expression or a block per value |
| `reduce` | works | fold a stream into one value |
| `count` | works | how many |
| `measure` | works | count, sum, mean, min, max, stddev in constant state; median and percentiles on request |
| `to` | works | serialise: json, jsonl, yaml, csv, text, bytes |
| `from` | works | parse: json, yaml, csv |
| `format` | works | render explicitly: table, list, tree, raw, hex |
| `view` | works | browse interactively; the picked row becomes `@` |
| `inspect` | works | fields, types, access and provenance |
| `type` | works | the type and schema of a command or value |
| `tail` | works | the last N values; `--follow` keeps an unbounded stream open |
| `join` | works | pair two record streams on a key |
| `diff` | works | what appeared, vanished and changed between two snapshots |

---

## `where`

```text
get process | where memory > 1GiB
get process | where user.name == "root" and state == "sleeping"
get process | where name ~= /postgres|redis/
get process | where pid in [1, 2, 3]
get socket | where state == "listen" | count
```

Keeps a value only when the predicate is exactly `true`; `false` and `null` both exclude it. If
a predicate raises an error, the value is excluded *and* the error is reported — never a quiet
non-match. Values excluded because the answer was unknown are counted, and the count arrives on
stderr after the result:

```text
local://~ > get socket | where state == "listen" | count
note: 9 values excluded because the condition could not be decided on them (spec §10.5)
VALUE
80
```

## `select`

```text
get process | select pid name memory
get process | select pid name {user: user.name}
get process | sort memory desc | take 5 | select name {mib: memory / 1MiB}
```

A bare field path keeps its own name. A record literal renames or computes. You need the record
form more often than you would guess, because two paths that end in the same word collide:

```text
local://~ > get process | select pid name user.name
ono: error: Ono-Sendai-E0202 type.unknown_field ono.selection/1 declares `name` twice
```

## `sort`

```text
get process | sort memory desc
get process | sort memory desc | take 10
get dir /etc | sort size desc | take 5
```

`asc` by default. Without a key, a stream of scalars sorts by its own values:

```text
local://~ > echo '[3,1,2]' | from json | sort desc | to json
[3,2,1]
```

Bounded: it has to see the end of the input.

## `group`

```text
local://~ > get process | group state
KEY       COUNT
sleeping    226
idle         76
running       2
zombie        4
```

Returns Group records, not preformatted headings — so you can keep piping.

## `take` / `skip`

```text
get process | sort memory desc | take 10
get process | sort memory desc | skip 1 | take 5
watch process --every 1s | take 20 | count
```

`take` is streaming and lazy, and it is the standard way to make an unbounded stream finite
enough for `sort`, `count` or `measure --median`.

## `each`

```text
local://~ > get process | take 3 | each name
VALUE
systemd
kthreadd
pool_workqueue_release
```

Evaluates an expression per value with `@` bound to the current one. Handy for pulling a stream
of scalars out of a stream of records before `reduce`.

A block works too, and may hold a whole pipeline:

```text
local://~ > echo "[1,2,3]" | from json | each { @ * 2 } | to json
[2,4,6]

local://~ > get process | take 2 | each { @ | select pid } | to json
[{"pid":1},{"pid":2}]
```

## `reduce`

```text
local://~ > echo "[1,2,3]" | from json | reduce ($acc + @) --initial 0
VALUE
6

local://~ > get process | each memory | reduce ($acc + @) --initial 0B
VALUE
4.58 GiB
```

`$acc` is the accumulator, `@` the current value. `--initial` seeds it; without one the first
value seeds the fold and an empty stream is an error. Note the `0B` in the second example —
`0` is an int and adding an int to a byte size is an incompatible-unit error, which is the type
system doing its job even when it feels pedantic at 2am.

## `count` and `measure`

```text
local://~ > get process | count
VALUE
266

local://~ > get process | take 3 | measure memory
COUNT  SUM        MEAN      MIN  MAX
    3  14.25 MiB  4.75 MiB  0 B  14.25 MiB
```

`measure` yields typed values, not formatted strings — the table is just how they look. It keeps
constant state (since v0.6.3, ADR-0953): count, sum, mean, min, max and stddev need nothing per
value, so `measure` holds no input, no materialization budget applies to it, and on an unbounded
stream it answers after every value with the statistics so far. `median` and `percentiles` are
`null` unless you ask, because asking holds the whole distribution — and then `measure` needs
finite input and stays inside `limits.materialize_items`:

```text
local://~ > get process | take 3 | measure memory | select median percentiles | to json
[{"median":null,"percentiles":null}]
local://~ > get process | take 3 | measure memory --median --percentiles [90, 99] | to json
[{"count":3,"skipped":0,"sum":14946304,"mean":4982101,"median":0,"min":0,"max":14946304,"stddev":7045755.27471708,"percentiles":{"p90":14946304,"p99":14946304}}]
```

`count` answers only at the end, so it refuses an unbounded stream with E0801; put a `take` in
front of it.

## `to` — leaving Ono

```text
to json | to jsonl | to yaml | to csv | to text | to bytes
```

The formats are a closed list, and a misspelt one is refused with the nearest name:

```text
local://~ > get process | to jsn
ono: error: Ono-Sendai-E0201 type.mismatch `to` has no `jsn`
  help: did you mean `to json`?
```

```text
get process | take 2 | select pid name | to json
[{"pid":1,"name":"systemd"},{"pid":2,"name":"kthreadd"}]

get process | take 2 | select pid name | to csv
pid,name
1,systemd
2,kthreadd

get process | take 1 | to text --field pid
1
```

Options: `--pretty`, `--field <name>` for `to text`, and `--human` for display forms instead
of canonical values:

```text
local://~ > get process | take 1 | select memory | to json
[{"memory":14946304}]
local://~ > get process | take 1 | select memory | to json --human
[{"memory":"14.25 MiB"}]
```

Keys follow the schema's field order — for a `select`, the order you wrote. `to json` writes one
array, so it writes when its input ends; on an endless stream it waits forever. **`to jsonl`** is
the streaming serializer (since v0.6.3, ADR-0954): one compact JSON document per value, each on a
line of its own, written and flushed as the value arrives — to the terminal, a file or the next
program. It holds nothing between values, waits for a slow reader, and stops cleanly when the
reader goes away. `--pretty` does not apply to it.

```text
local://~ > get process | take 2 | select pid name | to jsonl
{"pid":1,"name":"systemd"}
{"pid":2,"name":"kthreadd"}
```

`to json` and `to jsonl` write DEL, the C1 controls and every invisible format character (a
zero-width space, a bidirectional control) as `\uXXXX` escapes *(new in v0.7)*, as JSON already
writes the C0 controls; the document parses to the same value:

```text
local://~ > printf '["tab\\u0009 del\\u007f zw\\u200b"]' | from json | to json
["tab\t del\u007f zw\u200b"]
```

Nothing reads JSON Lines back as a stream yet: `from jsonl` does not exist (#288).

What `to` emits is the *interop* encoding: plain fields, no schema id, no provenance block.
`1.20 GiB` becomes the integer `1288490188`, a duration becomes a canonical string, bytes and
non-UTF-8 paths hex-encode, so nothing is lost. That makes `to json` deliberately one-way:
the data survives, the Ono-ness does not. Provenance stays reachable through `inspect`.

## `from` — entering Ono

```text
from json | from yaml | from csv
```

```text
local://~ > printf 'a,b\n1,2\n' | from csv
A  B
1  2

local://~ > echo '[1,2,3]' | from json | count
VALUE
3
```

`--headers` treats the first CSV row as field names. There is no `from text`.

A decimal number in JSON reads as the nearest `f64` (since v0.6.4, ADR-0961), so
`1.04858e132` is held as the number that was sent, and `to json` writes it back as that number.

## `format` — rendering on purpose

```text
format table | format list | format tree | format raw | format hex
```

```text
local://~ > get process | take 1 | format list
pid    1
name   systemd
cpu    0.6%
memory 17.82 MiB
user   root

local://~ > get process | take 1 | format tree
ono.process/1
+-- pid: 1
+-- ppid: null
+-- name: systemd
…
```

`format list` shows the same columns as the table, rendered the same way: a `ref` to a user is
the name it resolves to, and `cpu` is a percentage. `format tree` shows every field with its
full value, references opened up. `format raw` prints the value's own compact form
(`ono.process/1 {pid: 1, started: 2026-10-01T07:02:54.28Z}`), and `format hex` is a hex dump —
of *bytes*, so `echo hi | format hex` works and `get process | format hex` refuses every record
with `type.mismatch: a record has no raw byte form`.

Options: `--columns pid name`, and `--max-rows N`, which truncates visibly:

```text
local://~ > get process | take 3 | format table --max-rows 1
PID  NAME      CPU     MEMORY  USER
  1  systemd  0.3%  17.43 MiB  root
showing 1 of 3 values (2 more hidden from display only)
```

`--max-rows` is the only thing that cuts a `format table` or `format list` *(since v0.7)*:
without it every value is rendered, whatever `render.table.max_rows` says. That setting bounds
only what a terminal shows, and a pipe, a file and `ono -c` get every value; bound those with
`take`. See [Configuration](Configuration) and [Output and Rendering](Output-and-Rendering).
A rendering returned by `format` is laid out at 80 columns, whatever the terminal's width.
`format` never changes the values; it only decides how they look. There is no `format json` —
serialising is `to`'s job, and the error message lists what `format` does know:

```text
local://~ > get process | format json
ono: error: Ono-Sendai-E0201 type.mismatch `format` has no `json`
  help: `format` knows table, list, tree, raw, hex
```

## `view` — browse it

```text
get process | sort memory desc | view table
get link | view table
trace process 1 | view tree
```

Arrows move the cursor, Enter toggles a pane showing the selected object's fields, and leaving
the view keeps the selected row as `@`:

```text
local://~ > get process | view table
local://~ > @ | inspect
```

Ctrl-C leaves the view with status 130 and picks nothing *(since v0.7)*. Selection never changes
pipeline data — the view consumes a stream that has already been produced. Where output is not
a terminal, `view` falls back to the plain rendering of the same values, so a script that
inherits one keeps working and nothing interactive hides in a pipeline.

## `inspect` and `type`

```text
get process | where pid == 1 | inspect
get file /etc/hostname | inspect | select provenance
type get process
let x = 512MiB; $x | type
```

`type` followed by a word asks about a command — `type 512MiB` is read as a program named
`512MiB` and answers `bytes` — so ask about a value by piping it in.

See [Values and Types](Values-and-Types) for what comes back.

---

## `tail`

```text
local://~ > get process | take 5 | tail 2 | select pid name
PID  NAME
4    kworker/R-rcu_gp
5    kworker/R-sync_wq

local://~ > echo "[1,2,3]" | from json | tail 2 | to json
[2,3]
```

The last N values of a stream that ends. `--follow` keeps an unbounded stream open and emits
values as they arrive; on a bounded stream it simply ends when the stream does. This is the
transform — `tail file` and `tail journal` take a target word and follow a source.

## `join`

```text
local://~ > get user | where uid < 2 | join (get group | where gid < 2) --on name --kind outer | select key {l: left.uid} {r: right.gid}
KEY     L  R
root    0  0
daemon  1  1
```

The right side is a `$variable` or a parenthesised pipeline, `--on` names the key read on both
sides, and `--kind` is `inner` (default), `left`, `right` or `outer`. Each row is an
`ono.join/1` record — `key`, `left`, `right` — and deliberately no flat merge, so no
field-collision rule is frozen before a use case justifies one; reach into `left.` and `right.`
with `select`.
The key must exist on both sides: joining processes to sockets `--on pid` fails for
`ono.socket/1`, whose process lives under `socket.process`:

```text
local://~ > get process | take 2 | join (get socket) --on pid
ono: error: Ono-Sendai-E0202 type.unknown_field no field `pid` on this record
  the same error for 901 more values
  target: ono.socket/1 {inode: 8575}
  help: `ono.socket/1` declares no such field
```

## `diff`

```text
local://~ > let before = [{"pid":1,"name":"init"},{"pid":2,"name":"x"}]
local://~ > let now = [{"pid":1,"name":"systemd"},{"pid":3,"name":"y"}]
local://~ > $now | diff $before --identity [pid] | select change key {was: right.name} {now: left.name}
CHANGE   KEY  WAS   NOW
changed  1    init  systemd
added    3    null  y
removed  2    x     null
```

The input is the current state, the right side the snapshot it is compared against. Objects are
matched by the schema's identity (a process is `pid` + `started`) unless `--identity` overrides
it, and each row is an `ono.diff/1` record — `change` (`added`, `removed`, `changed`), `key`,
`left` (the current value), `right` (the previous one). Unchanged objects produce no row.

**The residual limitation:** v0.3 reported *every* object as `changed` when two provider
snapshots were compared. That is fixed — `get user | diff (get user)` and
`get group | diff (get group)` are now `[]`. What is left is narrower and worth knowing: where
several objects share a **degenerate identity**, `diff` matches them against each other and
reports a spurious `changed` or `removed`.

```text
local://~ > get user | diff (get user) | count
VALUE
0
local://~ > get filesystem | diff (get filesystem) | count
VALUE
10
local://~ > get filesystem | diff (get filesystem) | select change key
CHANGE   KEY
changed  [null, tmpfs]
changed  [null, tmpfs]
changed  [null, none]
changed  [null, none]
changed  [null, tmpfs]
removed  [null, tmpfs]
removed  [null, tmpfs]
removed  [null, none]
removed  [null, none]
removed  [null, tmpfs]
```

Those rows are anonymous filesystems — `tmpfs` mounts and the `none`-source ones — which have
no uuid and no distinguishing source, so they collide. Since v0.6.4 `get filesystem` answers
once per superblock, so two tmpfs mounts are two rows that share one degenerate identity, and
there are more such pairs to collide than before. The same happens for two mounts sharing a
target (`/proc/sys/fs/binfmt_misc` is mounted by both `systemd-1` and `binfmt_misc`). Where the
schema's identity really identifies the object, `diff` is quiet. Where it does not, read `left`
and `right` before believing a `changed` row.

Note that `tail`, `join` and `diff` are also ordinary Unix programs, and the binding rule in
[Pipelines](Pipelines) means `cat file | tail -5` still runs `/usr/bin/tail` perfectly well:
the transform binds only where a stream of objects reaches it.

---

Next: [Output and Rendering](Output-and-Rendering).
