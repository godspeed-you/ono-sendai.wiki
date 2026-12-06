# Context and Navigation

The prompt is a location URI, and it is not decoration. It says *where commands run*, *where you
are standing* and *what your working directory is* — and since v0.4 those are three different
facts, shown separately.

```text
local://~ >                                         home, local machine
local:///etc >                                      cwd is /etc
local/directory//etc:///etc >                       …and the place is that directory too
local/service/nginx://service/nginx >               inside a service context frame
local/compute/processes://~/work >                  standing in a spatial place, cwd unmoved
local/compute/processes://~/work git:implementation >   …in a git checkout
prod-db://~ >                                       on another host
```

The **link and place** are the first segment, the **working directory** the second, and the
source-control branch — new in v0.4, `prompt.vcs` — comes last. At the root the place adds
nothing to the link and the prompt is exactly what v0.3 printed.

Since v0.7 the prompt projects the context earlier releases defined and invents none
(ADR-1136, ADR-1200). What it can add, after the directory:

```text
local://~/proj +1 (1 failed) >                      a job; one failed and is not collected yet
one disconnected://~/proj >                         a link frame whose connection died
local://~/proj @18:49:16 [PAST?] >                  a historical context set by `at`
```

- **Jobs.** `+N` counts the jobs the shell holds, native background pipelines included; a
  stopped or failed job is said in words, `+3 (1 stopped, 1 failed)`.
- **Time.** `[PAST]` means the reconstruction's coverage is complete, `[PAST?]` that it is
  partial or uncertain, and the two are never collapsed into one. `now` removes the marker.
- **Privilege.** A shell running as root adds ` root` before the terminator.
- **Width.** On a narrow terminal the prompt gives up, in order, the branch, the clock beside
  the historical marker, the jobs, then the directory and the place. The link, `disconnected`,
  ` root`, the historical marker and the terminator are never dropped; the prompt wraps instead.
  `prompt.path` (`smart`, `full`, `name`) chooses how the directory is spelled.
- **Markers cannot be imitated by data.** A branch, a directory or a link name is drawn bare
  only when every character of it is visible, and quoted otherwise; a branch git would refuse is
  not drawn (ADR-1327, ADR-1342). The `git:` segment reads `.git` and `HEAD` only when each is a
  small regular file, so a FIFO named `.git` no longer hangs the shell (ADR-1226).

