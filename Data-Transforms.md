# Data Transforms

The verbs that live in the middle of a pipeline. All of them are expression-mode heads, so bare
field names need no quoting, and all of them work in v0.2.0 except the three noted at the
bottom.

| Command | Status | What it does |
|---|---|---|
| `where` | works | keep values whose predicate is exactly `true` |
| `select` | works | project fields, or compute new ones |
| `sort` | works | order a finite input by an expression |
| `group` | works | group by an expression, yielding Group records |
| `take` | works | the first N; also how you bound an unbounded stream |
| `skip` | works | drop the first N |
| `each` | works (expression only) | evaluate an expression per value |
| `reduce` | works | fold a stream into one value |
| `count` | works | how many |
| `measure` | works | count, sum, mean, min, max |
| `to` | works | serialise: json, yaml, csv, text, bytes |
| `from` | works | parse: json, yaml, csv |
| `format` | works | render explicitly: table, list, tree, raw, hex |
| `view` | works | browse interactively; the picked row becomes `@` |
| `inspect` | works | fields, types, access and provenance |
| `type` | works | the type and schema of a command or value |
| `tail` | declared | follow append-oriented content |
| `join` | declared | relational join |
| `diff` | declared | compare values or state |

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
non-match.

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
ono: Ono-Sendai-E0202 ono.selection/1 declares `name` twice
```

## `sort`

```text
get process | sort memory desc
get process | sort memory desc | take 10
get dir /etc | sort size desc | take 5
```

`asc` by default. Needs a key — a stream of bare scalars will not sort itself in v0.2.0:

```text
local://~ > get process | sort
ono: Ono-Sendai-E0201 `sort` needs an expression for `key`, and none was given
```

Bounded: it has to see the end of the input.

## `group`

```text
local://~ > get process | group state
KEY       COUNT
sleeping    364
idle         74
running       2
```

Returns Group records, not preformatted headings — so you can keep piping.

## `take` / `skip`

```text
get process | sort memory desc | take 10
get process | sort memory desc | skip 1 | take 5
watch process --every 1s | take 20 | count
```

`take` is streaming and lazy, and it is the standard way to make an unbounded stream finite
enough for `sort`, `count` or `measure`.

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

**Blocks do not work here in v0.2.0.** `each { restart service @ }` reports
`Ono-Sendai-E0402 a block has to be run, and running one is the evaluator's job`. Use an
expression, or drive the loop from a `for` statement.

## `reduce`

```text
local://~ > echo "[1,2,3]" | from json | reduce ($acc + @) --initial 0
VALUE
6

local://~ > get process | each memory | reduce ($acc + @) --initial 0B
VALUE
18.45 GiB
```

`$acc` is the accumulator, `@` the current value. `--initial` seeds it; without one the first
value seeds the fold and an empty stream is an error. Note the `0B` in the second example —
`0` is an int and adding an int to a byte size is an incompatible-unit error, which is the type
system doing its job even when it feels pedantic at 2am.

## `count` and `measure`

```text
local://~ > get process | count
VALUE
439

local://~ > get process | take 3 | measure memory
COUNT  SUM        MEAN      MIN  MAX
    3  16.88 MiB  5.63 MiB  0 B  16.88 MiB
```

`measure` yields typed values, not formatted strings — the table is just how they look.

## `to` — leaving Ono

```text
to json | to yaml | to csv | to text | to bytes
```

```text
get process | take 2 | select pid name | to json
[{"name":"systemd","pid":1},{"name":"kthreadd","pid":2}]

get process | take 2 | select pid name | to csv
pid,name
1,systemd
2,kthreadd

get process | take 1 | to text --field pid
1
```

Options: `--pretty` (works), `--field <name>` for `to text` (works), `--human` for display
forms like `1.2 GiB` (**declared but ignored in v0.2.0** — you get canonical values).

What `to` emits is the *interop* encoding: plain fields, no schema id, no provenance block.
`1.20 GiB` becomes the integer `1288490188`, a duration becomes a canonical string, bytes and
non-UTF-8 paths hex-encode rather than being lost. That makes `to json` deliberately one-way:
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

`--headers` treats the first CSV row as field names. There is no `from text` in v0.2.0.

## `format` — rendering on purpose

```text
format table | format list | format tree | format raw | format hex
```

```text
local://~ > get process | take 1 | format list
pid    1
name   systemd
cpu    null

local://~ > get process | take 1 | format tree
ono.process/1
+-- pid: 1
+-- ppid: null
```

`format raw` prints the value's own compact form (`ono.process/1 {pid: 1, started: …}`), and
`format hex` is a hex dump — of *bytes*, so `echo hi | format hex` works and
`get process | format hex` correctly refuses.

Options: `--columns pid name` (works), `--max-rows 20` (**declared but ignored in v0.2.0**).
`format` never changes the values; it only decides how they look. There is no `format json` —
serialising is `to`'s job, and the error message says so.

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

Selection never changes pipeline data — the view consumes a stream that has already been
produced. Where output is not a terminal, `view` falls back to the plain rendering of the same
values, so a script that inherits one keeps working and nothing interactive hides in a pipeline.

## `inspect` and `type`

```text
get process | where pid == 1 | inspect
get file /etc/hostname | inspect | select provenance
type get process
type 512MiB
```

See [Values and Types](Values-and-Types) for what comes back.

---

## The three that are declared only

`tail`, `join` and `diff` are in the registry with full contracts, and this build implements
none of them:

```text
local://~ > get process | take 2 | join pid
ono: Ono-Sendai-E0101 `ono.data.join` is declared but this build implements nothing for it
```

Note that `tail` and `join` are also ordinary Unix programs, and the binding rule in
[Pipelines](Pipelines) means `cat file | tail -5` still runs `/usr/bin/tail` perfectly well.
Only the object-stream versions are missing.

---

Next: [Output and Rendering](Output-and-Rendering).
