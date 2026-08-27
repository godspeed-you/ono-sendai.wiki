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

**Streaming transforms** — `where`, `select`, `take`, `skip`, `each` — produce output as input
arrives.

**Bounded transforms** — `sort`, `group`, `count`, `measure`, `reduce` — need to see the end of
the input. Point one at a genuinely unbounded stream and it refuses rather than buffering
forever:

```text
local://~ > watch process | count
ono: Ono-Sendai-E0801 `count` needs input that ends, and this stream may not end
  bound the stream first, for example with `take`
```

So bound it, and it works:

```text
local://~ > watch process --every 1s | take 20 | count
VALUE
20
```

## External stages

```text
git log --oneline | grep fix | head -20
```

Adjacent external stages are handed to the process layer *whole*, joined by real `pipe(2)`
pairs. `yes | head -1` produces a genuine `SIGPIPE`, PTYs are allocated for full-screen
programs, and signals reach the right process group. This is not an emulation.

## The seam between them

The boundary is explicit by design, in both directions.

**Objects towards a program** — you choose the representation, or it is an error:

```text
local://~ > get process | head -3
ono: Ono-Sendai-E0201 `get process` produces objects, and the next stage is a program that reads bytes
  choose the representation: `… | to json | …` (spec §12.3)

local://~ > get process | to json | head -c 20
[{"command":["/usr/l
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
comment.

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
transform. `ono:sort` forces the transform anywhere, and `exec:sort` forces the program.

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

An external command's own status passes through unchanged. A pipeline's status is its **last**
stage's — of a pipeline that ran.

### A pipeline that cannot be built runs nothing

```text
local://~ > nonesuch | cat
ono: Ono-Sendai-E0101 command not found: nonesuch
```

Bash runs `cat` and reports success. Ono refuses the whole thing: a typo in stage one cannot
half-execute the rest. The same applies to a redirection that cannot be opened.

There is no `pipefail` mode, because the full vector of per-stage statuses is kept on the
history entry as structured data. Nothing needed a hidden global switch.

## Partial failure is reported, not collapsed

Bulk mutations answer with one `ActionResult` per target:

```text
TARGET                                     OPERATION  STATUS   CHANGED  DURATION
ono.process/1[3325274, 2026-08-27T10:3…]   stop       success  true      492us
ono.process/1[1, 2026-08-20T14:55:06.25Z]  stop       failed   false     398us
```

which you can pipe like anything else:

```text
get process | where name == "sleep" | stop process | where status == failed
```

Read-side partial failure works the same way: a process that exits between being listed and
being read lands on the stream's error channel *with its identity*, and the stream keeps
running.

```text
local://~ > get process 3325274 | count
ono: Ono-Sendai-E0301 /proc/3325274/stat: No such file or directory (os error 2)
  the process was listed and then read; it exited in between
VALUE
0
```

A pipeline with any `failed` row exits 1, so `$status` and the rows agree:

```text
local://~ > stop process 4000000; echo $status
TARGET                  OPERATION         STATUS  CHANGED  DURATION
ono.process/1[4000000]  ono.process.stop  failed  false       137us
1
```

See [Errors and Exit Codes](Errors-and-Exit-Codes).

## Type-checking before execution

Field names are checked against the declared output schema *before* the producer runs:

```text
local://~ > get process | where cpy > 1
ono: Ono-Sendai-E0202 unknown field `cpy` on Process
  perhaps: cpu
```

Nothing was enumerated. On a machine with 40 000 files in the target directory, this is the
difference between a typo and a coffee break.

Unit dimensions are checked the same way:

```text
local://~ > get process | where memory > 10s
ono: Ono-Sendai-E0203 cannot compare bytesize and duration: incompatible units
```

## Cancellation

Ctrl-C propagates through native pipelines and becomes the right signal for external processes.
Values already delivered stay valid; the stream reports `stream.cancelled` and stops. A
detached `watch` that nobody is reading does not keep a netlink socket open forever.

---

Next: [Data Transforms](Data-Transforms) for the verbs that live in the middle of a pipeline.
