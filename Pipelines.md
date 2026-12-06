# Pipelines

A pipeline in Ono is two things wearing one coat: an object pipeline where values keep their
shape, and an ordinary Unix pipeline where bytes flow between children. The interesting part is
the seam.

## Native stages

```text
get process | where memory > 1GiB | sort memory desc | take 10
```

Values move through bounded asynchronous channels with real backpressure. A slow consumer slows
the producer down instead of letting an infinite stream eat your RAM.

A `where` directly after a producer can be answered partly at the source *(new in v0.6.4)*. A
provider declares which fields and operators it can decide itself; the `where` offers it its
leading field-against-literal comparisons and still decides every record that comes back.
`explain` names what was handed over:

```text
local://~ > explain "get journal | where priority <= 3 | take 5"
PIPELINE
1. get journal
   command      ono.journal.get
   provider     systemd-journal
   …
   note         hands the provider `systemd-journal` the comparison `priority <= 3` of the `where` after it, which the provider declared it can decide at its source; the `where` still decides every record (ADR-0980)
…
```

The journal asks `journalctl --priority`, so the same records arrive far sooner. The setting
`providers.pushdown = false` turns the handover off.

**Streaming transforms** — `where`, `select`, `take`, `skip`, `each` — produce output as input
arrives.

**Bounded transforms** — `sort`, `group`, `count`, `reduce` — need to see the end of the
input. Point one at a genuinely unbounded stream and it refuses rather than buffering forever,
and the refusal names what decided it:

```text
local://~ > watch process | count
ono: error: Ono-Sendai-E0801 stream.unbounded_operation `count` requires finite input; the upstream is declared unbounded
  stage: count
  requires: finite input
  upstream: unbounded
  help: bound the stream first, for example `| take 100 | count …`, or give `count` an explicit window
```

So bound it, and it works:

```text
local://~ > watch process --every 1s | take 20 | count
VALUE
20
```

**`measure` keeps constant state** (since v0.6.3, ADR-0953). Count, sum, mean, min, max and
stddev need no memory of the values, so `measure` holds nothing and answers an unbounded stream
after every value with the statistics so far:

```text
local://~ > watch process --every 1s | measure process.memory | take 3 | select count mean max
COUNT  MEAN       MAX
    1  14.25 MiB  14.25 MiB
    2  7.13 MiB   14.25 MiB
    3  4.75 MiB   14.25 MiB
```

`--median` and `--percentiles` hold the whole distribution, so with either of them `measure` is a
bounded transform again and refuses the unbounded stream with E0801.

## External stages

```text
git log --oneline | grep fix | head -20
```

Adjacent external stages are handed to the process layer *whole*, joined by real `pipe(2)`
pairs. `yes | head -1` produces a genuine `SIGPIPE`, PTYs are allocated for full-screen
programs, and signals reach the right process group. This is not an emulation.

One exception sits at the seam. A handful of familiar tools — `ps`, `df`, `ss`, `ip`, `lsblk`,
`findmnt`, `journalctl`, `systemctl`, `git log` and others — have declared adapters. When the
next stage wants objects, the adapter rewrites the invocation into the tool's machine-readable
form and decodes it into records, so `df | where available < 10GiB` works, and a bare `df` at the
terminal renders as a table. When the next stage wants bytes, or the output goes to a file, the
tool runs exactly as typed. `raw <cmd>` always keeps the
bytes; `explain <cmd> | …` shows which way it went. See
[External Command Adapters](External-Command-Adapters).

## The seam between them

The boundary is explicit by design, in both directions.

**Objects towards a program** — you choose the representation, or it is an error:

```text
local://~ > get process | head -3
ono: error: Ono-Sendai-E0201 type.mismatch `get process` produces objects, and the next stage is a program that reads bytes
  help: choose the representation: `… | to json | …` (spec §12.3)

local://~ > get process | to json | head -c 20
[{"pid":1,"ppid":nul
```

The keys come out in schema order — `pid` first — so the same query serialises the same way
every time. `to json` writes one document, an array, so it writes when its input ends. For a
stream that does not end, `to jsonl` writes one compact document per line, each one the moment
its value arrives (since v0.6.3):

```text
local://~ > watch process --every 1s | where kind != "snapshot" | select kind process.pid process.name | to jsonl | head -3
{"kind":"changed","pid":1,"name":"systemd"}
{"kind":"changed","pid":10,"name":"kworker/0:0H-kblockd"}
{"kind":"changed","pid":100,"name":"kworker/R-acpi_thermal_pm"}
```

No hidden formatting. A table the receiving program would have to parse back is exactly the
text-shaped coupling that object pipelines exist to remove.

**Text towards objects** — you say when it becomes structure:

```text
curl -s https://example.com/api | from json | where status == "open"
printf 'a,b\n1,2\n' | from csv
```

There is a real cost here worth knowing: the byte carry across the seam is buffered. A program
whose output you parse with `from` has to finish before the first parsed value appears, even if
the next stage is `take 1`. Streaming that seam is on the project's board, not hidden in a
comment. The buffer is bounded by `limits.command_capture_bytes` (256 MiB by default, since
v0.6.4): a program that writes more than that between two stages is refused with
`resource.byte_limit`, and the shell stays the size it was. Raise the setting deliberately for
such a line.

### Which `sort` did I just get?

Both `sort` and `/usr/bin/sort` exist, and so do `find`, `join`, `diff` and `tail`. The rule:

> a native transform whose declared input is a stream of *objects* binds only where a stream of
> objects reaches it. Everywhere else the name resolves onward to `PATH`.

