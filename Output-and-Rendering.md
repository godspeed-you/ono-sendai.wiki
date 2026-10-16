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

The identity line (`Ono-Sendai/0.6.3  local  linux/x86_64`) and the spatial horizon that
follows it belong to the interactive shell: they are printed when `ono` starts with standard
input on a terminal. `-c` and scripts never print them, and neither does a session whose input
is piped in, which is what keeps scripted output deterministic. The same rule governs `map`: text into a pipe, the full-screen view only at a
real terminal — see [The Map](The-Map).

## The default table

For a stream of records the renderer picks a compact table from the schema's declared default
columns:

```text
local://~ > get process | take 2
PID  NAME       CPU     MEMORY  USER
  1  systemd   0.6%  17.82 MiB  root
  2  kthreadd  0.0%        0 B  root
```

Two things to notice. Semantic scalars render as humans read them — `17.82 MiB`, `0.6%`,
`2h 00m`, `2026-08-18 11:00:30 +02:00` — while the underlying value stays exact: `cpu` is the
float `0.5952…` underneath, and `to json` writes it so. And a `ref<…>` renders as the name it
resolves to: the `USER` column says `root`, while the value in the pipe is still the whole
`ono.user/1` reference, uid and all. `to json` or `format tree` shows it, and a path reaches
into it:

```text
local://~ > get process | take 1 | select pid {uid: user.uid}
PID  UID
  1  0
```

### Truncation is always visible, and a narrow terminal stacks

When the row does not fit, the widest columns give up cells first:

```text
local://~ > get process | take 1 | select pid name cpu memory command
PID  NAME      CPU    MEMORY  COMMAND
  1  systemd  0.6%  17.82...  [/usr...
```

The `...` marks a cell that did not fit. The value behind it is untouched — serialise it, pipe
it, or `inspect` it and you get all of it.

A column is never shortened below eight cells, though. When the terminal is too narrow for
even that — `get process | take 1` at 30 columns — the renderer switches to stacked records,
one `label value` line per field, each value with the whole line to itself:

```text
pid    1
name   systemd
cpu    0.6%
memory 17.82 MiB
user   root
```

A value longer than the line still ends in a visible `...`.

The threshold is the renderer's, not a setting; redirected output is laid out for 80 columns
and never stacks for width.

### Long tables stop at a visible line

A table shows at most `render.table.max_rows` rows (default 1000) and then says how many it left
out:

```text
local://~ > set config render.table.max_rows = 2; get process | take 5
PID  NAME       CPU     MEMORY  USER
  1  systemd   0.6%  17.82 MiB  root
  2  kthreadd  0.0%        0 B  root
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
cpu    0.6%
memory 17.82 MiB
user   root

local://~ > get process | take 1 | format raw
ono.process/1 {pid: 1, started: 2026-10-01T07:02:54.28Z}

local://~ > echo hi | format hex
00000000  68 69 0a                                         |hi.|
```

`--columns pid name` overrides the default column set. `--max-rows N` truncates at N with the
same `... N more` line; without it, `format table` reads `render.table.max_rows`.

There is no `format json`. Rendering and serialising are different jobs, and the shell will tell
you so:

```text
local://~ > get process | take 1 | format json
ono: Ono-Sendai-E0201 type.mismatch `format` has no `json`
  `format` knows table, list, tree, raw, hex
```

## Serialising: `to`

```text
get process | take 2 | select pid name | to json
get process | take 2 | select pid name | to jsonl
get process | select pid name memory | to csv > procs.csv
get process | take 1 | to yaml
get process | take 1 | to text --field pid
watch process --every 1s | to jsonl > events.jsonl
```

The formats are `json`, `jsonl`, `yaml`, `csv`, `text` and `bytes`, a closed list; a misspelt
format is refused, naming the nearest one.

`to` writes the **interop** encoding, aimed at a reader that has never heard of Ono:

- a record becomes a plain object of its fields, in the order the schema declares them — no
  `schema`, no `provenance`
- a reference becomes the object it refers to, as far as it was resolved — `"user":{"uid":0,"name":"root",…}`
- a byte size becomes an integer number of bytes; a percentage and a port become numbers
- durations, timestamps, UUIDs, IPs, regexes and paths become their canonical strings
- bytes and non-UTF-8 paths hex-encode, because JSON has no byte type and losing them is worse
- an integer beyond `i64` or a non-finite float becomes a canonical string — a string you must
  parse beats a number that is wrong
- an error field becomes the error itself, flat:
  `"cwd":{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission","message":"/proc/1/cwd: Permission denied (os error 13)",…}`,
  so a foreign reader can see that a field failed and why

Which makes `to json` deliberately one-way: `to json | from json` gives you back the data as
plain maps, and the schema identity stays behind. That is the cost of an explicit boundary, and it is
cheaper than the alternative.

`--pretty` indents. `--human` emits display forms — `{"memory":"14.25 MiB"}` where the
canonical value is `14946304` — for a reader who is a person.

Every format but one is a single document for the whole stream, written when the stream ends:
`to json` is one array. **`to jsonl`** is the streaming one (since v0.6.3, ADR-0954): each value
becomes one compact JSON document on a line of its own, in the same encoding `to json` gives it
inside the array, and the line is written and flushed as the value arrives. It takes an unbounded
stream, holds nothing between values, waits for a slow reader and buffers nothing for it, and
stops when the reader goes away — a redirected line whose reader leaves ends with status 141.
`--pretty` does not apply to it. In front of an endless stream, use `to jsonl`; `to json` there
never writes.

## Parsing: `from`

```text
curl -s https://example.com/api | from json | where status == "open"
printf 'a,b\n1,2\n' | from csv
echo 'x: 1' | from yaml
```

`from` knows `json`, `yaml` and `csv`. `--headers` treats a CSV's first row as field names.
There is no `from text`.

## Colours mean something

The theme is restrained and semantic: identifiers, numbers, units, null
values, pipes and prompt segments each get their own token. `null` renders dimmed, which is why
a column of nulls reads as absent.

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
