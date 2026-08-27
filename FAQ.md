# FAQ

**Is this PowerShell for Linux?**

It takes the one idea PowerShell got right — objects survive the pipe — and drops the ceremony
Unix people bounced off. Verbs are terse, the grammar is small, external programs are
first-class, and nothing is `Get-ChildItem`. Where PowerShell wraps .NET, Ono wraps the kernel:
procfs, netlink, NSS, systemd over D-Bus.

**Can I use it as my daily shell?**

Yes, with a caveat. Running programs, pipes, redirection, globbing, job control, PTYs, history
and completion all work, and the project's acceptance suite proves a full working session with
`ono` as a login shell. But there are no callable functions, no aliases, no command
substitution, and your `.bashrc` will not port. Try it in a terminal for a week before you
`chsh`.

**Why does `help` describe commands that do not run?**

Because the machine-readable contract is the product surface and the implementation fills in
behind it. The shell tells you the moment you try:
`declared but this build implements nothing for it`. See
[What Is Not Built Yet](What-Is-Not-Built-Yet).

**Why is `cpu` always null?**

A CPU share is a rate, and one procfs read cannot produce one. The provider says `null` rather
than inventing a zero. Two samples exist inside `watch process`, so that is where CPU numbers
come from.

**Why did my `--user root` filter do nothing?**

Provider options are accepted and ignored in v0.2.0. Filter with `where` instead. The project
wants ignoring an option to become impossible; until then, `where` is both the workaround and
the more expressive tool.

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

`sudo ono -c '…'`, or run the session as root. There is no persistent elevated context in
v0.2.0 — the design sketches one with an unmissable prompt, and it is not built.

**Is it safe to run destructive things?**

Safer than you would expect, and not because it nags. A bulk mutation over 10 targets fails
with `safety.confirmation_required` unless you write `--confirm`; scripts never get a prompt,
they get the error; and `explain` shows the risk class and privilege before anything runs. Also
worth knowing: Ono cannot delete files at all in v0.2.0.

**Why do my errors repeat once per row?**

Because an error in a predicate is reported per value, along with the identity of the value it
happened to. Read the first line. On the read side, that same design is what keeps "this
process exited while I was reading it" from failing the whole pipeline.

**What is KUANG/11?**

The extension runtime, named after the icebreaker in *Neuromancer*. Ono is the deck; KUANG/11 is
what you load into it. In v0.2.0 you can discover and load a package and call its commands as
`package:command`; everything else in the family is contracts.

**Are the AI features real?**

No. `get assistant`, `ask assistant`, `get model` and the whole model broker are contracts, not
code. The design rule is worth repeating anyway: no fake intelligence, and the shell never
guesses destructive intent from vague text.

**Where is my history?**

`~/.local/state/ono/history.jsonl`, one JSON object per line, with the command, working
directory, exit status, duration and session id. Ctrl-R searches it.

**Why is the prompt a URL?**

Because you are, in a real sense, somewhere: `local://~`, `local:///etc`,
`local://service/nginx`, `prod-db://~`. Every frame that changes *where commands run* or *what
they act on* shows up in it. Nothing narrows a mutation invisibly.

**Can I customise the prompt / theme / colours?**

Not yet. `set config` binds values nothing reads in v0.2.0. `NO_COLOR` works.

**Why is it so fast to start?**

Nothing is eager: providers are built on first use, the command registry is a compile-time
table, no plugin loads at startup, and history is not read until you reach for it. `ono -c true`
returns in single-digit milliseconds, and the acceptance suite measures it rather than assuming.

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
