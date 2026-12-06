# Troubleshooting

Symptom first, cause second, fix third. As of Ono 0.8.0 every declared command runs, so the
surprises left are about depth, about a handful of known defects, and about refusals that are
deliberate. Every error reads `ono: error: <code> <name> <message>`, followed by labelled lines
such as `target:`, `caused by:` and `help:`. See
[What Is Not Built Yet](What-Is-Not-Built-Yet) for the full map, and
[Errors and Exit Codes](Errors-and-Exit-Codes) for every error by name.

---

**"`no provider answers`", or `Ono-Sendai-E0401 provider.unavailable`**

The target exists and the system behind it is not there: no systemd-logind for `get session`,
no container engine socket for `get container` (the message names the sockets it tried), neither
dpkg/apt nor the RPM database (`dnf`, `yum`, `zypper`) for `get package`. In the static core
build, `get service` answers the same way. Not a configuration problem on your side, and not a missing feature —
the refusal names what it looked for.

---

**`get process --user root` returns the wrong set**

It should not: `--user`, `--group`, `--tree`, `find file --name/--depth/--kind`, `get route
--table/--family`, `get filesystem --mounted`, `trace socket --port` are all honoured now. If
an option seems ignored, `explain` shows what the provider was asked; and `where` still works
as a second opinion:

```text
get process | where user.name == "root" | count
```

---

**`where cpu > 20` matches nothing I expected**

`cpu` in `get process` is the share over the process's whole lifetime — `cpu_window` says how
long that is — so a process that is busy *right now* but has been idle for a day scores low. For
the rate over a short window, ask for a sample; the command takes at least that long:

```text
local://~ > get process --sample 500ms | where cpu > 5 | select pid name cpu | take 3
    PID  NAME            CPU
   5796  gnome-shell    9.7%
2634426  ono            7.7%
```

Or follow it live: `watch process --every 2s | where kind == "changed" | where process.cpu > 10`.

---

**`get socket | where local.port == 22` — does that work?**

Yes: endpoint fields resolve inside a predicate, and a port compares with an integer
(`where local.port > 1000`). `get socket 22` is the shorter spelling for one port.

---

**"``ono.selection/1 declares `name` twice``"**

Two field paths in one `select` end in the same word — usually `name` and `user.name`. Rename
one with a record literal:

```text
get process | select pid name {user: user.name}
```

---

**"``unknown field `cpy` on Process``" before anything ran**

That is the point. Field names are checked against the declared schema before the producer
starts. Read the suggestion; it is usually right:

```text
local://~ > get process | where cpy > 1
ono: error: Ono-Sendai-E0202 type.unknown_field unknown field `cpy` on Process
  help: perhaps: cpu
```

---

**"`cannot compare bytesize and duration`"**

Units have dimensions. `512MiB` and `10s` do not compare. Also check that your suffix touches
the number: `512MiB` is one token, `512 MiB` is two.

---

**My variable holds nothing useful after `let x = <pipeline>`**

It should hold the pipeline's values: `let n = get process | count; echo $n` prints the count,
and `$(printf hello)` substitutes the output. If you see an exit status instead you are on a
build older than the one this wiki documents.

---

**A variable I set inside an `if` is empty afterwards**

A name *first* bound inside a block stays local to that block; `let` on a name that already
exists outside rebinds it (ADR-0119). Bind it before the block — `let found = false; if … {
let found = true }` — and the counter idiom `let i = 0; while $i < 3 { let i = $i + 1 }`
terminates with `$i` at 3.

---

**`each { … }` — what is the item called?**

`@`: `get process | each { @.pid }`. `$_` is not a name the shell knows.

---

**`get file *.md` finds nothing**

It should find every match — globs are resolved by the shell for native selectors too. A glob
that matches nothing is refused, and nothing reaches the command as a filename:

```text
local://~ > get file *.zzz
ono: error: Ono-Sendai-E0301 io.not_found no path matches `*.zzz`
  help: quote the pattern to pass it through literally, or check the directory you are in. A pattern that matches nothing is refused rather than passed on as a filename (ADR-0019).
```

---

**"`a live stream needs a representation when nobody is watching`"**

