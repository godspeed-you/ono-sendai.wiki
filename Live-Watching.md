# Live Watching

`watch` turns a query into a stream of changes. On a terminal it is a table whose rows move
because the machine moved. Piped, it is an ordinary stream of event values. Same data, two
presentations, no surprises.

| Command | Status | `--every` |
|---|---|---|
| `watch process`, `watch socket`, `watch service`, `watch host` | works | yes |
| `watch file`, `watch user`, `watch group`, `watch interface`, `watch route`, `watch mount`, `watch link` | works | no — the runtime's default interval |
| `watch container` | works, with a catch (below) | no |
| `watch <target a KUANG/11 package contributes>` | refused — `provider.unsupported` *(since v0.6.5)* | — |

Every target answers the same event shape:

```text
local://~ > watch mount | take 1 | select kind source | to json
[{"kind":"snapshot","source":"poll"}]
local://~ > watch route | take 1 | to json
[{"kind":"snapshot","at":"2026-10-05T07:05:03.100203168Z","route":{"destination":"127.0.0.0/8","gateway":null,"interface":"lo", …},"changed":null,"source":"subscription"}]
```

## At a prompt

```text
local://~ > watch process
local://~ > watch process --every 5s
local://~ > watch process 4419
local://~ > watch service
local://~ > watch socket
local://~ > watch file ./src --recursive
local://~ > watch interface
```

Ctrl-C ends it, without an error line, with status 130 (v0.7). At a terminal that can be
repainted, rows update in place, the screen repaints at most every 250 ms, and a tick that
changed nothing repaints nothing — no flicker, no artificial motion. The table is one region
below the line that started it, as many rows as the terminal's height less four: the line that
started it, the header, the preview note and the line the cursor waits on keep their rows, so the view never
takes the whole screen and its frames do not pile up in the scrollback — under tmux the history
holds the table once (v0.7, ADR-1278).

At a plain or dumb terminal (`--plain`, `TERM=dumb`, no `TERM` at all) `watch` runs too, since
v0.7: it appends the rows that changed, and a line `removed <identity>` for a row that went away:

```text
local://~ > watch process 1 --every 1s
PID  NAME      CPU     MEMORY  USER
  1  systemd  0.3%  17.43 MiB  root
PID  NAME      CPU     MEMORY  USER
  1  systemd  0.0%  17.43 MiB  root
…
```

In [the Deck](The-Deck), a live view is drawn in the result area, and its header says
`Live view · updated 12:41:10`; a finished result's header says when it was captured.

A target a KUANG/11 package contributes has no `watch`: `watch <target>` refuses with
`provider.unsupported` and names `get <target>` of an unbounded target as the live read a package
offers (v0.6.5, ADR-1013).

## Piped

```text
watch process --every 1s | to jsonl
watch process --every 1s | take 20 | count
watch process --every 2s | where kind == "changed" | take 5
watch process --every 1s | measure process.memory
```

`to jsonl` is the serializer for a stream that does not end (since v0.6.3, ADR-0954): one compact
JSON document per event, each on its own line, written and flushed the moment the event arrives —
to the terminal, a file or the next program:

```text
local://~ > watch process --every 1s | where kind != "snapshot" | select kind process.pid process.name | to jsonl | head -3
{"kind":"changed","pid":1,"name":"systemd"}
{"kind":"changed","pid":10,"name":"kworker/0:0H-kblockd"}
{"kind":"changed","pid":100,"name":"kworker/R-acpi_thermal_pm"}
```

`to json` writes one array, so it writes when the stream ends; on `watch` without a `take` it
writes nothing at all. Use it on a bounded stream (`watch … | take 5 | to json`) and `to jsonl`
on an endless one. When the reader of a redirected `to jsonl` goes away — a FIFO whose reader
closes, a `head` that has seen enough — that line ends with status 141 and the shell carries on.
Ctrl-Z on a program fed by `to jsonl` files it as a stopped job and gives the prompt back
(ADR-0956).

Off a terminal, an unbounded live stream with no serializer is refused with the fix named:

```text
$ ono -c 'watch process --every 1s' | cat
ono: error: Ono-Sendai-E0801 stream.unbounded_operation a live stream needs a representation when nobody is watching it
  help: write it as it arrives with the streaming serializer — `watch process | to jsonl` — or bound it with `take` (spec §18.3, ADR-0954)
```

Aimed at a program, it is the seam's usual E0201, whose help still names `to json`; for a live
stream write `watch … | to jsonl | program`.

Bounded transforms need a bound, for the same reason, and the refusal names what decided it:

```text
local://~ > watch process | count
ono: error: Ono-Sendai-E0801 stream.unbounded_operation `count` requires finite input; the upstream is declared unbounded
  stage: count
  requires: finite input
  upstream: unbounded
  help: bound the stream first, for example `| take 100 | count …`, or give `count` an explicit window
```

`measure` is the exception: it keeps constant state, and on a live stream it answers after every
event with the statistics so far (`--median` and `--percentiles` excepted, which hold the
distribution and need a bound).

## The event

```text
local://~ > watch process --every 1s | take 1 | to json --pretty
[
  {
    "kind": "snapshot",
    "at": "2026-10-05T07:05:03.217791799Z",
    "process": {
      "pid": 1,
      "ppid": null,
      "name": "systemd",
      …
    },
    "changed": null,
    "source": "poll"
  }
]
```