The prompt shows no last exit status, and without colour every marker is the word alone. The
context it summarises is a value — `get context` — and
[Output and Rendering](Output-and-Rendering) describes the rest of the v0.7 presentation.
Since v0.6.6 the prompt keeps the place whichever part of the shell held the spatial state while
it was drawn (#311).

Two different things move you, and this page is about the second:

- **[Spatial Navigation](Spatial-Navigation)** — `look`, `enter`, `follow`, `jump` — moves your
  *place* in the machine's geography.
- **The context stack** — `enter <target> <identity>`, `leave` — narrows *commands*.

Since v0.4 both spellings of `enter` also move the current place, so they are one action reached
by two grammars (ADR-0142). What the context stack adds on top is the selector, the execution
location and the environment overlay.

```text
local://~ > enter process 1; trail --compact
local > compute > processes > systemd
local://~ > enter user root; trail --compact
local > identity > users > root
```

One exception, and it is a defect rather than a rule: **`enter dir <path>` moves the working
directory but not the place** — `enter dir /etc; trail --compact` still answers `local > SYSTEM`,
where the spatial `enter /etc` moves both. `enter file` moves the place as expected. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

## The context stack

`enter` pushes a frame. `leave` pops one.

```text
local://~ > enter dir /etc
local:///etc > get dir | count
local:///etc > leave
local://~ >
```

```text
local/service/ssh.service://service/ssh.service > get context
DEPTH  KIND    TARGET   IDENTITY
    0  local   null     null
    1  object  service  ssh.service
```

Since v0.6.3 `get context` answers `ono.context/1` records; the table shows the default columns,
and `| to json` adds each frame's `selector` (`"--service ssh.service"`), the longhand the frame
amounts to. Since v0.6.4 `enter <target>` itself yields the frame it pushed, as its contract
declares, so it can be read in a pipeline (ADR-0963):

```text
local://~ > enter process 1 | to json
[{"depth":1,"kind":"object","target":"process","identity":"1","selector":"--process 1"}]
```

At the prompt `enter` prints nothing.

A frame may contribute exactly three things:

1. **an implicit selector**, which narrows a query;
2. **an execution location**, which decides where a provider call or an external process runs;
3. **an environment overlay**, visible in `$env` and inherited by child processes.

And that is the whole list. A frame may **not** change which command a name resolves to, alter
a command's semantics, or swap one provider for another. `get process` means the same thing in
every context, which is why you never have to check where you are standing to know what a
command does.

## Object contexts

```text
local://~ > enter service systemd-journald.service
local/service/systemd-journald.service://service/systemd-journald.service > get process | select pid name
PID  NAME
412  systemd-journal
```

Inside the frame, `get process` asks for that service's processes. It is *exactly*
`get process --service systemd-journald.service`, and `get context` shows the selector in its
own column.
Nothing a context does could fail to be written out longhand, which is the mechanical definition
of "not magic" — and since v0.4 `explain` prints the longhand for you, on its own line:

```text
local/process/systemd://process/1 > explain get process
PIPELINE
1. get process
   command      ono.process.get
   narrowed     get process 1
   provider     linux.procfs
   capability   process.list
```

What a frame fills in, in order: the command's own target (`get process` inside
`enter process 1` is `get process 1`); a parameter named after the frame's target
(`get process` inside `enter user root` is `get process --user root`, `get route` inside
`enter interface lo` is `get route --interface lo`); or a field of the answering schema named
after it. What you typed always wins — `get process 5` inside `enter process 1` is
`get process 5`.

### An unsupported command is an error, never a widening

If a command has no meaning inside the frame you are in, it fails and names the frame. It does
**not** quietly run against the whole machine. That single rule is the entire safety argument
for object contexts: a command that sometimes acts on one service and sometimes on everything,
depending on state you cannot see, is the failure mode `sudo` taught everyone to fear.

```text
local://~ > enter mount /
local/mount//://mount// > get process | count
ono: error: Ono-Sendai-E0102 resolve.target_not_found `get process` has no meaning inside the context `mount /`
  help: the stream<ono.process/1> of `get process` carries no `mount` field to narrow by. `leave` the context, or write the query explicitly (spec §14.5)
```

### Every object target can be entered

`enter` works for `dir`, `service`, `link`, `process`, `file`, `user`, `group`, `mount`,
`socket`, `interface` and `container` — everything a provider serves:

```text
local://~ > enter process 1
local/process/systemd://process/1 > get context
DEPTH  KIND    TARGET   IDENTITY
    0  local   null     null
    1  object  process  1
local/process/systemd://process/1 > inspect process | select pid | to json
[{"pid":1}]
local/process/systemd://process/1 > leave

local://~ > enter user root
local/user/root://user/root > get process | count
VALUE
180

local://~ > enter interface lo
local/interface/lo://interface/lo > get route | count
VALUE
4

local://~ > enter file /etc/hostname
local/file//etc/hostname://file//etc/hostname > read file --encoding utf-8
example
```

Note the two halves of `local/process/systemd://process/1`: the *place* names the object as the
spatial layer knows it (`systemd`), and the *frame* names the selector you typed (`process/1`).
They are the same object described by two systems, which is why both are shown.

`enter container <id>` narrows what later commands ask for, as every object frame does. It runs
nothing inside the container and enters none of its namespaces: a frame that ran commands there
while reading the host would act on state you cannot see, and v0.6.4 rejected it for that reason
(ADR-0114, ADR-0968).

Entering something that does not exist is a structured refusal, not an empty frame — and since
v0.4 it is the **spatial** refusal, whichever grammar you used (ADR-0191):

