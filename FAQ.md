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

Yes. In v0.4.0 `get command | count` says 188, `get command | where phase == "planned" | count`
says 0, and every one of them answers with a real behaviour. What differs from command to
command is *depth* — `trace container` knows only the image edge, packages come from dpkg/apt
only, the wasm plugin tier does not exist. See
[What Is Not Built Yet](What-Is-Not-Built-Yet) for the honest map, including the one acceptance
case this release ships red.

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

**What window is `process.cpu` a share over?**

Its own lifetime, and the record says so — `cpu_window` is beside it:

```text
local://~ > get process | take 1 | select name cpu cpu_window | to json
[{"name":"systemd","cpu":3.1010720034379844,"cpu_window":"191833340000000ns"}]
```

A CPU share is a rate, and one procfs read cannot produce an *instantaneous* one — so `get
process` gives you the lifetime average and names the window rather than implying it is "now".
For a rate over the last few seconds, `watch process` takes two samples and diffs them. (In
v0.3 this field was simply `null`.)

**Does `--user root` actually filter?**

It does now:

```text
local://~ > get process --user root | count
VALUE
154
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

Yes, when you say so: `curl -s … | from json | where status == "open"`. Ono never guesses a
schema out of somebody's stdout.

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
runs. Every mutation answers with one row per target, and any `failed` row makes the exit
status 1.

**Why do my errors repeat once per row?**

Because an error in a predicate is reported per value, along with the identity of the value it
happened to. Read the first line. On the read side, that same design is what keeps "this
process exited while I was reading it" from failing the whole pipeline.

**What is KUANG/11?**

The extension runtime, named after the icebreaker in *Neuromancer*. Ono is the deck; KUANG/11 is
what you load into it. The whole management lifecycle runs — `verify`, `inspect`, `find`,
`install`, `load`, `grant`/`revoke capability`, `get audit`, `unload`, `set plugin --enabled`,
`remove` — and a loaded package's commands are called as `package:command`. See
[Plugins KUANG 11](Plugins-KUANG-11).

**Are the AI features real?**

The tables are; the intelligence is not. `get assistant`, `get model` and `get finding` answer
as typed, empty tables, and `ask assistant nobody "hello"` refuses with
`no loaded assistant answers to `nobody``. No assistant or model provider ships with the shell.
The design rule is worth repeating anyway: no fake intelligence, and the shell never guesses
destructive intent from vague text.

**Where is my history?**

`~/.local/state/ono/history.jsonl`, one JSON object per line, with the command, working
directory, exit status, duration and session id. Ctrl-R searches it.

**Why is the prompt a URL?**

Because you are, in a real sense, somewhere: `local://~`, `local:///etc`,
`local/compute/processes://~/work git:main`, `prod-db://~`. The link and your current place, the
working directory, and the git branch — every one of them changes the prompt when it changes.
Nothing narrows a mutation invisibly.

**Can I customise the prompt / theme / colours?**

Partly, as of v0.4. `theme.name` picks a theme the build ships (`ono`, `neon`) or one you write
as `themes/<name>.toml` beside your config, and `prompt.vcs` turns the `git:<branch>` segment
off. `prompt.path` is still recorded rather than read, so the *shape* of the path is not yours
to choose yet. `NO_COLOR` works. See [Configuration](Configuration).

**Why is it so fast to start?**

Nothing is eager: providers are built on first use, the command registry is a compile-time
table, no plugin loads at startup, and history is not read until you reach for it. `ono -c true`
returns in single-digit milliseconds, and the acceptance suite measures it rather than assuming.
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