| Field | Meaning |
|---|---|
| `kind` | `snapshot`, `added`, `changed`, `removed` |
| `at` | when the change was observed |
| `process` | the object as it now is — or, for `removed`, as it last was; `mount`, `route`, `interface`, `file`, `user`, … for the other targets |
| `changed` | for `changed`, the names of the fields that moved |
| `source` | `poll` or `subscription` |

A subscription always begins with `snapshot` events carrying the current state, so no consumer
has to reconstruct the starting point.

An *empty* listing still begins with a snapshot — one event whose object is `null` — so a
consumer always learns the starting point, even when it is nothing:

```text
local://~ > watch container | take 1 | to json
[{"kind":"snapshot","at":"2026-10-05T07:05:03.30815783Z","container":null,"changed":null,"source":"subscription"}]
```

```text
local://~ > watch process --every 1s | where kind == "changed" | take 1 | select kind changed | to json
[{"kind":"changed","changed":["cpu","cpu_window"]}]
```

### Where the CPU numbers come from

A single `get process` reports each process's share over its whole lifetime. `watch` samples on
every tick, so inside an event `process.cpu` is the share over the last interval, and
`cpu_window` says how long that was — which is why both fields move on every tick:

```text
local://~ > watch process --every 1s | where kind == "changed" | where process.cpu > 1 | take 1 | select process.name process.cpu process.cpu_window
NAME         CPU                 CPU_WINDOW
gnome-shell  19.747991710950313  1.01s
```

(For one reading without a stream, `get process --sample 1s` does the same two samples.)

## Polling is admitted, not hidden

Every event says which it was, and since v0.4 the answer is no longer always `poll` — the
kernel tells the shell where the kernel can:

| Target | `source` | How |
|---|---|---|
| `watch file` | `subscription` | inotify |
| `watch interface`, `watch route` | `subscription` | the rtnetlink multicast groups |
| `watch service` | `subscription` | systemd's D-Bus signals |
| `watch container` | `subscription` | the container engine's event stream |
| `watch process`, `socket`, `mount`, `user`, `group`, `host`, `link` | `poll` | snapshot and diff |

Where it polls, the runtime snapshots at the configured interval and diffs — the default is
**2 seconds**, and `--every` overrides it where the command declares it (`process`, `socket`,
`service`, `host`). The same command switches transport when a provider grows a real
subscription, and the field says so; nothing a consumer parses changes shape.

The spatial views obey the same rule: `map --live` subscribes where it can and re-reads every
`spatial.live.interval` (500 ms) where it cannot, and says which in the map's `freshness`
field. See [The Map](The-Map).

That field exists because a cost you cannot see is a cost nobody budgets for. Watching every
process on a loaded machine at two-second intervals is genuinely cheap; at 50 ms it would not
be, and the shell makes sure you know which one you asked for.

## Sameness, and why a row updates

A row updates in place when the new value's identity matches the old one's. Identity is the
schema's declared identity fields — a process is `(pid, started)`, so a **recycled pid is a
different row**, not the same one behaving strangely.

A value whose schema declares no identity is appended as a new row, because a projection's rows
are values, not objects, and updating one in place would claim two unrelated
results were the same result. Which is why `watch process | select name` is less useful than it
looks: project *after* you have finished caring about identity.

## Ordering and overflow

The diff is deterministic: changes are emitted in identity order, never in provider order, so
two runs over the same transitions produce the same stream.

Overflow has named policies, each one stated:

- a **live view** coalesces by object identity — two updates between two frames become one,
  because the screen can only show the newer one anyway;
- a **pipe** blocks upstream, because a consumer reading every event needs every event;
- where a provider cannot be blocked, the oldest are dropped **and the drop is reported** on the
  error channel. A gap you know about is recoverable; one you do not is not.

## In the Deck *(v0.9, draft)*

In `ono deck` the same watch is a live view bound to its execution: it can be browsed while it runs,
replaced by another result and shown again from the jobs side view without running twice. See
[The Deck](The-Deck#live-views).

## Over a link *(v0.9, draft)*

A `watch` over a link whose agent cannot subscribe to the target — `watch process` — polls through
the link, as it does locally. If the link is lost, the watch ends with an error that names the link
and a non-zero status: what the remote source did after that is unknown, and Ono does not report it
as an ending.

## Backgrounding

```text
local://~ > watch process --every 200ms &
[%1]
local://~ > jobs
[%1] running watch process --every 200ms
local://~ > get job | select id kind state command
ID  KIND    STATE    COMMAND
 1  native  running  watch process --every 200ms
local://~ > kill %1
local://~ > get job | count
VALUE
0
```

A detached live view is a job like any other — listed by `jobs` and by `get job` (as
`kind: native`), brought forward with `fg`, ended with Ctrl-C from there or with `kill %N`,
which cancels a native job exactly as it signals an external one. Since v0.6.4 every backgrounded
line is a job with an evaluator of its own, `fg %N` collects it once with its status, and every
job ends with the shell. Since v0.6.5 `kill %N` also ends a job blocked reading from a KUANG/11
package, and the package instance stays loaded. A live job brought to the foreground is drawn in
the same bounded region as `watch` itself.

Cancellation is the only way a live query ends: Ctrl-C, the consumer going away, or the job
being killed. It propagates through the pipeline and stops the provider's subscription, so
nothing keeps a socket open for a viewer that left.

---

Next: [Trace and the Graph](Trace-and-the-Graph).