You sent a `watch` somewhere that is neither a terminal nor a serialiser. Add `| to jsonl`, which
writes each event as it arrives, or bound it with `take`. `| to json` writes one array when the
stream ends, which on a `watch` without a `take` is never.

---

**"`` `count` requires finite input; the upstream is declared unbounded ``"**

`Ono-Sendai-E0801 stream.unbounded_operation`: a bounded transform met an unbounded stream. `watch … | take 20 | count`. `measure` without
`--median` or `--percentiles` needs no bound: it answers after every value.

---

**`measure` says `median: null`**

Since v0.6.3 a plain `measure` keeps constant state and reports `median` and `percentiles` only
when asked: `… | measure memory --median`, or `--percentiles [90, 99]`. Asking holds the whole
distribution again, inside `limits.materialize_items`.


---

**`` Ono-Sendai-E2001 result.expired `` for `@-N`**

The result history is bounded *(new in v0.7)*: a result leaves it when `limits.history_results`,
`limits.history_bytes_total` or its age (`limits.history_result_age_ms`, one day by default) says
so, and the metadata names which. A reference that no longer answers fails; nothing is run again
to answer it. `E2002 result.not_retained` means there was no result that far back. Run the command
again for its current answer, or keep the values you need with `let`. See
[Errors and Exit Codes](Errors-and-Exit-Codes).
---

**`` Ono-Sendai-E0201 type.mismatch `--verb` of `get command` is declared `string`, and its value is a `list` ``**

An evaluated argument — `(…)`, `[…]`, a `$variable` — has to fit the type its option or selector
declares (since v0.6.3). Before, `get command --verb ["get"]` dropped the filter silently and
answered the whole registry. Give it the declared type: `--verb get`, `--verb ("get")`, or a
variable holding a string. `help <command>` lists what each parameter takes.

---

**`a background job cannot change the working directory`**

`cd`, `enter <dir>` and a restoring `leave` inside a job (`my_function &`, `… | each { … } &`)
are refused, because the job shares the shell's one working directory. Change directory before
you background the line, or give the program its directory: `make -C <dir>`,
`sh -c 'cd <dir> && …'`.

---

**`` `history.result_cache` is a retired name for `limits.history_bytes_total` ``**

An older config file sets the spec's name for the result-history ceiling. The value is applied to
`limits.history_bytes_total`, and the shell says so once per session. Rewrite the line as
`set config limits.history_bytes_total = …`; the same goes for `ONO_HISTORY_RESULT_CACHE`, which is
read as `ONO_LIMITS_HISTORY_BYTES_TOTAL`.

---

**`Ono-Sendai-E1103 resource.materialization_limit … its budget admits nothing`**

`limits.materialize_items` or `limits.materialize_bytes` is `0`, and zero means no values
permitted, never unlimited. A stage that must hold its input — `sort`, `group` — refuses before
it reads anything; `count`, `reduce` and a plain `measure` hold nothing and still answer. Raise
the limit deliberately, or leave the stage out.

---

**A mutation printed `failed` — did the script notice?**

Yes: any `failed` row makes the exit status 1. The rows are still there for the detail:

```text
… | stop process | where status == failed | select target error | to json
```

`select error.code` reaches into the error and gives you the code string
(`[{"code":"Ono-Sendai-E0301"}]`).

---

**"`would act on 387 objects, which is more than the bulk threshold of 100`"**

The safety net working. Nothing changed. Narrow the selection, or add `--confirm` if you meant
it. Scripts never get a prompt — they get this error instead, by design. The threshold is
`set config safety.confirm.bulk_threshold = N`.


---

**`Ono-Sendai-E0701 safety.confirmation_required` from a plugin's command**

Since v0.6.5 a contributed command declared `risk: destructive` needs `--confirm` on every run —
in a script, in a background job and at a terminal alike — exactly as a core command such as
`protect` or `stop socket` does. The refusal comes before the package is loaded or sent anything,
its help line names the spelling, and nothing prompts. The Kubernetes provider's
`remove k8s-resource` is such a command, so even its default server dry run is written
`remove k8s-resource --context prod --kind ConfigMap --name stale --confirm`. See
[Plugins](Plugins-KUANG-11).

