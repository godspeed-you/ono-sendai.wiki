# Values and Types

The whole point of Ono is that a process stays a process all the way down the pipe. This page
is what "stays a process" actually means.

## The value model

```text
null  bool  int  float  decimal  string  bytes  path
timestamp  duration  bytesize  regex  uuid  ip  ipnetwork  port
list<T>  map<K,V>  record  stream<T>  enum  error
```

Semantic scalars matter more than they look. `512MiB`, `10s`, `192.0.2.4` and `/etc/passwd`
are not four strings that happen to be spelled differently — they compare, sort and render
according to what they are.

```text
local://~ > let b = 512MiB
local://~ > $b
VALUE
512.00 MiB

local://~ > let d = 2h
local://~ > $d
VALUE
2h 00m
```

(Note that `echo $d` prints `7200000000000ns`: `echo` is a words-mode program and gets the
canonical string. The renderer's friendly form is for values that reach the *renderer*.)

## Records and schemas

A record is a map with a stable schema and a semantic type name. `get process` produces
`ono.process/1`:

| Field | Type | Notes |
|---|---|---|
| `pid` | `int` | required |
| `ppid` | `int?` | null for init, or when the parent is not visible |
| `name` | `string` | required |
| `command` | `list<string>?` | the full argv |
| `executable` | `path?` | null when the link is unreadable |
| `user` / `group` | `ref<ono.user/1>` / `ref<ono.group/1>` | keeps the numeric id when the name will not resolve |
| `state` | `enum` | `running sleeping disk-sleep stopped tracing-stop zombie dead idle unknown` |
| `cpu` | `float` (percent) | the share over `cpu_window` — the process's lifetime for `get process` |
| `memory` / `virtual_mem` | `bytesize?` | RSS and VSZ |
| `threads` | `int?` | |
| `started` | `timestamp?` | part of the identity |
| `start_ticks` | `int?` | the kernel's start time in clock ticks since boot; it does not move when the wall clock is stepped (since v0.6.4) |
| `cwd` | `path?` | null when not readable by you |
| `service` | `ref<ono.service/1>?` | null when the process belongs to none |
| `container` | `ref<ono.container/1>?` | null outside a container, and for a rootless container's processes (since v0.7.1) |

`type` tells you a schema without you having to look it up:

```text
local://~ > type get process
TYPE                   SCHEMA         FIELDS
stream<ono.process/1>  ono.process/1  [{name: pid, type: int, nullable: false...
```

The answer is an `ono.type-info/1` record (since v0.6.3); `subject` names what was asked about
and reaches the screen through `select subject` or `to json`.

Field access is what you would hope:

```text
get process | where user.name == "root" | count
get socket --listening | select local.port state
```

### Identity is not the same as the display name

Every schema declares which fields *are* the object. A process is `(pid, started)`, so a
recycled pid is a different object rather than the same one behaving strangely. A file is
`(device, inode)` — the path is a reference, the inode is identity.

```text
local://~ > get file /etc/hostname | inspect | select identity schema
IDENTITY                      SCHEMA
{device: 8:2, inode: 527071}  ono.file/1
```

This is what makes `watch` able to update a row in place honestly. See
[Live Watching](Live-Watching).

## Provenance travels with the value

```text
local://~ > get file /etc/hostname | inspect | select provenance | to json --pretty
[
  {
    "provenance": {
      "provider": "linux.fs",
      "observed": "2026-10-05T06:52:23.81934264Z",
      "source": "/etc/hostname",
      "link": "local",
      "schema": "ono.file/1",
      "confidence": null
    }
  }
]
```

Which provider answered, when it looked, what it read, and whether the value crossed a remote
link. Not a debugging aid bolted on the side — part of the value, all the way through the pipe.
JSON keys come out in the order the schema declares them, so two runs diff cleanly.

A value read from the past keeps its schema unchanged: a process reconstructed with
`get process --at -1h` is an `ono.process/1` like any other, and its temporal metadata —
the instant it describes, the coverage, the sources that support it and any gaps — rides beside
the fields under the extension key `ono.temporal`, where `inspect` shows it.
[Time and History](Time-and-History) covers where that evidence comes from.

## `inspect` is the honest view

```text
get process | where pid == 1 | inspect
```

For every field you get name, type, value **and access**: `known`, `unknown`, or an error.
That third case is the whole reason the value model exists:

```text
local://~ > get process | where pid == 1 | inspect | to json
… {"name":"ppid","type":"int","access":"unknown","value":null} …
… {"name":"memory","type":"bytesize","access":"known","value":18685952} …
… {"name":"cwd","type":"path","access":"failed","value":{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission","message":"/proc/1/cwd: Permission denied (os error 13)", …}} …
```

"I could not read this" and "this is zero" are different facts, and Ono refuses to blur them.

## Null, and the three kinds of absence

| Situation | What you get |
|---|---|
| the field is not in the schema | `type.unknown_field` **before anything runs** |
| the field exists, the value is unknown | `null` |
| the field could not be read | an `Error` value in that field |

Comparisons involving `null` are three-valued: `null > 20` is `null`, not `false`. `and`, `or`
and `not` follow Kleene logic, so `null and false` is `false`.

One deliberate exception, because everyone writes it: `x == null` and `x != null` are ordinary
true/false identity tests.

`where` keeps a value only when the predicate is exactly `true`, and it tells you how many it
set aside because the answer was unknown:

```text
local://~ > get process | where ppid > 100 | count
VALUE
100
note: 2 values excluded because the condition could not be decided on them (spec §10.5)
local://~ > get process | where ppid == null | count
VALUE
2
```

The note goes to stderr, so it never mixes into piped data. And an error in a predicate
excludes the value **and** reports the error; it never quietly counts as "no match". Conflating "I am not allowed to see this process's memory" with "this
process is small" is exactly the ambiguity this shell exists to remove.

## Tables are a rendering, never a value

```text
local://~ > get process | where pid in [1, 2] | select pid name cpu memory user
PID  NAME       CPU     MEMORY  USER
  1  systemd   0.0%  17.43 MiB  root
  2  kthreadd  0.0%        0 B  root
```

Column widths, ordering and truncation never leak into pipeline semantics. At a terminal
narrower than 80 columns a table that does not fit starts from four fields, under 60 from three,
and its last line names what was left out (`hidden at this width: …`); identity, safety state
and outcome columns stay *(since v0.7)*. A single object is drawn as a record labelled by its
field names. Piped, the same stream renders as plain deterministic values with every column —
identical data, different number of characters. Truncation is always visible as `...`, and
copying or serialising still gives you the whole value. Text from outside is drawn inert: a
control character, DEL or an invisible format character in a file name, a process name or any
other value appears as a visible escape such as `\u{1b}` *(since v0.7)*, and the value itself
keeps its bytes. See
[Output and Rendering](Output-and-Rendering).

Two consequences worth knowing:

- A `ref<…>` renders as the name it resolves to — `root` above — and the reference itself
  stays whole: `to json` writes the full `{"uid":0,"name":"root",…}`. Reach through it with a
  path when you want one field of it: `select pid name {user: user.name}`.
- `select pid name user.name` fails with *"declares `name` twice"* — `user.name` projects onto
  the field name `name`, which collides. The record literal above is the fix, and it is also
  how you compute:

```text
get process | sort memory desc | take 5 | select name {mib: memory / 1MiB}
```

## Timestamps, `now()` and time arithmetic

`2026-01-01T00:00:00Z` is a timestamp literal, `now()` is one too, and a duration added to or
subtracted from either is a timestamp — so the specification's `where modified < now() - 7d`
runs as written:

```text
local://~ > echo (now())
2026-12-06T13:42:24.688770145Z
local://~ > get file /etc/hostname | where modified < now() - 7d | select path
PATH
/etc/hostname
local://~ > get file /etc/hostname | where modified > 2026-01-01T00:00:00Z | select path modified
PATH           MODIFIED
/etc/hostname  2026-08-18 11:00:30 +02:00
```

Two built-ins save the arithmetic: `age(t)` is how long ago an instant was, and
`between(t, from, to)` asks whether it falls inside a window, both ends included.

```text
local://~ > get file /etc/hostname | each (age(modified))
VALUE
47d 21h
```

A string still will not compare against a timestamp; spell the literal. Sorting by time works
as it always did:

```text
find file /var/log | sort modified desc | take 20 | select path modified
get process | sort started desc | take 10 | select pid name started
```

## Schema evolution, briefly

Adding an optional field is backward compatible. Adding a required one, renaming, removing, or
changing what a unit means is a new schema version — hence the `/1` in `ono.process/1`. The
project's gate fails a provider that emits anything outside the schema it advertises, which is
why you can write `where state == "zombie"` and trust the enum.

---

Next: [Pipelines](Pipelines) for how these values move, or
[Data Transforms](Data-Transforms) for what you can do to them.
