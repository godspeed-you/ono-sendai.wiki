# FAQ

**Is this PowerShell for Linux?**

It takes the one idea PowerShell got right — objects survive the pipe — and drops the ceremony
Unix people bounced off. Verbs are terse, the grammar is small, external programs are
first-class, and nothing is `Get-ChildItem`. Where PowerShell wraps .NET, Ono wraps the kernel:
procfs, netlink, NSS, systemd over D-Bus.

**Can I use it as my daily shell?**

Yes, with a caveat. Running programs, pipes, redirection, globbing, job control, PTYs, history
and completion all work, and the project's acceptance suite proves a full working session with
`ono` as a login shell. Functions, aliases and command substitution work (see
[Scripting](Scripting)), but the syntax is not POSIX and your `.bashrc` will not port. Try it
in a terminal for a week before you `chsh`.

**Does everything `help` describes actually run?**

Yes. As of Ono 0.8.0 `get command | count` says 229, and every one of them answers with a real
behaviour. What differs from command to command is *depth* — `watch socket` polls, `enter
container` narrows what later commands ask for and enters no namespace, the recorder keeps only
Ono's own actions — and a handful of known defects, each named with its issue. See
[What Is Not Built Yet](What-Is-Not-Built-Yet) for the honest map. The release's own acceptance
suite, 409 cases, is green.

**What is all this `look` / `enter` / `map` business?**

v0.4's headline: the machine has a geography you can stand in and move through. `look` says
where you are, `near` what is adjacent, `enter` and `follow` move you, `map` draws the graph.
The point is that you can find the listening web service **without knowing that it is nginx**.
Start at [Spatial Navigation](Spatial-Navigation). If you want none of it,
`set config spatial.enabled = false` leaves the typed shell entirely intact.

**`look` used to be a Unix program. What happened to it?**

The bare name now belongs to the spatial command, and util-linux `look(1)` stays reachable as
`exec:look`. `find` was left alone — it is still findutils, and the spatial search is
`find place`, beside `find file`.

**Is there a full-screen mode?**

Since v0.8, `ono deck`: the result you are looking at, one side view (context, history, help,
jobs, provenance) and the shell's own command line on one screen. It runs the same commands
through the same session, and F10 or Alt-Q continues that session at the normal prompt. It is
opt-in, and it needs a terminal of at least 60×16 with cursor addressing; anywhere else it says why
in one line and starts the normal shell. The core build has no Deck. See [The Deck](The-Deck).

**What window is `process.cpu` a share over?**

Its own lifetime, and the record says so — `cpu_window` is beside it:

```text
local://~ > get process | take 1 | select name cpu cpu_window | to json
[{"name":"systemd","cpu":0.26272640086203103,"cpu_window":"85157030000000ns"}]
```

A CPU share is a rate, and one procfs read cannot produce an *instantaneous* one — so plain
`get process` gives you the lifetime average and names its window. For the rate over a short
window, ask for one: `get process --sample 500ms` reads the counters, waits half a second, and
answers the share over exactly that interval. `watch process` does the same continuously.

**Does `--user root` actually filter?**

It does now:

```text
local://~ > get process --user root | count
VALUE
174
```

`--user`, `--group`, `--tree` on `get process`, the `find file` options, `get route
--table/--family`, `get filesystem --mounted`, `trace socket --port` and `to --human` all reach
their provider. `where` remains the more expressive tool when an option does not say what you
mean.

**Does it work on macOS or BSD?**

No. Linux only, and unapologetically so — the providers talk to Linux interfaces directly
rather than through a lowest common denominator.

**Is it a rewrite of coreutils?**

Explicitly not. `cat`, `cp`, `rm`, `grep` and `awk` are one word away and always will be. Ono
adds structure where the system already has it and stays out of the way everywhere else.

**Can it read JSON from my program?**

Yes, when you say so: `curl -s … | from json | where status == "open"`.

**Then how does `ps | where cpu > 5` work?**

Through a declared adapter. For a set of well-known programs — `ps`, `df`, `ss`, `git log`,
`journalctl`, `ip`, `lsblk` and more — an adapter states which invocations it understands,
rewrites them into the program's machine-readable form where there is one, and decodes that into
the same types a native provider produces. It is applied only when the next stage wants objects,
`explain` shows the decision, and an invocation the adapter does not know is refused by name.
Nothing is guessed out of a table. `raw <program>` switches it off. See
[External Command Adapters](External-Command-Adapters).

**Can I pipe objects into a normal program?**

Only through an explicit representation:

```text
get process | to json | jq '.[0].name'
```

Piping objects straight into a program is a type error with the fix in the message — the
alternative would make a table's layout into an API by accident.

**Is `to json | from json` lossless?**

Deliberately not. The data survives; the schema identity and provenance do not. `to` writes an
interop encoding for readers that have never heard of Ono, and provenance stays reachable
through `inspect`.

**How do I run something as root?**

`sudo ono -c '…'`, or run the session as root. There is no persistent elevated context in this
build — the design sketches one with an unmissable prompt, and it is not built. `explain` names
the privilege a command needs before you run it, and an unprivileged attempt is one `failed`
row with `io.permission_denied` and exit status 1, never a half-done change.

**Is it safe to run destructive things?**