---

**`Ono-Sendai-E1807 recovery.coverage_insufficient` on a package plan**

`--protection require` refuses every package plan: no first-party provider maps a package's files
to a persistence domain, so a package change cannot be protected, and the help names the domains
left uncovered. Plan it under the default policy and read what the plan says stays irreversible.
See [Changing Things](Changing-Things).
---

**One error, and "`the same error for 296 more values`"**

An error inside a `where` predicate is raised once per value. Since v0.7 a failure several values
raise alike is printed once, with a line counting the others and the `target:` it first happened
to; failures that say different things are each reported:

```text
local://~ > get process | where memory > 10s
ono: error: Ono-Sendai-E0203 type.invalid_unit cannot compare bytesize and duration: incompatible units
  the same error for 296 more values
  target: ono.process/1 {pid: 1, started: 2026-12-05 15:18:54 +01:00}
```

Errors on a *stream* — a process that exited mid-read, a directory you cannot enter — are
per-value on purpose, and the stream keeps going.

---

**`link host` fails**

Over `ssh`, `ssh -o BatchMode=yes -T -- <host> ono --agent` has to work: your key must already be
accepted (no prompts, ever), and `ono` must be installed on the far side. If it is not, use
`--agentless` — a reduced provider set built from standard commands. To see links working
without any of that:

```text
link host loop --transport local
```

Over the `tcp` transport, `Ono-Sendai-E0702 safety.policy_denied` means the host is not pinned —
that is deliberate. Get its fingerprint (`ono --agent --print-host-key` on the far side), check
it by some other means, then `add host-key <host> --fingerprint sha256:…`. `E0603` means the key
*changed*, which is a different and more serious thing. See [Remote Links](Remote-Links).

---

**`Ono-Sendai-E1202 remote.unauthorized` from a listening agent**

The handshake worked and the agent does not know you: authentication proves who you are, and
authorization is the agent operator's separate decision. The refusal carries your fingerprint
(`ono --print-peer-key` prints it too). Send it to the operator over a channel you already trust;
on the agent's host they run `add client-key sha256:… --label <name>`, which grants observation,
and `set client-key sha256:… --allow <capability>` for one action at a time. There is no flag
that skips this.


---

**`Ono-Sendai-E1203 remote.capability_denied … denied_because: read_not_granted`**

Since v0.7.1 observation excludes file content and environment values: a client added with
`add client-key` is refused `read file`, `tail file` and `get env` over the link, and is not
offered `env` at all. The operator grants them by name, on the agent's host:

```text
set client-key sha256:… --allow file.read --allow env.read
```

`--allow` sets the exact list, so name every capability the client keeps in the same command.
A narrower grant applies to the client's next connection. See
[Remote Links](Remote-Links).

---

**`ono --agent --listen` exits at once, printing a configuration problem**

Since v0.6.6 a listening agent reads `/etc/ono/config.ono`, then your `config.ono` (or the file
`--config` or `ONO_CONFIG` names), then the `ONO_*` environment, as the shell does — and any
problem in any layer, such as an unknown key, a file that does not parse or a value out of range,
is printed and the agent exits before it opens a socket. A broken `/etc/ono/config.ono` stops
every user's listener. Fix the line it names; `--no-config` before `--agent` reads no file and
still applies `ONO_LIMITS_REMOTE_*`. The shell itself and `--agent` over stdio keep reporting and
continuing.
---

**My config file printed `there is no setting …` at startup**

`set config` only accepts the settings the catalogue declares — `get config` lists all 84, and
`get config spatial.` narrows to a prefix. An unknown key is E0202 at every startup and is
ignored; `get config --problems` lists the same diagnostics. Remove the line. See
[Configuration](Configuration) for which settings actually have an effect.

---

**`watch container | take 1` answers a row with `container: null`**

That is the snapshot of an empty listing: the engine is reachable and has no containers. The
same for `watch host` with no hosts. A real object arrives as the next `added` event.

---

**`diff` reports a change I cannot find**

