# Live Watching

`watch` turns a query into a stream of changes. On a terminal it is a table whose rows move
because the machine moved. Piped, it is an ordinary stream of event values. Same data, two
presentations, no surprises.

| Command | Status |
|---|---|
| `watch process` | works |
| `watch socket` | works |
| `watch service` | works |
| `watch file`, `watch user`, `watch group`, `watch interface`, `watch route`, `watch mount`, `watch link`, `watch host` | declared |

## At a prompt

```text
local://~ > watch process
local://~ > watch process --every 5s
local://~ > watch process 4419
local://~ > watch service
local://~ > watch socket
```

Ctrl-C ends it. Rows update in place, the screen repaints at most every 250 ms, and a tick that
changed nothing repaints nothing — no flicker, no artificial motion.

## Piped

```text
watch process --every 1s | to json
watch process --every 1s | take 20 | count
watch process --every 2s | where kind == "changed" | take 5
```

An unbounded live stream aimed at something that is neither a terminal nor a serialiser is
refused, with the fix named:

```text
ono: Ono-Sendai-E0801 a live stream needs a representation when nobody is watching
```

Bounded transforms need a bound, for the same reason:

```text
local://~ > watch process | count
ono: Ono-Sendai-E0801 `count` needs input that ends, and this stream may not end
  bound the stream first, for example with `take`
```

## The event

```text
local://~ > watch process --every 1s | take 1 | to json --pretty
[
  {
    "at": "2026-08-27T10:51:33.676130191Z",
    "changed": null,
    "kind": "snapshot",
    "process": { … },
    "source": "poll"
  }
]
```

| Field | Meaning |
|---|---|
| `kind` | `snapshot`, `added`, `changed`, `removed` |
| `at` | when the change was observed |
| `process` | the object as it now is — or, for `removed`, as it last was |
| `changed` | for `changed`, the names of the fields that moved |
| `source` | `poll` or `subscription` |

A subscription always begins with `snapshot` events carrying the current state, so no consumer
has to reconstruct the starting point.

```text
local://~ > watch process --every 1s | where kind == "changed" | take 1 | select kind changed | to json
[{"changed":["cpu"],"kind":"changed"}]
```

### `source` is where the CPU numbers come from

Because `watch` takes two samples, `process.cpu` is a real number inside an event, unlike the
`null` you get from a single `get process`:

```text
watch process --every 2s | where kind == "changed" | where process.cpu > 10 | take 5
```

## Polling is admitted, not hidden

Every event in this build says `source: poll`. The runtime snapshots at the configured interval
and diffs — the default is **2 seconds**, `--every` overrides it. When a provider grows a real
subscription (netlink and D-Bus can), the same command switches transport and the field says
`subscription`; nothing a consumer parses changes shape.

That field exists because a cost you cannot see is a cost nobody budgets for. Watching every
process on a loaded machine at two-second intervals is genuinely cheap; at 50 ms it would not
be, and the shell would rather you knew which one you had asked for.

## Sameness, and why a row updates

A row updates in place when the new value's identity matches the old one's. Identity is the
schema's declared identity fields — a process is `(pid, started)`, so a **recycled pid is a
different row**, not the same one behaving strangely.

A value whose schema declares no identity is appended rather than updated, because a
projection's rows are values, not objects, and updating one in place would claim two unrelated
results were the same result. Which is why `watch process | select name` is less useful than it
looks: project *after* you have finished caring about identity.

## Ordering and overflow

The diff is deterministic: changes are emitted in identity order, not provider order, so two
runs over the same transitions produce the same stream.

Overflow has named policies rather than a silent shrug:

- a **live view** coalesces by object identity — two updates between two frames become one,
  because the screen can only show the newer one anyway;
- a **pipe** blocks upstream instead, because a consumer reading every event needs every event;
- where a provider cannot be blocked, the oldest are dropped **and the drop is reported** on the
  error channel. A gap you know about is recoverable; one you do not is not.

## Backgrounding

```text
local://~ > sleep 30 &
[%1]
local://~ > jobs
[%1] running /usr/bin/sleep 30
```

External pipelines background fine. A pipeline containing native stages — including a `watch` —
cannot be backgrounded in v0.2.0; it is on the project's board. Run the watch in another
terminal for now.

Cancellation is the only way a live query ends: Ctrl-C, the consumer going away, or the job
being killed. It propagates through the pipeline and stops the provider's subscription, so
nothing keeps a socket open for a viewer that left.

---

Next: [Trace and the Graph](Trace-and-the-Graph).
