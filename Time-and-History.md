# Time and History

v0.4 gave the session a place. v0.5 gives it an instant. The session now has two coordinates —
*where* you are standing and *when* — and `at` moves the second without touching the first.

```text
Context {
    space: local/compute
    time:  2026-10-05T09:06:01+02:00
}
```

Everything on this page follows from one rule, and it is worth reading twice before the
commands:

> **Ono reconstructs only what its evidence supports.** Where a source observed something, Ono can
> say so and say who observed it. Where none did, the answer is *unknown* — not zero, not empty,
> and not a plausible guess.

That is why several things here refuse. A shell that answered every question about the past
would be guessing at most of them, and a guess about what a machine was doing an hour ago is worse
than a refusal, because you would act on it. This page describes the temporal layer as of
Ono 0.8.0. The repository's own guide, `docs/guides/temporal.md`, goes deeper.

| Command | What it does |
|---|---|
| `at <selector>`, `now` | move the session's instant; return to the present |
| `--at <selector>` | ask one read-only command about an instant, without moving |
| `present <program>` | run one program in the real present while you stand in the past |
| `timeline` | the events over a window, as a typed stream |
| `changes --since <selector>` | what differs between then and now |
| `why event @e…`, `why <target>` | the registered causal rules and evidence behind an event, or behind a target's state |
| `find event '<predicate>'`, `inspect event @e…` | search events; read one in full |
| `get/start/stop recorder` | the opt-in collector that turns observation into history |
| `remove temporal-history` | destroy the retained history |

## What Ono can know about the past

Ono knows about the past exactly as far as something recorded it. Four things can have:

- **the session** — what this shell did and what it watched while it ran. It exists without the
  recorder and ends with the session (`temporal.session.max_events`);
- **the recorder** — a bounded, opt-in, user-level collector, off until you turn it on;
- **a provider that owns history** — journald for service events, a container engine's event
  stream;
- **a KUANG/11 package** — an external observability store, a snapshot manager, an audit log.

Every observation carries three separate instants — when the source says it happened, when Ono
saw it, when it reached the ledger — and a **strength**: `authoritative` (the source owns this
fact), `asserted`, `derived`, `correlated`, `observational`. Nothing in the system can raise a
strength.

**Coverage** is what a source was *able* to observe over an interval, per capability. It is the
difference between two answers that look alike and are not:

- *unknown* — nothing was watching, so nothing can be said;
- *absent* — something was watching, it would have seen this, and it did not.

Ono says the second only where coverage supports it. A stretch nothing covered is a **gap**, and a
gap is drawn wherever it falls, even with events on both sides of it.

## `at` and `now`

On a fresh installation nothing has been recorded, and the shell says so — before it moves you:

```text
local://~ > at -10m
ono: error: Ono-Sendai-E1302 temporal.not_recorded nothing recorded 2026-12-06 14:00:54 +01:00 for host:example
  help: ono.session did not answer; ono.recorder did not answer (disabled)
```

`at` resolves first and moves second, so an unresolvable selector leaves the coordinate exactly
where it was. Within the reach of what this session or the recorder saw, it moves:

```text
local://~ > at -20s
@09:06:01 [PAST?]  -20s
coverage uncertain — 4 gaps
local://~ @09:06:01 [PAST?] >
```

The prompt carries the instant and a marker. `[PAST]` means the reconstruction for this place is
supported; `[PAST?]` means it is materially partial, and what you read will say which parts are
unknown. The marker is a word, so it survives a monochrome terminal and a pipe. `now` returns to
the present, keeping the place if it still exists.

`at` takes five forms: an RFC 3339 timestamp, a local date and time (`at 2026-10-05 12:17:00`), a
local time today (`at 12:17`), a negative duration (`at -10m`), or an event reference
(`at event @e255`). A time in the future is refused — historical context is somewhere Ono has
been:

```text
local://~ > at 2030-01-01T00:00:00Z
ono: error: Ono-Sendai-E1301 temporal.invalid_time `2030-01-01 01:00:00 +01:00` is not a time this shell can resolve
  help: that instant is in the future, and historical context is somewhere Ono has been
local://~ > at event @e255
@08:48:50 [PAST?]  event @e255
coverage uncertain — 6 gaps
```

Since v0.7 an instant inside an error message reads as the wall clock in the session's zone, as
the prompt and the tables read it; the message `catch` sees keeps the machine form.

For a single question, the read-only commands that declare `--at` take it — the same engine,
without moving the session (`help <command>` says whether one does). And where no source covers
what you ask about, the answer is a refusal, never an empty
table that would claim there was nothing:

```text
local://~ > get service --at -2m | take 2
ono: error: Ono-Sendai-E1302 temporal.not_recorded nothing recorded 2026-12-06 14:08:54 +01:00 for host:example
  help: ono.session did not answer; ono.recorder did not answer (disabled)
```

The same holds for places: a directory you stand in today is not shown as yesterday's.

```text
local://~ @14:11:08 [PAST?] > get file c.txt
ono: error: Ono-Sendai-E1310 temporal.unsupported_source historical filesystem structure is not supported here: nothing in this session's evidence carries `file` at 2026-12-06 14:11:08 +01:00
  help: a recorder checkpoint, a filesystem snapshot provider, audit or inotify evidence sufficient for reconstruction, or a KUANG/11 provider can carry it; current directory contents are not the past (spec v0.5 §14.5)
```

## The past is read-only

While the coordinate is in the past, every mutation refuses — native commands, KUANG/11 tools and
remote actions alike, at the one place every command passes through:

```text
local://~ @09:06:01 [PAST?] > restart service nonesuch
ono: error: Ono-Sendai-E1304 temporal.read_only `restart service` changes the system, and the session is in the past
  help: `now` returns to the present, where mutations run
```

An external program is refused too, with `temporal.present_only`: Ono does not know what it would
do, and it would run against the machine as it is now, which is not the machine you are looking
at. The escape is explicit, and says what it did:

```text
local://~ @09:06:01 [PAST?] > git --version
ono: error: Ono-Sendai-E1305 temporal.present_only `git` runs against the live system, and the session is in the past
  help: `present <command>` runs it in the present without leaving historical context
local://~ @09:06:01 [PAST?] > present git --version
git version 2.53.0
TARGET                          OPERATION             STATUS   CHANGED  DURATION
{command: git --version, co...  ono.temporal.present  success  false         1ms
```

A *plan* made in the past is refused the same way (`change.historical_context_read_only`): a
change is resolved against the world it would change. Pure Ono transforms over reconstructed
values keep working normally.

## The recorder

Persistent recording is **off by default**, by contract: a shell that keeps history without being
asked is surveillance. A fresh installation says so:

```text
local://~ > get recorder
recorder stopped   stopped
  recording            disabled
  store                none — session only
  retention            1d 00h / 512.00 MiB
  events               0
  sources              ono.session
  dropped              0
```

`start recorder` turns it on for the session you are in; to record in every session, put
`set config temporal.recording.enabled = true` in `~/.config/ono/config.ono`. The recorder runs
inside the shell, with your privileges — no daemon, no setuid, no sudo — and observes while a
shell runs; the time between shells is a gap, and drawn as one.

```text
local://~ > start recorder
recorder running   healthy
  recording            enabled
  since                14:11:07
  store                /home/operator/.local/share/ono/temporal/ledger.sqlite3
  retention            1d 00h / 512.00 MiB
  events               2
  size                 184.00 KiB
  retained             14:11:07 - 14:11:07
  sources              ono.session
  dropped              0
```

Read the `sources` line before you rely on it. In 0.8.0 the recorder still lists one source,
`ono.session`: what it retains is Ono's own actions, plans and coverage markers. Process, service
and file state are not collected into it, so `get process --at -2s` still answers
`temporal.not_recorded` with the recorder running, and `changes --since` has no object changes to
report. The refusal is the honest answer; the narrow source is a limit of this build, listed in
[What Is Not Built Yet](What-Is-Not-Built-Yet).

