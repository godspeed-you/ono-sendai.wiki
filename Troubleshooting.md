# Troubleshooting

Symptom first, cause second, fix third. As of Ono 0.6.3 every declared command runs, so the
surprises left are about depth and about a handful of known defects. See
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
    PID  NAME           CPU
   2329  gnome-shell  17.6%
2471336  2.1.286       7.8%
```

Or follow it live: `watch process --every 2s | where kind == "changed" | where process.cpu > 10`.

---

**`get socket | where local.port == 22` — does that work?**

Yes: endpoint fields resolve inside a predicate, and a port compares with an integer
(`where local.port > 1000`). `get socket 22` is the shorter spelling for one port.

---

**"`ono.selection/1 declares 'name' twice`"**

Two field paths in one `select` end in the same word — usually `name` and `user.name`. Rename
one with a record literal:

```text
get process | select pid name {user: user.name}
```

---

**"`unknown field 'cpy' on Process`" before anything ran**

That is the point. Field names are checked against the declared schema before the producer
starts. Read the suggestion; it is usually right.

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
ono: Ono-Sendai-E0301 io.not_found no path matches `*.zzz`
  quote the pattern to pass it through literally, or check the directory you are in. A pattern that matches nothing is refused rather than passed on as a filename (ADR-0019).
```

---

**"`a live stream needs a representation when nobody is watching`"**

You sent a `watch` somewhere that is neither a terminal nor a serialiser. Add `| to jsonl`, which
writes each event as it arrives, or bound it with `take`. `| to json` writes one array when the
stream ends, which on a `watch` without a `take` is never.

---

**"`count needs input that ends`"**

A bounded transform met an unbounded stream. `watch … | take 20 | count`. `measure` without
`--median` or `--percentiles` needs no bound: it answers after every value.

---

**`measure` says `median: null`**

Since v0.6.3 a plain `measure` keeps constant state and reports `median` and `percentiles` only
when asked: `… | measure memory --median`, or `--percentiles [90, 99]`. Asking holds the whole
distribution again, inside `limits.materialize_items`.

---

**`Ono-Sendai-E0201 type.mismatch … is declared `string`, and its value is a `list``**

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

**A wall of identical error lines**

An error inside a `where` predicate is reported once per value. Read the first line; the rest
are the same. Errors on a *stream* — a process that exited mid-read, a directory you cannot
enter — are per-value on purpose, and the stream keeps going.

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

**My config file printed `there is no setting …` at startup**

`set config` only accepts the settings the catalogue declares — `get config` lists all 70, and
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
is left is objects whose schema identity does not actually distinguish them: two `none`-source
filesystems with no uuid, or two mounts sharing a target (#167). They get matched against each other and reported `changed`. Read `left` and `right` in
the JSON to see whether the difference is real.

---

**The shell printed a config error at startup and started anyway**

By design. A bad setting never stops the shell from starting, because a shell that will not
start has taken away the tool that could fix its config. Use `--no-config` for a guaranteed
clean session.

---

**No colour**

`NO_COLOR` is set somewhere, or `TERM` is `dumb` or empty, or output is not a terminal. Colour
is only ever emitted to a capable terminal.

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
hand, or upgraded to a shell with a different engine (every upgrade to v0.6.2, and every upgrade
from v0.6.2 to v0.6.3, does this once).
The message ends with the exact command; run it:

```text
run `kuang-compile /home/you/.config/ono/plugins/<package>/runtime/<component>.wasm`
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
ono: Ono-Sendai-E0911 adapter.required_for_structured_pipeline `count` is defined over objects, and no adapter can give `ls /nonexistent` structured output
  `raw ls /nonexistent` runs the program as typed; `ls /nonexistent | from <format>` decodes its output yourself; `get command ls` lists what adapts it
```

`raw <program>` runs it as typed, bytes in and bytes out; `… | from json` (or `yaml`, `csv`)
decodes it yourself. See [External Command Adapters](External-Command-Adapters).

---

**`Ono-Sendai-E1302 temporal.not_recorded`**

You asked about a time and scope nothing observed. The message says what each source reaches.
`start recorder` begins retaining history from now on; it cannot create history that nobody
observed, and in 0.6.3 it retains Ono's own actions, not process or service state. See
[Time and History](Time-and-History).

**`changes --since …` printed nothing.** With the recorder off that is a known defect, and means
*unknown*, never "nothing changed". Check `get recorder` first.

---

**`Ono-Sendai-E1304 temporal.read_only` / `E1305 temporal.present_only`**

The prompt says `[PAST]` or `[PAST?]`: the session is standing in the past, where nothing
mutates. `now` returns; `present <program>` runs one program in the present without leaving.

---

**`Ono-Sendai-E0104 resolve.not_in_build`**

You are running the static core build, which leaves out the spatial, temporal, change, adapter,
remote, graph, container, systemd and KUANG/11 tiers. The message names the tier. Install the
full package for those commands (see [Install](Install)).

---

**`ono -c '…' | head` printed a panic about a broken pipe**

A known defect of the builtins that print text, `help` among them (#282): when the reader has
already gone, `ono -c 'help' | head -c0` panics writing to stdout and exits 101. A pipeline of
native stages ends with 141 instead, and a closed *stderr* no longer panics anything (since
v0.6.3). The output that reached `head` is correct. Redirect into a file first, or let the reader
consume everything.

---

**Something is genuinely wrong**

`inspect` the value, `explain` the pipeline, and check `help <command>` for the SAFETY block —
privilege, capability and provider. If a provider emitted something outside its own schema you
will get `Ono-Sendai-E0403 provider.schema_violation`, which is a defect worth reporting with the
`inspect` output attached.

---

Back to [Home](Home), or on to [Errors and Exit Codes](Errors-and-Exit-Codes).
