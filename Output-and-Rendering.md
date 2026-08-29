# Output and Rendering

Ono draws a hard line between what a value *is* and what it *looks like*. Cross that line
deliberately and everything is predictable; expect a table to be an API and you will be sad.

## Where the output is going changes how it looks, never what it is

| Destination | What you get |
|---|---|
| a capable terminal | colour, aligned tables, in-place updates for live views, interactive selection where a command offers it |
| a terminal with `NO_COLOR` set, or `TERM=dumb` | the same layout, no colour |
| a pipe | structured values, no cursor control |
| a file | deterministic bytes |
| a script or `-c` | no hidden terminal interaction, ever |

`NO_COLOR` is honoured whenever it is set, whatever its value — the convention says so, and a
capable terminal does not get to overrule someone who asked for plain output.

The identity line (`Ono-Sendai/0.4.0  local  linux/x86_64`) is printed only when stdin and
stdout are both terminals, and so is the spatial horizon that follows it. Neither appears for
`-c`, for a script, or when output is redirected, which is what makes redirected output
deterministic. The same rule governs `map`: text into a pipe, the full-screen view only at a
real terminal — see [The Map](The-Map).

## The default table

For a stream of records the renderer picks a compact table from the schema's declared default
columns:

```text
local://~ > get process | take 2
PID  NAME      CPU   MEMORY     USER
1    systemd   null  16.88 MiB  ono.user/1 {uid: 0}
2    kthreadd  null  0 B        ono.user/1 {uid: 0}
```

Two things to notice. Semantic scalars render as humans read them — `16.88 MiB`, `2h 00m`,
`2026-08-18 11:00:30 +02:00` — while the underlying value stays exact. And a `ref<…>` renders
as its schema and identity, which is honest but not pretty; reach through it when you want a
name:

```text
get process | take 2 | select pid name {user: user.name}
```

### Truncation is always visible, and a narrow terminal stacks

When the row does not fit, the widest columns give up cells first:

```text
PID  NAME      CPU     MEMORY  USER
  1  systemd  null  17.27 MiB  ono.us...
```

The `...` marks a cell that did not fit. The value behind it is untouched — serialise it, pipe
it, or `inspect` it and you get all of it.

A column is never shortened below eight cells, though. When the terminal is too narrow for
even that — the same query at 30 columns — the renderer switches to stacked records, one
`label value` line per field, nothing cut:

```text
pid    1
name   systemd
cpu    3.1003336389123417
memory 11.60 MiB
user   ono.user/1 {uid: 0}
```

The threshold is the renderer's, not a setting; redirected output is laid out for 80 columns
and never stacks for width.

### Long tables stop at a visible line

A table shows at most `render.table.max_rows` rows (default 1000) and then says how many it left
out:

```text
local://~ > set config render.table.max_rows = 2; get process | take 5
PID  NAME       CPU     MEMORY  USER
  1  systemd   null  17.27 MiB  ono.user/1 {uid: 0}
  2  kthreadd  null        0 B  ono.user/1 {uid: 0}
... 3 more
```

`0` shows every row. Serialisation (`to json`, `to csv`) is never truncated.

## Choosing a rendering yourself

`format` makes the rendering explicit so it can be piped or redirected. It never changes values.

```text
format table        the default, aligned columns
format list         one field per line, for a single record
format tree         nested structure, and how graphs draw
format raw          the value's own compact form
format hex          a hex dump, for bytes
```

```text
local://~ > get process | take 1 | format list
pid    1
name   systemd
cpu    3.1003336389123417

local://~ > get process | take 1 | format raw
ono.process/1 {pid: 1, started: 2026-08-20T14:55:06.25Z}

local://~ > echo hi | format hex
00000000  68 69 0a                                         |hi.|
```

`--columns pid name` overrides the default column set. `--max-rows N` truncates at N with the
same `... N more` line; without it, `format table` reads `render.table.max_rows`.

There is no `format json`. Rendering and serialising are different jobs, and the shell will tell
you so:

```text
local://~ > get process | take 1 | format json
ono: Ono-Sendai-E0201 `format` has no `json`
  `format` knows table, list, tree, raw, hex
```

## Serialising: `to`

```text
get process | take 2 | select pid name | to json
get process | select pid name memory | to csv > procs.csv
get process | take 1 | to yaml
get process | take 1 | to text --field pid
```

`to` writes the **interop** encoding, aimed at a reader that has never heard of Ono:

- a record becomes a plain object of its fields — no `schema`, no `provenance`
- a byte size becomes an integer number of bytes; a percentage and a port become numbers
- durations, timestamps, UUIDs, IPs, regexes and paths become their canonical strings
- bytes and non-UTF-8 paths hex-encode, because JSON has no byte type and losing them is worse
- an integer beyond `i64` or a non-finite float becomes a canonical string — a string you must
  parse beats a number that is wrong
- an error field becomes `{"error": {"code": …, "message": …}}`, so a foreign reader can see
  that a field failed without learning Ono's diagnostics

Which makes `to json` deliberately one-way: `to json | from json` gives you back the data as
plain maps, not the schema identity. That is the cost of an explicit boundary, and it is
cheaper than the alternative.

`--pretty` indents. `--human` emits display forms instead — `{"memory":"17.27 MiB"}` where
the canonical value is `18104320` — for a reader that is a person rather than a program.

## Parsing: `from`

```text
curl -s https://example.com/api | from json | where status == "open"
printf 'a,b\n1,2\n' | from csv
echo 'x: 1' | from yaml
```

`from` knows `json`, `yaml` and `csv`. `--headers` treats a CSV's first row as field names.
There is no `from text`.

## Colours mean something

The theme is restrained and semantic rather than decorative: identifiers, numbers, units, null
values, pipes and prompt segments each get their own token. `null` renders dimmed, which is why
a column of nulls reads as absent rather than as data.

Set `NO_COLOR` to turn it all off, permanently and without argument.

## What you will not find

No progress theatre, no fake scanning, no boot animation, no `ACCESS GRANTED` when a file
listing succeeds, no artificial keystroke delay. If a live table looks alive it is because
processes are dying in it. That is a design rule the project wrote down and stuck to, and it is
the reason none of this can be turned into a screensaver.

---

Next: the target families — [Processes](Processes), [Files](Files),
[Network](Network), [Services](Services), [Storage](Storage),
[Users, Groups and Environment](Users-Groups-and-Environment).