The store is `~/.local/share/ono/temporal/ledger.sqlite3` (a longer path is cut at the column
width and marked `...`), directory `0700` and database `0600`, created that way before SQLite opens
it. It is bounded by age and size — 24 hours or 512 MiB, whichever removes data first
(`temporal.retention.max_age`, `temporal.retention.max_size`).

**Opening the store costs the same whatever it holds** (v0.6.6): the open reads the root and the
first and last leaf of every table and index of the ledger's own schema — 44 ms at 1,000 events
and 64 ms at 100,000 on the release's measuring host, where v0.6.5 took 2.6 s at 100,000 — and a
recording shell no longer counts or copies its store at start. Damage a later read meets is
refused as `temporal.store_corrupt` (E1308). The **whole-file integrity check** runs off the
prompt, on a thread of a recording shell, at defined checkpoints: a maintenance turn at least 30 s
after its recorder started, after a writer ended without `stop recorder`, when no check has passed
yet (a store an older release wrote, for one), after another version's check, and a week after the
last pass. A store that fails it is refused from then on: `get recorder` reads `failed` with the
reason, a recorder running in another shell stops appending at its next turn, and
`remove temporal-history` recovers. What this leaves uncovered is stated: a table and its indexes
that disagree are found only by that check, a store only ever written by shells that end within
30 s is never checked, and no command runs the check on request.

`get recorder` also reads `failed`, with its reason, for a configured start whose store opened and
whose first writes failed — where v0.6.5 read `stopped`.

It keeps provider events, the checkpoints reconstruction needs, relation changes, Ono's own action
events, coverage markers and landmark transitions. It does **not** keep, by default: command
output, file contents, environment dumps, secrets, packet payloads, or process command lines —
those only with `temporal.record.process_argv`, which is off and documented as a privacy decision.
A command carrying something secret-shaped is redacted before it is written.

`stop recorder` flushes and stops; stopping one that is not running is
`temporal.recorder_not_running`. `remove temporal-history` destroys the whole local ledger — never
single events, because selective editing would destroy the evidence's integrity — under the
ordinary confirmation rule:

```text
local://~ > remove temporal-history
ono: error: Ono-Sendai-E0701 safety.confirmation_required `remove temporal-history` destroys the retained local history
  help: `remove temporal-history --confirm` (v0.5 §30.8); `--dry-run` says what it would destroy
```

## Timeline

`timeline` is the chronological projection, and its value is a stream of
`ono.temporal-event/1` — so `where`, `take` and `group` are ordinary stages over it, and the
rendering is only a presentation:

```text
local://~ > timeline --since 30m --kind action.completed
08:36:35      ---- coverage gap: recorder offline 29m 51s ----
09:06:26
…
08:48:50.649                         ono.file.copy completed  [ono]  @e255b
08:48:50.651                         ono.file.remove completed  [ono]  @e4470
08:49:14.407                         ono.file.copy completed  [ono]  @ed2741
08:49:50.984  copy /home/operator... ono.plan.action.completed  [ono]  @e2bbc
08:49:50.984                         ono.plan.verified  [ono]  @e31dc
…
 window: 08:36 - 09:06  evidence: ono, ono   coverage: uncertain   5 gaps
```

The last line is the renderer's, never the data's: which interval the rows are a statement about,
what was watching, and how many gaps there are. A reader who sees rows and no interval has been
told the rows are everything. A window that holds no event still prints that line, so an empty
answer says which interval it is about (v0.7); the value is still the empty stream, and
`| to json` is `[]`:

```text
local://~ > timeline --since 30m
 window: 13:41 - 14:11  evidence: unknown   coverage: uncertain
```

The window belongs to the result it drew: `@-1` replays a retained timeline with the window,
coverage and gaps it was drawn from (ADR-1340). Each row ends in a reference — `@e255b` — that works in
`inspect event`, `at event` and `why event`. It is minted long enough to name one event in the
whole store.