Two fresh snapshots of the same thing compare equal — `get user | diff (get user)` is `[]`. What
is left is objects whose identity key does not distinguish them: filesystems with no uuid key on
`[uuid, source]`, so two tmpfs filesystems, or two `none`-source ones, are matched against each
other and reported `changed`. `get filesystem` counts each superblock once since v0.6.4 (#167);
`diff` over them still misfires. Read `left` and `right` in the JSON to see whether the
difference is real.

---

**The shell printed a config error at startup and started anyway**

By design. A bad setting never stops the shell from starting, because a shell that will not
start has taken away the tool that could fix its config. Use `--no-config` for a guaranteed
clean session.

---

**No colour, or a plain look I did not ask for**

`NO_COLOR` is set somewhere (or `--no-color`), `--color=never`, or output is not a terminal. Since
v0.7 `NO_COLOR` removes the colour and keeps the fitted layout. Plain, line-oriented output with
nothing repainted in place comes from `--plain` or `render.tty = plain`. A dumb terminal — `TERM`
set to `dumb`, `unknown` or empty, or no `TERM` at all — wins over every override: no colour, no
cursor movement, ASCII and no completion. `inspect presentation` shows what the shell decided. See
[Output and Rendering](Output-and-Rendering).


---

**The terminal is left in a strange state after a program**

Since v0.7 Ono puts back the cursor, the keypad, and mouse and focus reporting before the next
prompt. Where a program left more behind, `set terminal sane` *(new in v0.7)* restores the
attributes the shell started with and, at a terminal that can be driven, the main screen,
bracketed paste, autowrap, the character set, insert mode, reverse video and the scroll region.
Where the terminal belongs to another process group it writes nothing and fails with `io.busy`.
`stty sane` or `reset` from outside are the last resort.

---

**`ono deck` printed one line and started the normal shell**

The Deck *(new in v0.8)* needs a real terminal of at least 60×16 with cursor addressing. Under
`TERM=dumb` or an unknown `TERM`, with `--plain` or `render.tty = plain`, with output redirected or
no terminal to read from, and inside another Deck, it says why — for example
`the Deck needs a terminal of at least 60×16 (this one is …)` — and starts the normal shell.
`deck.fallback = exit` ends with status 2 instead, for a script that has to know. The core build
has no Deck. See [The Deck](The-Deck).
---

**Tab does not complete a field name**

After `where`, `select` or `sort` it should: `get process | where na<Tab>` completes `name`
from the schema flowing into the stage. Where it cannot — after an adapted external program
such as `lsblk |` — the incoming schema is not known to completion; `type get process` shows
the fields.

---

**`look` ran a Unix program, or `look` refuses**

The bare name belongs to the spatial command; util-linux `look(1)` is `exec:look`. If `look`
answers `Ono-Sendai-E1009 spatial.unsupported`, the spatial layer is switched off —
`set config spatial.enabled = true`. It refuses rather than disappearing precisely so this is
diagnosable instead of silently becoming a word-list lookup.

---

**`enter` or `jump` says `spatial.ambiguous_selector`**

More than one place answers and none is obviously the one you meant. The error lists the
candidates. Narrow it (`follow socket :443` rather than `follow socket`), or select one from a
stream: `find place <selector> | take 1 | enter`. A script never gets a picker — ambiguity is
deterministic and fails, on purpose.

---

**`follow <name>` says "is a canonical child, not a relationship edge"**

You asked the graph a hierarchy question. `enter` walks the canonical hierarchy; `follow`
traverses relationships. `look` names the exits this place actually has.

---

**A place I was standing in says `tombstone`**

The object ended while you were there. `Ono-Sendai-E1007 spatial.destination_gone` is the
refusal for anything that needs it to still exist — it is deliberately *not*
`spatial.not_found`, which means "there is no such thing". `back` again skips to the nearest
place that still exists, and the tombstone expires after `spatial.tombstone.lifetime` (1m).

---

**`cd` did not move my place, or moved it when I did not want it to**

`spatial.follow_cwd` decides. `storage-only` (the default) synchronises only while the place is
already in the filesystem family — so a `cd` cannot end a process investigation. `always`
synchronises everywhere, `never` nowhere.

---

**`Ono-Sendai-K11105 load.component_not_compiled`**

A WebAssembly component package has no compiled artifact this shell can load: you placed it by
hand, or upgraded to a shell with a different wasmtime release. Upgrades to v0.6.2, v0.6.3,
v0.6.4, v0.6.6 and v0.7.1 each do this once; v0.6.5, v0.7.0 and v0.8.0 keep the engine.
The message ends with the exact command; run it:

```text
run `kuang-compile /home/operator/.config/ono/plugins/<package>/runtime/<component>.wasm`
```

It is harmless to run twice. If the refusal says `untrusted`, a directory above the store is
writable by other users — make it `g-w`, or point `XDG_CACHE_HOME` elsewhere. If `kuang-compile`
is not found, your shell was built from source without it:
`cargo build --release -p ono-kuang-sdk --bin kuang-compile`. See [Plugins](Plugins-KUANG-11).

---

**`Ono-Sendai-E0911 adapter.required_for_structured_pipeline`, or `E0903 adapter.unsupported_invocation`**

You piped an external program into a stage that wants objects, and no adapter can give them —
for that program, or for that combination of options (`git log -3` is E0903: the adapter knows
`git log`, not `-3`). The help line offers the ways out:

```text
local://~ > ls /nonexistent | count
ono: error: Ono-Sendai-E0911 adapter.required_for_structured_pipeline `count` is defined over objects, and no adapter can give `ls /nonexistent` structured output
  help: `raw ls /nonexistent` runs the program as typed; `ls /nonexistent | from <format>` decodes its output yourself; `get command ls` lists what adapts it
```

`raw <program>` runs it as typed, bytes in and bytes out; `… | from json` (or `yaml`, `csv`)
decodes it yourself. See [External Command Adapters](External-Command-Adapters).

---

**`Ono-Sendai-E1302 temporal.not_recorded`**

You asked about a time and scope nothing observed. The message says what each source reaches.
`start recorder` begins retaining history from now on; it cannot create history that nobody
observed, and in 0.8.0 it retains Ono's own actions — process and service state are outside it.
See [Time and History](Time-and-History).

```text
local://~ > get process --at -2s | take 1
ono: error: Ono-Sendai-E1302 temporal.not_recorded nothing recorded 2026-12-06 14:58:09 +01:00 for host:example
  help: ono.session did not answer; ono.recorder did not answer (disabled)
```

**`changes --since …` printed nothing.** With the recorder off that is a known defect, and means
*unknown*, never "nothing changed". Check `get recorder` first.

**`changes` answers `Ono-Sendai-E1101 resource.item_limit`.** Since v0.6.6 a window of more than
50,000 events is refused before it is decoded, with status 1; the metadata names the stage, the
limit and the window. Narrow `--since`/`--until`, or name a target. `look --changes` over such a
window reports its change section as `unknown` with the reason.

---

**`Ono-Sendai-E1304 temporal.read_only` / `E1305 temporal.present_only`**

The prompt says `[PAST]` or `[PAST?]`: the session is standing in the past, where nothing
mutates. `now` returns; `present <program>` runs one program in the present without leaving.

---

**`Ono-Sendai-E0104 resolve.not_in_build`**

You are running the static core build, which leaves out the spatial, temporal, change, adapter,
remote, graph, container, systemd and KUANG/11 tiers, and the Deck. The message names the tier.
Install the full package for those commands (see [Install](Install)).

---

**`ono -c '…' | head` printed a panic about a broken pipe**

In 0.8.0 `help` and the native pipelines finish quietly when the reader has gone —
`ono -c 'help' | head -c0` ends with status 0 — and a closed *stderr* panics nothing (since
v0.6.3). #282 stays open for the messages the plugin loader prints, which can still panic and exit
101 when nobody reads them. The output that reached `head` is correct. Redirect into a file first,
or let the reader consume everything.

---

**Something is genuinely wrong**

`inspect` the value, `explain` the pipeline, and check `help <command>` for the SAFETY block —
privilege, capability and provider. If a provider emitted something outside its own schema you
will get `Ono-Sendai-E0403 provider.schema_violation`, which is a defect worth reporting with the
`inspect` output attached.

---

Back to [Home](Home), or on to [Errors and Exit Codes](Errors-and-Exit-Codes).