```text
local://~ > printf 'b\nc\na\n' | sort
a
b
c
```

That is `/usr/bin/sort`, exactly as it should be. `get process | sort memory desc` is the
transform. `ono:sort` forces the transform anywhere, and `exec:sort file` forces the program.
A redirected `sort` is refused with a parse error in this build — both `exec:sort < file` and
`sort < file` answer E0001, because `sort` is read as an expression-mode head:

```text
local://~ > sort < /etc/hostname
ono: error: Ono-Sendai-E0001 parse.syntax a stage whose arguments are expressions cannot be redirected (line 1, column 6)
  sort < /etc/hostname
       ^
  help: serialize the stream first, then redirect: `| to text > file`
```

Give the program the file as an argument (`exec:sort file`) or pipe it in (`cat file | sort`).

`to`, `from` and `format` declare `any`/`bytes` input, so they bind on both sides of the seam —
which is what makes `echo '[1,2]' | from json | count` work.

## Exit status

Bourne conventions, because everything downstream already assumes them:

| Status | Meaning |
|---|---|
| 0 | success |
| 1 | the command ran and failed |
| 2 | the command line could not be understood (usage or parse error) |
| 126 | found but not executable |
| 127 | could not be resolved at all |
| 128+N | terminated by signal N |
| 130 | interrupted by Ctrl-C |
| 141 | the reader went away (`128 + SIGPIPE`); the line ends with it and the shell carries on |

An external command's own status passes through unchanged. A pipeline's status is its **last**
stage's — of a pipeline that ran.

### A pipeline that cannot be built runs nothing

```text
local://~ > nonesuch | cat; echo $status
ono: error: Ono-Sendai-E0101 resolve.command_not_found command not found: nonesuch
  help: no keyword, native command or executable on PATH answers to this name
127
```

Bash runs `cat` and reports success. Ono refuses the whole thing: a typo in stage one cannot
half-execute the rest. The same applies to a redirection that cannot be opened.

There is no `pipefail` mode, because the full vector of per-stage statuses is kept on the
history entry as structured data. Nothing needed a hidden global switch.

## Partial failure is reported, not collapsed

Bulk mutations answer with one `ActionResult` per target:

```text
local://~ > get process | where pid == 907685 or pid == 1 | stop process
TARGET                              OPERATION         STATUS   CHANGED  DURATION
ono.process/1[1, 2026-10-01T07:...  ono.process.stop  failed   false        14ms
ono.process/1[907685, 2026-10-0...  ono.process.stop  success  true         14ms
```

which you can pipe like anything else:

```text
local://~ > get process | where pid == 907698 or pid == 1 | stop process | where status == failed | select target status
TARGET                                                       STATUS
ono.process/1[1, 2026-10-01T07:02:54.28Z] process/1 systemd  failed
```

Read-side partial failure works the same way: a process that exits between being listed and
being read lands on the stream's error channel *with its identity*, and the stream keeps
running. A pid you name is asked for directly (since v0.6.4), and when no process has it, the
error names the object it is about on its `target:` line:

```text
local://~ > get process 3999999 | count; echo $status
ono: error: Ono-Sendai-E0301 io.not_found /proc/3999999/stat: No such file or directory (os error 2)
  target: process 3999999
  help: no process has pid 3999999; `get process` lists the ones that are running
1
```

The error ends the pipeline: no `VALUE 0` follows it, and the status is 1, so nobody mistakes
"could not read" for "counted nothing".

A pipeline with any `failed` row exits 1, so `$status` and the rows agree:

```text
local://~ > stop process 4000000; echo $status
TARGET                  OPERATION         STATUS  CHANGED  DURATION
ono.process/1[4000000]  ono.process.stop  failed  false       201us
1
```

Before a bulk mutation, `plan` with the same command lists every target and what protection
the change would get, and runs nothing — see [Changing Things](Changing-Things).

See [Errors and Exit Codes](Errors-and-Exit-Codes).

## Type-checking before execution

Field names are checked against the declared output schema *before* the producer runs:

```text
local://~ > get process | where cpy > 1
ono: error: Ono-Sendai-E0202 type.unknown_field unknown field `cpy` on Process
  help: perhaps: cpu
```

Nothing was enumerated. On a machine with 40 000 files in the target directory, this is the
difference between a typo and a coffee break.

Unit dimensions are checked later, when the values meet. A comparison across dimensions
fails on every row it sees, lets none through, and the pipeline exits 1. Since v0.7 a failure
that many values raise alike is reported once, with a line counting the others:

```text
local://~ > get process | where memory > 10s
ono: error: Ono-Sendai-E0203 type.invalid_unit cannot compare bytesize and duration: incompatible units
  the same error for 308 more values
  target: ono.process/1 {pid: 1, started: 2026-12-05 15:18:54 +01:00}
```

## Cancellation

Ctrl-C propagates through native pipelines and becomes the right signal for external processes.
Values already delivered stay valid, the stream stops, and the line ends with status 130. Since
v0.7 Ctrl-C at a live view ends it without an error line; a `stream.cancelled` that is not your
own Ctrl-C is still reported, and `catch` still sees it. A detached `watch` that nobody is reading
does not keep a netlink socket open forever.

`take` stops what feeds it. A KUANG/11 package's target streams too *(new in v0.6.5)*:
`get <contributed target> | take N` returns on the Nth value and stops the package. A package
command that stops short of its answer without being asked fails with `stream.cancelled` and
status 1, after the values it sent, so a truncated answer never reads as a complete one.

---

Next: [Data Transforms](Data-Transforms) for the verbs that live in the middle of a pipeline.