Without options, `timeline` covers `temporal.timeline.default_window` (30 minutes) around where you
stand; `--all` widens the scope, `--until` closes the window, `--plan <id>` shows one change plan's
own events, and `--view` opens the full-screen timeline at a terminal (the plain one anywhere
else).

## Finding and reading events

`find event` searches when you do not know *when* something happened. The predicate is an
ordinary Ono expression, with two functions made for it: `age(t)` is how long ago an instant
was, and `between(t, from, to)` asks whether it falls in a window.

```text
local://~ > find event 'kind == "action.completed" and between(observed_at, now() - 1h, now())' | take 2
OBSERVED_AT                 EVENT_ID                   KIND              SUBJECT
2026-10-05 08:48:50 +02:00  e255bc187ef1b3568ad3e3f3e  action.completed  null
2026-10-05 08:48:50 +02:00  e4470215f45bad48684af0587  action.completed  null
local://~ > get process | where age(started) < 1h | select pid name started | take 3
   PID  NAME                     STARTED
883172  kworker/2:0-cgroup_free  2026-10-05 08:09:18 +02:00
884202  kworker/4:1-cgroup_free  2026-10-05 08:14:25 +02:00
886072  kworker/7:1-events       2026-10-05 08:20:09 +02:00
```

`inspect event @e255 | to json` is the whole record — its three instants, its source, its scope,
the evidence and causal parents it carries, and for an Ono action the action id, the actor, the
command and the authorization:

```text
local://~ > inspect event @e255 | to json
[{"event_id":"e255bc187ef1b3568ad3e3f3e","reference":"e255","source":"ono.session","kind":"action.completed","subtype":null,"scope":"host:example","subject":null,"related":[],"source_time":"2026-10-05T06:48:50.649109481Z","observed_at":"2026-10-05T06:48:50.649109481Z","ingested_at":"2026-10-05T06:48:50.649109481Z",…,"payload":{"action_id":"a400592d71317b44f","actor":"uid:1000","session_id":"sdc4d018db8f62a3a02ef4","command":"copy file source=a.txt destination=b.txt","operation":"ono.file.copy","authorization":"allowed","result":"succeeded","external_transaction":null},…}]
```

A lookup that fails says what happened *(since v0.6.6)*. `at event`, `inspect event` and
`why event` answer `temporal.ambiguous_event` (E1306) with the candidates when a reference is too
short to name one event, `temporal.out_of_retention` (E1303) for an event this session showed and
the ledger has since dropped, and `temporal.store_unavailable` (E1307) when recording was asked for
and could not start. Only a reference no retained event ever had is `temporal.invalid_time`
(E1301):

```text
local://~ > inspect event @e8
ono: error: Ono-Sendai-E1306 temporal.ambiguous_event that reference names 2 events
  help: name one of @e8036ea3d7ee5f0c89fe0ceca, @e843b6d7160c1c3c6d39e7b1b
```

## Changes

`changes --since <selector>` compares then with now and classifies what differs — added, removed,
changed, with per-field certainty. `--since` is required, because a comparison needs two ends and
defaulting one would make the answer depend on a figure nobody named:

```text
local://~ > changes
ono: error: Ono-Sendai-E0201 type.mismatch `changes` needs `--since`, the instant to compare against
  help: `changes --since 10m` or `changes --since 12:00` (v0.5 §13.1)
```

Where one side has no evidence, a field says `unknown` and the coverage beside it. A `--since`
older than what the store ever retained is refused with `temporal.not_recorded`, naming how far
back each source reaches, and one past the retention horizon with `temporal.out_of_retention`,
naming the earliest instant still held:

```text
local://~ > changes --since 3d
ono: error: Ono-Sendai-E1302 temporal.not_recorded nothing recorded 2026-12-03 14:11:27 +01:00 for host:example
  help: ono.session reaches back to 2026-12-06 14:11:07 +01:00; ono.recorder reaches back to 2026-12-06 14:11:07 +01:00
```