```text
local://~ > enter container nonesuch
ono: error: Ono-Sendai-E1001 spatial.not_found no container answers to `name nonesuch`
  help: `get container` shows what exists, and `find place <text>` what this shell can enter (spec v0.4 §6.8, §40)
```

If you have a v0.3 script catching `resolve.target_not_found` around an `enter`, catch
`spatial.not_found` instead. `resolve.target_not_found` keeps every other job it had.

`leave` at the bottom of the stack is a no-op with a note, not an error:

```text
local://~ > leave
ono: nothing to leave: the session stands on its ground context
```

A stack you can pop past its base is a stack somebody will pop past its base.

## Frames are session state

The stack lives in the session and is not inherited by children. An external command gets the
environment overlay — that is what an overlay is for — and knows nothing about the object
context, because a process has no way to honour one.

## Pointing at what is on screen

Every row of the last shown result is numbered by its position:

```text
local://~ > get process | sort memory desc | take 5
local://~ > @1 | inspect
local://~ > @3 | stop process
local://~ > @-1 | where memory > 1GiB
```

| Token | Means |
|---|---|
| `@N` | row N of the last shown result |
| `@-1` | the previous result as a whole |
| `@` | the row picked in a `view`, or the item bound by an enclosing block |

The catch is in the words *last shown*: each command replaces it. After
`@-1 | count`, the last result is the count — one row — so `@2` now reports "no item 2 in the
current result". Refer to what you can actually see.

```text
local://~ > @9
ono: error: Ono-Sendai-E0102 resolve.target_not_found no item 9 in the current result at 0..2
  help: `@N` names row N of the last shown result (spec §6.4)
```

Since v0.7 `@-N` naming a result that was evicted or aged out fails with
`Ono-Sendai-E2001 result.expired`, and nothing is run again to answer it; at an interactive
terminal a retained result ends with a line that names it, `2 Process values  result 17 (@-1)`.
[Output and Rendering](Output-and-Rendering) has the details.

## The cursor

```text
local://~ > get process | sort memory desc | view table
```

Arrows move, Enter toggles a pane with the selected object's fields, and leaving the view keeps
the picked row as bare `@`:

```text
local://~ > @ | inspect
local://~ > @ | stop process
```

Selection never changes pipeline data — the view consumes a stream that has already been
produced, and acting on a selection is always a command you typed. `view tree` does the same
for graph values from `trace`.

## Remote frames

```text
local://~ > link host testbox --transport local
linked testbox (local): 35 targets: job link host host-key client-key peer-key process signal and 27 more
local://~ > enter link testbox
testbox://~ > get kernel | select release architecture
release      7.0.0-44-generic
architecture x86_64
testbox://~ > leave
local://~ >
```

The link frame decides where provider calls happen. Same command, same schema, different
machine — and the prompt says so the whole time. If the link's connection dies while you stand
in its frame, the prompt reads `testbox disconnected://~ >` *(new in v0.7)*. See
[Remote Links](Remote-Links).

## History

Every command you run is recorded with its context, not just its text:

```text
~/.local/state/ono/history.jsonl
{"format":2,"id":"01a24b6e-1fb6-…","at":"2026-12-06T12:57:18.006862149Z","command":"get process | take 2",
 "cwd":"/tmp","status":0,"duration_ms":3,"session":"01a24b6e-1e9b-…","context":{"place":"local"},
 "result_ref":2,"result_summary":{"type":"Process","schema":"ono.process/1","count":2}}
```

JSON Lines, appended, with the working directory, exit status, duration and session id. Since
v0.7 a line is format 2: beside the command it records the `context` it ran in (`link`, `place`,
`at`), the number the result was given (`result_ref`), a `result_summary` and, for a mutation, its
`mutations` — never a result value, and every field passes the redaction the command text
passes. Older lines read as before and are rewritten when the file is next trimmed (ADR-1194,
ADR-1195, ADR-1207). Each command appends one line, and the file is compacted once it is a tenth
over its limit (ADR-1334): with 20,000 entries Enter took 1.6 ms in the v0.7 measurement, where
v0.6.6 took 488 ms.

---

Next: [Live Watching](Live-Watching).