Safer than you would expect, and not because it nags. A bulk mutation over more targets than
`safety.confirm.bulk_threshold` (100 by default; `set config` changes it) fails with
`safety.confirmation_required` unless you write `--confirm`; a destructive command such as
`stop socket` or `remove file` on a glob needs `--confirm` in a script; scripts never get a
prompt, they get the error; and `explain` shows the risk class and privilege before anything
runs. A plugin's command declared `risk: destructive` needs `--confirm` on every run, at a
terminal too, exactly as `protect` does *(new in v0.6.5)*. Every mutation answers with one row per
target, and any `failed` row makes the exit status 1.

For a change you want to read before it happens, `plan` it. `plan remove file …` changes nothing
and shows what it would touch, what would protect it and what would stay irreversible; `apply`
creates the recovery point immediately before the change, stops if the world moved since you
read the plan, and checks the result against the world; `recover` plans the way back and names
whatever newer state it would discard before it discards it. A ZFS or Btrfs snapshot or a copy
in Ono's own store is the recovery point; a killed process or a served request is never
recoverable, and the plan says so. See [Changing Things](Changing-Things).

**Why does an error say "`the same error for N more values`"?**

Because an error in a predicate is raised per value, along with the identity of the value it
happened to. Since v0.7 a failure several values raise alike is printed once, with that count and
the first `target:`; failures that say different things are each reported. On the read side, the
same per-value design is what keeps "this process exited while I was reading it" from failing the
whole pipeline.

**What is KUANG/11?**

The extension runtime, named after the icebreaker in *Neuromancer*. Ono is the deck; KUANG/11 is
what you load into it. A package runs as a WebAssembly component or as a confined process, is
installed by name with a prompt in plain words, and contributes commands that join the registry.
The whole lifecycle runs — `find`, `install`, `verify`, `inspect`, `load`,
`get`/`set permission`, `grant`/`revoke capability`, `get audit`, `unload`, `remove`. See
[Plugins KUANG 11](Plugins-KUANG-11).

**Are the AI features real?**

The plumbing is; no intelligence ships. The model broker is built: list the model programs or
endpoints you want in `~/.config/ono/kuang/models.yaml` and `get model` shows them, with their
data policy, and a plugin granted `model.infer` can ask one through the broker, which classifies
and redacts what leaves the machine. No assistant exists yet: `get assistant` and `get finding`
are typed, empty tables, and `ask assistant nobody "hello"` refuses with
`no loaded assistant answers to `nobody``. Native assistance is the v0.10 specification, written
and not built.
The design rule is worth repeating anyway: no fake intelligence, and the shell never guesses
destructive intent from vague text.

**Where is my history?**

Your *command* history is `~/.local/state/ono/history.jsonl`, one JSON object per line, with the
command, working directory, exit status, duration and session id. Ctrl-R searches it.

The *machine's* history is another thing: what Ono can say about the past is what something
recorded, and the recorder that keeps it is off until you `start recorder`. See
[Time and History](Time-and-History).

**Why is the prompt a URL?**

Because you are, in a real sense, somewhere: `local://~`, `local:///etc`,
`local/compute/processes://~/work git:main`, `prod-db://~`. The link and your current place, the
working directory, and the git branch — every one of them changes the prompt when it changes.
Nothing narrows a mutation invisibly.

**Can I customise the prompt / theme / colours?**

Yes. `theme.name` picks a theme the build ships (`ono`, `neon`) or one you write as
`themes/<name>.toml` beside your config, `prompt.vcs` turns the `git:<branch>` segment off, and
`prompt.path` (`smart`, `full`, `name`) shapes the working directory, read since v0.7.
`NO_COLOR` removes the colour and keeps the layout; `--plain` gives plain, line-oriented output.
See [Configuration](Configuration) and [Output and Rendering](Output-and-Rendering).

**Why is it so fast to start?**

Nothing is eager: providers are built on first use, the command registry is a compile-time
table, no plugin loads at startup, and history is not read until you reach for it. A cold start
takes single-digit milliseconds — 7.48 ms median for v0.8.0 on the reference host — and every
release is measured against the one before it ([Under the Hood](Under-the-Hood)).
The one thing an *interactive* start does do is draw the spatial horizon — one `look`, bounded
by `look`'s own budget, and never in a script. `spatial.startup_horizon = false` if you would
rather it did not.

**Who is it for?**

People who administer Linux machines and are tired of reconstructing structure the kernel
already had. If `awk '{print $2}'` is in your muscle memory *and* it annoys you, that is the
target audience exactly.

**Can I contribute?**

Read `AGENTS.md` in the repository first — the project has an unusually specific development
contract, including "no test, no code" and a specification that is immutable by design. See
[Under the Hood](Under-the-Hood).

**Is the name a reference?**

Ono-Sendai builds the cyberspace decks in Gibson's Sprawl, and KUANG Grade Mark Eleven is the
icebreaker Case rides through Straylight's ICE. The project also wrote down what the aesthetic
is *not* allowed to do: no `ACCESS GRANTED` on a successful `ls`, no fake scanning, no matrix
rain, no artificial keystroke delay. If a live table looks alive, it is because processes are
dying in it.

---

Still stuck? [Troubleshooting](Troubleshooting).