**In 0.8.0 that refusal is still missing when the recorder is off:** `changes --since 3d` in a
shell without a store answers an empty success, exit 0, which reads as "nothing changed" over an
interval nothing watched. Until that is fixed, read an empty `changes` as *unknown* unless
`get recorder` shows a store that covers the window. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

**`changes` bounds its work, and says when it cut an answer** (v0.6.6). The size of a window is
decided at index cost, before anything is decoded, and a window of more than 50,000 events is
refused with `Ono-Sendai-E1101 resource.item_limit` and status 1 — a change folds every event of
its subject in the window, so part of a window would give a wrong answer. The
metadata names the stage, the limit and the window; narrow `--since`/`--until`, or name a target.
Below that bound, `changes` prints at most 500 changes, and when that limit cuts the answer the
diagnostic stream says so:

```text
note: `changes` shows the first 500 changes of the window, and more changed; narrow `--since`/`--until` to see the rest
```

`changes … --at` honours its own coordinate as the anchor of the comparison (v0.6.6).

The change section `look --changes` prints follows the rule from the other direction: it says
`empty` only where coverage of the window is complete. A shell whose only source is its own
session cannot prove that nothing happened, so it says so:

```text
local://~ > look --changes
SYSTEM / example   local
…
 changed
   unknown
```

Over a window `changes` would refuse as too large, `look --changes` still draws the rest of the
view and reports its change section as `state: unknown`, with the refusal as the section's
`reason` (`ono.change-summary/1`).

## `why`, and what Ono refuses to claim

This is where a systems tool is most tempted to lie. Ono keeps four relationships apart:

- **`caused_by`** — a registered rule found evidence of a direct causal link: an Ono action that
  became a systemd job, a job result naming the unit transition it produced, a kernel-sourced
  parent and child;
- **`triggered_by`** — A started a mechanism that led to B through steps the source names;
- **`correlated_with`** — a registered correlation rule found an association, and no more;
- **`preceded_by`** — A happened before B. Nothing else.

**Temporal proximity never produces a causal edge.** A configuration file changed nine seconds
before a service failed is a correlation, and it stays one however plausible it looks. The rules
are data — `docs/contracts/temporal/causality.yaml` lists all ten with the evidence each requires
— so you can audit what Ono is willing to claim before it claims it.

When the evidence does not reach a cause, `why` says so, and that is a successful answer that
exits 0:

```text
local://~ > why event @e255
the session action.completed
at 08:48:50.649

cause
  unknown

coverage
  uncertain
```

`why` also takes a target *(since v0.6.6)*, resolved as `enter` resolves it — `process 1` is
`process/1` — and reads that target's own transitions first. A target that does not resolve is
refused, so the explanation is always about the thing you named; at a past coordinate
(`why service nginx --at -1h`, or standing there with `at`), a target the history does not hold
is `temporal.not_recorded`:

```text
local://~ > why process 1
local/process/systemd has no recorded state transition at or before the coordinate

cause
  unknown

coverage
  uncertain
local://~ > why service nonesuch
ono: error: Ono-Sendai-E1001 spatial.not_found no place is called `service/nonesuch`
  help: `find place <text>` searches the spatial index (spec v0.4 §6.8)
```

An AI assistant may one day read all of this and offer a hypothesis; a hypothesis is a typed
inference with its model, inputs and confidence, and it can never become a causal edge.

## What a look at the past costs

A query over a large window still costs the window. v0.5 §32.3 asks 150 ms for
`changes --since 1h` and 100 ms for `timeline --since 15m`; on the v0.6.6 release's measuring host
(a 2-core i7-6600U under load) `changes --since 1h` holds that up to windows of about 5,000 events
(175 ms at 7,000, 384 ms at 20,000), and `timeline --since 15m` takes 192 ms at 100,000 events.
Those misses are stated in the release notes.

