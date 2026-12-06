# Output and Rendering

Ono draws a hard line between what a value *is* and what it *looks like*. Cross that line
deliberately and everything is predictable; expect a table to be an API and you will be sad.

## Where the output is going changes how it looks, never what it is

A richer terminal draws the same answer better; it never gives a different answer. Ono decides
once, at startup, what the terminal around it can do — whether each stream is a terminal, `TERM`,
`COLORTERM`, the locale and the size the kernel reports — and derives a *profile* from that and
the `render.*` settings *(new in v0.7)*:

| Destination | Profile | What you get |
|---|---|---|
| an interactive terminal that can be driven | rich | colour to the terminal's depth, tables fitted to the width, the guidance region on the second Tab, a progress line for `apply`, the result footer |
| the same terminal with `--plain` or `render.tty = plain` | plain | no colour, nothing repainted in place, every column kept; the line editor (history, Ctrl-R, completion) stays |
| a terminal with `NO_COLOR` set, or `--no-color` | rich, uncoloured | the same fitted layout and every word, with the colour removed |
| `TERM=dumb`, an empty `TERM`, `TERM=unknown`, or no `TERM` at all | dumb | plain and line-oriented: no colour, no cursor movement, ASCII, no completion |
| a pipe or a file | redirected | plain text with no control byte at all; every value, no note, no footer |
| a script or `-c` | the terminal's, not interactive | coloured and fitted if the terminal can do it; no footer, no guidance, no progress unless asked for; no hidden terminal interaction, ever |

`NO_COLOR` counts when it is set and not empty, and it is honoured under `--no-config` too. Since
v0.7 it removes colour and **keeps the layout**; to get the old plain look as well, add `--plain`.
A dumb terminal wins over every override: `--rich`, `render.tty = rich` and `--color=always`
colour nothing and move nothing on it. A missing `TERM` counts as dumb since v0.7.

The identity line (`Ono-Sendai/0.8.0  local  linux/x86_64`) and the spatial horizon that
follows it belong to the interactive shell: they are printed when `ono` starts with standard
input on a terminal. `-c` and scripts never print them, and neither does a session whose input
is piped in, which is what keeps scripted output deterministic. An interactive session whose
output is redirected (`ono > file`) writes its prompt to standard error, so the file holds only
the answers. The same rule governs `map`: text into a pipe, the full-screen view only at a
real terminal — see [The Map](The-Map).

`inspect presentation` shows what was decided — here under `ono -c` at a truecolor terminal,
then through a pipe with `TERM` unset:

```text
$ ono -c 'inspect presentation | select styling stdout color unicode guidance progress'
styling  rich
stdout   terminal
color    truecolor
unicode  true
guidance true
progress off

$ env -u TERM ono -c 'inspect presentation | select styling stdout color unicode guidance progress' | cat
STYLING  STDOUT  COLOR  UNICODE  GUIDANCE  PROGRESS
plain    pipe    none   false    false     off
```

Colour depth follows what the terminal declares: `COLORTERM=truecolor` (or `24bit`) or a `TERM`
ending in `-direct` gives truecolor, a `TERM` containing `256color` gives 256 colours, any other
terminal that is not dumb gives 16. Inside tmux or GNU screen the pane's `TERM` and `COLORTERM`
decide, as anywhere.

## The default table

For a stream of records the renderer picks a compact table from the schema's declared default
columns:

```text
local://~ > get process | take 2
PID  NAME       CPU     MEMORY  USER
  1  systemd   0.3%  17.43 MiB  root
  2  kthreadd  0.0%        0 B  root
2 Process values  result 1 (@-1)
```