**Historical reconstruction reads up to now.** A historical `look`, `near`, `enter`, `map` or `why`
reads from the nearest trusted checkpoint to the present — and without a checkpoint, the scope's
whole history — because the "next observed" value that closes an interval is drawn from after the
coordinate. `find place` at a past coordinate reads up to retention (ADR-1067).

## Results and command history

Two other kinds of history live beside the temporal ledger, and neither is evidence about the
machine:

- **Result references** — `@-1`, `@-2`, … — reach the values earlier commands of *this session*
  produced. They are a bounded cache, and since v0.7 an entry also expires by age
  (`limits.history_result_age_ms`, one day by default). A reference past retention fails with
  `Ono-Sendai-E2001 result.expired`, one that never had values with
  `Ono-Sendai-E2002 result.not_retained`; nothing is run again to answer either. See
  [Output and Rendering](Output-and-Rendering).
- **The command history file** holds what you typed. Since v0.7 its lines are format 2
  (`ono.history-entry/1`): beside the command they carry the context it ran in — `link`, `place`
  and `at`, the historical instant the session stood at — a result reference, a result summary
  and, for a mutation, what it changed. No result value is written, and every field passes the
  redaction the command text passes.

## Remote hosts and plugins

A linked host may offer current snapshots only, live events, real history, or nothing temporal at
all, and the negotiation says which. Two hosts' events are ordered only where evidence orders
them — a shared sequence, a request and its response, a known causal link — and a clock offset
above `temporal.remote.clock_uncertainty_warn` is shown as uncertainty, never smoothed away.

Temporal access for a KUANG/11 package is capability-controlled, and current access does not
imply historical access: `temporal.read.history`, `temporal.read.evidence`,
`temporal.contribute.events`, `temporal.contribute.causality` and `temporal.recorder.manage` are
separate grants. A package's causal claims are capped at `asserted`.

## Errors

The family is E1301–E1314. v0.5's specification numbers it E1101–E1114, a block already spent;
the names are kept exactly, so match on names (ADR-0610).

| Code | Name | When you meet it | What to do |
|---|---|---|---|
| E1301 | `temporal.invalid_time` | a future instant, an unparseable selector, a reference no retained event ever had | `timeline` shows valid references |
| E1302 | `temporal.not_recorded` | nothing covered that time and scope; the message lists what each source reaches | `start recorder` begins retaining history — it does not create history nobody observed |
| E1303 | `temporal.out_of_retention` | it was recorded, and retention removed it — an event this session showed and the ledger has since dropped included | the message names the earliest instant still held |
| E1304 | `temporal.read_only` | a mutation in the past | `now` |
| E1305 | `temporal.present_only` | an external program in the past | `present <program>`, or `now` |
| E1306 | `temporal.ambiguous_event` | a reference or query matched several equally valid events; the help lists them | a longer reference |
| E1307 | `temporal.store_unavailable` | the store cannot be opened, or recording was asked for and could not start | `get recorder` says why |
| E1308 | `temporal.store_corrupt` | a read met damage, or the whole-file check failed; the interval becomes a gap and the rest of the shell keeps working | `get recorder`; `remove temporal-history --confirm` as a last resort |
| E1309 | `temporal.permission_denied` | history exists and this session may not read it | |
| E1310 | `temporal.unsupported_source` | no source can reconstruct that kind of thing — past directory contents, for one | a snapshot provider or a package that carries it |
| E1311 | `temporal.coverage_gap` | the question needs an interval with a material gap in it | a narrower window |
| E1312 | `temporal.clock_uncertain` | a strict order between hosts the evidence cannot establish | |
| E1313 | `temporal.recorder_not_running` | `stop recorder` with nothing running | |
| E1314 | `temporal.recorder_already_running` | a start carrying settings the running recorder is not using; a plain second `start recorder` reports the running recorder | `stop recorder`, then `start recorder` |

---

Next: [Changing Things](Changing-Things).