The last line is the result footer, below in [Results you can reuse](#results-you-can-reuse).

Two things to notice. Semantic scalars render as humans read them — `17.43 MiB`, `0.3%`,
`2h 00m`, `2026-08-18 11:00:30 +02:00` — while the underlying value stays exact: `cpu` is a
float underneath, and `to json` writes it so. And a `ref<…>` renders as the name it
resolves to: the `USER` column says `root`, while the value in the pipe is still the whole
`ono.user/1` reference, uid and all. `to json` or `format tree` shows it, and a path reaches
into it:

```text
local://~ > get process | take 1 | select pid {uid: user.uid}
pid 1
uid 0
```

One value with more than one field is drawn as a record, labelled by its field names *(new in
v0.7)*; a stream of them is a table.

## Tables at the width you have

A rich terminal fits a table to its width *(new in v0.7)*. The plain profile, a pipe and a file
do not: they keep every column and cut the widest ones.

| Width | Tier | Fields a table starts from |
|---|---|---|
| 80 columns or more | `full` | every field the view shows |
| 60–79 | `compact` | four |
| under 60 | `narrow` | three |

A tier's field set is applied only when the whole table does not fit; a table whose columns fit
is drawn whole at any width. Identity, safety state and outcome columns are never dropped, the
column you last sorted by is kept, and the last line names what was left out, so a narrow table
never looks complete when it is not. At 40 columns:

```text
local://~ > get process | take 2 | select pid name cpu memory command
PID  NAME       CPU
  1  systemd   0.3%
  2  kthreadd  0.0%
hidden at this width: memory, command
local://~ > get process | take 3 | sort memory desc
PID  NAME                       MEMORY
  1  systemd                 17.43 MiB
  2  kthreadd                      0 B
  3  pool_workqueue_release        0 B
hidden at this width: cpu, user
3 Process values  result 2 (@-1)
```

`render.density = compact` asks for the compact field set at any width.

### Truncation is always visible

A value that is cut ends, or is interrupted, by `...`: three ASCII dots in every profile, and
since v0.7 the spatial, temporal and change views mark their cuts the same way. A name or an
identity is cut in the middle, keeping the end that tells two of them apart
(`ono-sendai-0....rch64.tar.gz`). With `--plain` at 60 columns the table keeps every column and
the widest gives up cells:

```text
PID  NAME       CPU     MEMORY  COMMAND
  1  systemd   0.3%  17.43 MiB  [/usr/lib/systemd/systemd...
  2  kthreadd  0.0%        0 B  null
```

The value behind the `...` is untouched — serialise it, pipe it, or `inspect` it and you get all
of it.

Redirected output is laid out for 80 columns, or for the width `COLUMNS` states, and is never
fitted by tier; `COLUMNS=40 ono -c '…' | cat` cuts the widest cells as `--plain` does:

```text
PID  NAME       CPU    MEMORY  COMMAND
  1  systemd   0.3%  17.43...  [/usr/...
  2  kthreadd  0.0%       0 B  null
```

Where two different rows would still read alike, the table gives up its columns and draws each
record as labelled lines, so two objects never draw as one row.

### A preview at a terminal, everything in a pipe or a file

At a terminal, a table or list shows at most `render.table.max_rows` values (default 1000; `0`
shows all) and ends with a note:

```text
local://~ > set config render.table.max_rows = 2; get process | take 5
PID  NAME       CPU     MEMORY  USER
  1  systemd   0.0%  17.43 MiB  root
  2  kthreadd  0.0%        0 B  root
showing 2 of 5 values (3 more hidden from display only)
5 Process values  result 4 (@-1)
```

Only the display left them out: the result still holds all five, and `@-1` reuses all of them.
Since v0.7 a pipe, a file and `ono -c` writing to either get every value and no note, so a file
never looks complete when it is not; a script that relied on the old cut bounds its output with
`take`. Serialisation (`to json`, `to csv`) was never truncated.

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
cpu    0.0%
memory 17.43 MiB
user   root

local://~ > get process | take 1 | format raw
ono.process/1 {pid: 1, started: 2026-12-05T14:18:54.27Z}

local://~ > echo hi | format hex
00000000  68 69 0a                                         |hi.|
```

`--columns pid name` overrides the default column set. `format table` and `format list` are
complete: since v0.7 they no longer read `render.table.max_rows`, and only their own
`--max-rows N` cuts them, with the same `showing N of M values` note. A rendering returned by
`format` is laid out at 80 columns, whatever the terminal's width.

There is no `format json`. Rendering and serialising are different jobs, and the shell will tell
you so:

```text
local://~ > get process | take 1 | format json
ono: error: Ono-Sendai-E0201 type.mismatch `format` has no `json`
  help: `format` knows table, list, tree, raw, hex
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
- control characters stay valid and inert: since v0.7 `to json`, `to json --pretty` and
  `to jsonl` write the C0 controls, DEL, the C1 controls and every Unicode format character
  (U+200B, U+2028/2029, the bidirectional controls) as `\uXXXX` escapes, and the document parses
  back to the same string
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
a column of nulls reads as absent. Every state that matters is also a word — `failed`,
`unknown`, `[PAST?]`, `disconnected`, `UNPROTECTED` — and colour only repeats it, so with
`NO_COLOR` or `--no-color` the text is identical with the colour removed. Since v0.7 notes,
warnings and errors are coloured too where the terminal is, and obey the same switches.

Text that comes from outside — a file name, a process title, a remote host's answer, a plugin's
label — is made inert before it is drawn: a control character, DEL, a C1 control, a bidirectional
override or an invisible format character is shown as an escape *(new in v0.7)*:

```text
$ echo '[{"name":"bell\u0007\u001b[31mred","tag":"a\u007fb\u200bc"}]' > odd.json
$ ono -c 'read file odd.json | from json' | cat
NAME                    TAG
bell\u{7}\u{1b}[31mred  a\u{7f}b\u{200b}c
```

## The controls *(new in v0.7)*

Four flags, each the command-line spelling of a setting:

| Flag | Setting |
|---|---|
| `--plain` | `render.tty = plain` |
| `--rich` | `render.tty = rich` |
| `--no-color` | `render.color = never` |
| `--color=auto\|always\|never` | `render.color` |

`--color=always` still colours a pipe, for a pager that reads colour
(`ono --color=always -c '…' | less -R`). A word the flag does not know is a usage error, status 2:

```text
$ ono --color=sometimes -c true
ono: --color takes one of auto, always, never
try `ono --help`
```

The settings behind them, with their defaults:

| Setting | Values | Default | What it decides |
|---|---|---|---|
| `render.tty` | `auto`, `rich`, `plain` | `auto` | rich where the terminal can be driven, plain where it cannot |
| `render.color` | `auto`, `always`, `never` | `auto` | colour where a person reads a capable terminal |
| `render.unicode` | `auto`, `on`, `off` | `auto` | box glyphs and symbols when the locale is UTF-8 and the terminal not dumb; `off` gives ASCII spellings |
| `render.density` | `normal`, `compact` | `normal` | `compact` shows a rich table's compact field set at any width |
| `render.progress` | `auto`, `on`, `off` | `auto` | the progress line, [below](#progress-jobs-and-programs-that-take-the-terminal) |
| `render.reduced_motion` | `true`, `false` | `false` | progress written once per step, never redrawn |
| `render.table.max_rows` | int | `1000` | how many values a table shows *at a terminal* (`0`: all) |
| `render.result_footer` | `true`, `false` | `true` | the `result N` line after a reusable result |
| `completion.guidance` | `true`, `false` | `true` | the guidance region on the second Tab ([Help and Discovery](Help-and-Discovery#completion)) |

Each is read from a configuration file, its `ONO_*` variable (`ONO_RENDER_TTY=plain`), a flag, or
`set config` at the prompt. Later layers win — configuration file, then environment, then the
command line and `set config` — and `get config` names the layer each value came from.
`NO_COLOR` is the environment layer's `render.color = never`:

```text
$ NO_COLOR=1 ono -c 'get config render.color'
KEY           VALUE  LAYER        SOURCE
render.color  never  environment  null
```

The profile is read again at every prompt, so `set config render.tty = plain` applies from the
next line. Settings change what Ono *draws*: a program Ono starts sees `TERM`, `COLORTERM`,
`COLUMNS`, `LINES` and `NO_COLOR` exactly as the session has them, and nothing about `--plain` or
`render.*`. The whole catalogue is on [Configuration](Configuration).

## Results you can reuse

Every result that had values is retained under a number that is never reused. At an interactive
terminal a result of objects ends with one dim line naming it *(new in v0.7)*:

```text
local://~ > get process 1
pid    1
name   systemd
cpu    0.0%
memory 17.43 MiB
user   root
1 Process value  result 3 (@-1)
```

`result 3` is a label for reading. `@-1` is what you type to reach it now, and the number after
`@-` grows as later commands are retained; `@17` still means item 17 of the current result. The
footer is shown for records of a schema with an identity of their own (processes, files, plans,
jobs), never by `ono -c`, a script, a pipe or a file, and `render.result_footer = false` turns it
off.

A result stays reusable while it is among the last `limits.history_results` (16), within the
`limits.history_bytes_*` limits, and younger than `limits.history_result_age_ms` (one day). After
that a reference to it **fails**; nothing is run again to answer it, and nothing answers `null`:

```text
local://~ > set config limits.history_results = 1; get process 1; get process 1; @-2
...
ono: error: Ono-Sendai-E2001 result.expired `@-2` names result 1 (1 Process value), which has expired: evicted to keep `limits.history_results`
  help: nothing was run again to answer it (v0.7 §17.3); run the command again for its current answer, or raise the limit deliberately
```

A reference to a result that never had values, or before the first one, fails as
`result.not_retained` (E2002). A string under a field the history policy treats as secret
(`password`, `token`, `AWS_SECRET_ACCESS_KEY`, …) is retained as `<redacted>` — the command's own
output is complete — and with `history.exclude_sensitive_results = true` such a result is not
retained at all. The history file (`history.jsonl`) is format 2 since v0.7 and migrates itself;
it holds no value of a result.

## Progress, jobs and programs that take the terminal

### Progress

`apply` — and so `recover`'s plans and `resume plan` — reports how far it is while it runs, on
standard error and only where that is a terminal *(new in v0.7)*: the phase (preparing
protection, applying, verifying), a count of its steps and a running clock, never a percentage,
erased before the result is shown. It belongs to the operation you are waiting for, so a
background job never draws it. `render.progress = auto` draws it at an interactive rich terminal
only; `on` also writes it as plain lines, one when a phase starts and one when it ends, for
`ono -c`, a script, a plain or a dumb terminal; `off` never shows it.

### Jobs

`+N` in the prompt counts the jobs the shell holds, background pipelines included, and says in
words when one is stopped or has failed: `local://~ +3 (1 stopped, 1 failed) >`. A job that ended
unsuccessfully reads `failed`, with its status, in `jobs` and `get job` (since v0.7; v0.6 said
`done`).

### `watch`

At a rich terminal `watch` draws its table in one region updated in place; **Ctrl-C** ends it
without an error line, with status 130. At a plain or dumb terminal it appends the rows that
changed, and a `removed <identity>` line for a row that went away. Off a terminal a live stream
needs a representation or a bound — `watch process | to jsonl`, or `take`.

### External programs

A program you run gets the terminal and its bytes untouched. Before the next prompt Ono puts back
the modes it knows — a visible cursor, normal cursor keys and keypad, mouse and focus reporting
off — after any program that had the terminal. A program that left the terminal in a worse state
can be undone with `set terminal sane` *(new in v0.7)*: it restores the attributes the shell
started with and, at a terminal that can be driven, the main screen, bracketed paste, autowrap,
the character set, insert mode, reverse video and the scroll region. Where the terminal belongs
to another process group it writes nothing and fails with `io.busy`; with no terminal at all it
writes nothing and succeeds.

## Asking how output is drawn *(new in v0.7)*

`inspect presentation` answers, as one record, how the shell draws its standard output: the
profile, whether each stream is a terminal, the width and its tier, the colour, Unicode, guidance
and progress policy, and the settings they came from. Pipe values into it and it adds what was
decided about them — which source chose the view and the fields (`user_projection`,
`command_hint`, `schema` or `fallback`), the columns a narrow terminal keeps, drops or cuts:

```text
$ ono -c 'get process | take 3 | inspect presentation | select view view_source fields fields_source width_tier kept dropped_for_tier cut | format list'
view             table
view_source      fallback
fields           [pid, name, cpu, memory, user]
fields_source    schema
width_tier       full
kept             [pid, name, cpu, memory, user]
dropped_for_tier []
cut              []
```

`--view table` (or `list`, `record`, `tree`, `raw`, `hex`) describes the values as if you had
asked for that view. Asking changes nothing that runs afterwards.

To follow the decisions as they happen, start the shell with `ONO_PRESENTATION_TRACE` naming a
file: each decision — the terminal detected, the profile chosen, a view selected, a renderer
fallback, a guidance request, a resize, an evicted result — is appended as one line of JSON. The
trace holds words, counts and sizes, never a value of a result; it is read from the process
environment only, and it is not a setting.

## What you will not find

No progress theatre, no fake scanning, no boot animation, no `ACCESS GRANTED` when a file
listing succeeds, no artificial keystroke delay. If a live table looks alive it is because
processes are dying in it, and the one progress line Ono draws, `apply`'s, counts steps that
happened. That is a design rule the project wrote down and stuck to, and it is
the reason none of this can be turned into a screensaver.

---

Next: the target families — [Processes](Processes), [Files](Files),
[Network](Network), [Services](Services), [Storage](Storage),
[Users, Groups and Environment](Users-Groups-and-Environment).
