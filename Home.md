# Ono-Sendai

**A typed, structured Unix shell for people who like machines.**

Welcome. You are looking at the user documentation for `ono` — a shell where `get process`
hands the next command a stream of *processes*, not a rectangle of characters that used to be
processes before someone printed them.

If you have ever written `ps aux | awk '{print $2}' | xargs kill` and felt a small, cold
worry about column four, you are the person this thing was built for.

```text
local://~ > get process | sort memory desc | take 3 | select pid name memory
   PID  NAME                MEMORY
855671  2.1.286         357.13 MiB
  2329  gnome-shell     350.89 MiB
  3595  claude-desktop  348.75 MiB
```

That table is a *rendering*. What actually travelled down the pipe was `stream<ono.process/1>`,
and the next stage gets the objects, not the pixels.

---

## New in v0.9 — live views in the Deck *(draft, not released)*

A live command in the Deck — `watch process`, `tail file`, `map --live` — is shown bound to the
execution that produces it: a backgrounded `watch process --every 1s &` becomes the view and the
command line stays free; another result can replace it while the job runs on, and the jobs side
view shows it again without running it twice. You can scroll back while values keep arriving and
press End to return to the latest; a table keeps your selection on the same object, and says so when
that object is gone. The view says what it knows: `LIVE`, `BROWSING`, `ENDED`, `CANCELLED`,
`FAILED`, and over a link `LINK LOST … continuity after that unknown`. What it keeps for scrolling
back is bounded (10,000 records / 16 MiB by default) and redacted like the history. Outside the Deck
nothing changes, except that a remote `watch` whose link is lost now ends with an error. See
[The Deck](The-Deck#live-views).

## New in v0.8 — the Deck

`ono deck` opens an optional full-screen workspace that keeps three things on one screen: the
result you are looking at, one side view — where commands run, your history, help for the command
you are typing, jobs, where a result came from — and the shell's own command line. Commands run
exactly as at the prompt, with the same parser, history and `@N` references. A result never
refreshes itself, selecting a row runs nothing, and `vim` or `less` get the real terminal and hand
it back. The normal shell stays the default; plain `ono`, scripts and pipes behave as in v0.7.1.
See [The Deck](The-Deck).

## New in v0.7.1 — security fixes

A security release with no new capability. It closes what the audit of 2026-12-04 found in
0.7.0; nine of the issues are described in published security advisories. A client observing a
listening agent reads the content of its files and the values of its environment only where they
were granted by name; a restore reaches every object through directory descriptors it holds; a
plugin's consent grants exactly the values the question showed. Component plugins need
`kuang-compile` once after the upgrade. See [Install](Install) and [Remote Links](Remote-Links).

## New in v0.7 — one path from a value to the terminal

The shell decides once what the terminal can do, draws every result through one view tree, and
turns every character from outside into a visible escape on the way out. Tables fit a narrow
terminal and mark what they left out; a result names itself — `2 Process values  result 17 (@-1)`
— and `@-1` reaches it until it expires; the second Tab explains the command being typed;
`--plain`, `--rich` and `--color` say how you want it drawn, and `inspect presentation` says why
it looks the way it does. A pipe, a file and `ono -c` now get every value, and an error reads
`ono: error: <code> <name> <message>`. See [Output and Rendering](Output-and-Rendering).

## New in v0.6.6 — remote and change stabilization

A listening agent reads the configuration the shell reads and refuses to start on a broken one;
a refused peer is told why, within a bound. A link's latency is measured when a view shows it,
`watch host` reports whether the held link answers, `map links --depth 2` draws the hop beyond,
and `follow host --resolve` follows one connection to the linked host it reaches. The temporal
ledger says what became of an event it cannot show, and `why <target>` explains the target you
name. `set package <name> --latest` updates a package, and every package name is checked before a
package manager sees it. See [Remote Links](Remote-Links), [Time and History](Time-and-History)
and [Changing Things](Changing-Things).

## New in v0.6.5 — plugins keep the host's promises

A destructive plugin command needs `--confirm` on every run, exactly as `protect` does, and a
package's declared risk can no longer sit below its capabilities. A background job runs a package
in the session's one instance; a contributed place keeps its pin and sits in the scope its package
declares; a contributed relation has a name and a cost. `get plugin` answers `ono.plugin/2`, with
measured memory and CPU time. See [Plugins](Plugins-KUANG-11).

## New in v0.6.4 — the system model answers what it names

Cgroups, namespaces, addresses and the kernel are things you can `get`. A process reaches the
endpoints it is connected to, a container or namespace boundary is marked where a place lies behind
one, and `trace container` reaches the container's processes, cgroup, namespaces and mounts. The
map searches beyond what it drew, a `where` hands the journal the comparisons it can decide at the
source, and `trace process <pid>` asks for the one process it names. Component plugins need
`kuang-compile` once after the upgrade. See [Spatial Navigation](Spatial-Navigation),
[The Map](The-Map) and [Trace and the Graph](Trace-and-the-Graph).

## New in v0.6.3 — language and contract stabilization

A stabilization release: the language and the contracts each promise one thing, and the
repository checks the promise. A **function is a pipeline stage** wherever it stands, so
`get process | mine | count` streams through the body of `mine`. **`to jsonl`** writes one JSON
document per value the moment the value arrives, which is how a live `watch` reaches a file or a
program. **`measure` holds nothing** unless you ask it for the median. A **refusal prints the
fields that decided it** — the stage, the limit, the setting. **`explain "…"` is data** you can
pipe, and it runs nothing; **`ono --complete`** answers what Tab would offer without a terminal;
**`get process --tree`** draws a tree; **`each { … } &`** is a job. See [Pipelines](Pipelines),
[Scripting](Scripting) and [Help and Discovery](Help-and-Discovery), and the upgrade notes on
[Install](Install).

## New in v0.6.2 — the verification foundation

A foundation release: it changes what the shell is built from and how it is proven. The binary
is **22 MB, down from 46**, and a size budget keeps it there. KUANG/11 components are compiled
**once, at install**, by the new `kuang-compile`, which both packages ship beside `ono`; a
component placed by hand is refused with the exact command that fixes it. A **static core
build** of about 7 MB exists for containers and embedded Linux. And the test suite, the
acceptance harness and the release tooling give the same answer on a loaded machine as on a quiet
one. See [Install](Install) and [Plugins](Plugins-KUANG-11).

## New in v0.6.1 — one piece

A polish release with no new capability. Tab after `where` now follows the predicate the way the
grammar reads it — field, operator, value, connector — and every candidate says what it is. The
prompt keeps what a program printed without a final newline. A contributed command answers from a
function body as it does at the prompt, and `ss` keeps every socket it can read. See
[Help and Discovery](Help-and-Discovery).

## New in v0.6 — a change is a thing before it is an event

> A shell is unusually close to mutations. v0.6 puts a semantic layer between intent and
> irreversible effect.

`plan` turns a mutation into an object you can read before anything happens: what it would
touch, what would protect it, what would stay irreversible, and how its success will be checked.
Protection is a matrix per mutation domain, never a single badge; `apply` creates the recovery
point immediately before the first change, stops on drift, and verifies against the world rather
than against an exit status; `recover` plans the way back and names every newer thing it would
discard before it discards one. ZFS, Btrfs and a file-copy provider make the recovery points.

```text
local://~ > plan remove file ~/scratch/tree/x
PLAN / 32a6  rev 1  sealed
…
protection
  PROTECTED ↔  byte-consistent
…
PLAN NOT EXECUTED
```

Start at [Changing Things](Changing-Things).

## New in v0.5 — time is a coordinate

v0.4 gave the session a place; v0.5 gives it an instant. `at -10m` moves *when* you are and
leaves *where* alone, `now` comes back, and the read-only commands that declare `--at` take it. `timeline`,
`changes`, `why`, `find event` and an opt-in recorder sit underneath, and one rule governs all of
them: **Ono reconstructs only what its evidence supports**. Where nothing was watching, the answer
is *unknown* — never zero, never empty, never a plausible guess — and a nearby event is never
promoted to a cause. Start at [Time and History](Time-and-History).

## New in v0.4.3 and v0.4.4 — install a plugin by name, and grant intentions

`install plugin <name>` is the whole ceremony. A short name resolves through a catalog, your
distribution's package manager or a local directory; the prompt speaks in permissions a person
decides, each resolving to exact capabilities the broker enforces. A login helper is asked about
at first use, for that one program; changing an external system is a permission you enable
deliberately; and how a package reached the machine never decides what it may do. Since v0.4.4 a
package may also be signed keylessly, by a CI identity you enrol once. See
[Plugins / KUANG-11](Plugins-KUANG-11); the first real package, the Kubernetes provider, has its
[own wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki).

## New in v0.4 — the machine is a place

> Bash is a command interpreter. PowerShell is an object shell. Ono-Sendai is a systems
> interface.

The machine has a geography: `look` describes where you are, `near` lists what is next to you,
`enter` and `follow` move you through it, and every place says who observed it, how fresh that
is and what it was not allowed to see.

```text
local://~ > enter compute
local/compute://~ > look
COMPUTE / example       local/compute

 exits
   processes      305
   services       576
   jobs           0
   cgroups        154

 960 more neighbours not shown — `near` lists them
```

You can find the listening web service without knowing that it is nginx. Start at
[Spatial Navigation](Spatial-Navigation), then [The Map](The-Map). v0.4.1 hardened every
boundary under it — mutually authenticated links, client authorization, resource limits,
plugin confinement that fails closed, and keyless release signing.

---

## Where to go

**Never used it.** [Install](Install) takes ten minutes, and
[First Five Minutes](First-Five-Minutes) is the guided tour. If your fingers already know bash,
[Coming from Bash](Coming-from-Bash) is the shortest path from muscle memory to competence.

**Want to know how the language actually works.** [The Language](The-Language),
[Values and Types](Values-and-Types), [Pipelines](Pipelines) and
[Data Transforms](Data-Transforms). Read them in that order and nothing later will surprise you.

**Want to do a specific job.** [Processes](Processes), [Files](Files),
[Network](Network), [Services](Services), [Storage](Storage),
[Users, Groups and Environment](Users-Groups-and-Environment). Or skip to
[Recipes](Recipes) and steal something that already works.

**Here for the interesting parts.** [Spatial Navigation](Spatial-Navigation) (the machine is a
geography) and [The Map](The-Map) (the graph, drawn four ways),
[Time and History](Time-and-History) (the past, as far as the evidence reaches),
[Changing Things](Changing-Things) (a change you can read before it happens),
[Live Watching](Live-Watching) (tables that move because the machine moved),
[Trace and the Graph](Trace-and-the-Graph) (relationships the kernel actually asserts),
[Remote Links](Remote-Links) (other hosts become places too),
[The Deck](The-Deck) (a result, a side view and the command line on one screen).

**Something is broken or confusing.** [Errors and Exit Codes](Errors-and-Exit-Codes) and
[Troubleshooting](Troubleshooting).

**Want the full inventory.** [Command Index](Command-Index) lists every command — all 229 run
in this build. [What Is Not Built Yet](What-Is-Not-Built-Yet) is the other half of that story:
what is shallow, unproven or known to be wrong.

---

## The one thing to understand before anything else

Ono ships a **contract** and an **implementation**, and the contract is written first.

The contract declares 229 commands — the whole designed surface, with schemas, options and
error codes — and `help` and the reference pages are generated from it. Every one of them runs:

```text
local://~ > get command | count
VALUE
229
```

What remains is *depth*: a selector miss that still takes longer than its target on a busy host,
a `watch socket` that polls, a handful of defects named with their issue numbers in
[What Is Not Built Yet](What-Is-Not-Built-Yet). The shell itself is candid: `explain` shows the
plan, a refusal is a structured error that names itself, and nothing is faked.

## What is genuinely good right now

- Typed pipelines over real Linux providers: procfs, netlink, NSS, systemd over D-Bus. Where a
  familiar program is the better source, a declared adapter decodes `ps`, `df`, `ss`, `git log`
  or `journalctl` into the same types — nothing is guessed. [Pipelines](Pipelines),
  [External Command Adapters](External-Command-Adapters)
- A geography you can navigate, where denied is reported as denied and a process that exits
  leaves a tombstone. [Spatial Navigation](Spatial-Navigation)
- A past you can visit as far as the evidence reaches, with gaps drawn where nothing was
  watching. [Time and History](Time-and-History)
- Changes you can read before they happen, protected where a provider can protect them, and
  recovered by a plan that names what it would lose. [Changing Things](Changing-Things)
- A prompt that tells you where you are — place, working directory, branch, host, instant.
  [Context and Navigation](Context-and-Navigation)
- `watch`, which subscribes where the kernel can tell it and says `poll` where it cannot.
  [Live Watching](Live-Watching)
- `trace`, which draws the graph from `/proc/<pid>/fd` and friends and refuses to imply
  certainty it does not have. [Trace and the Graph](Trace-and-the-Graph)
- Output drawn once and drawn carefully: tables that fit the terminal, results that name
  themselves, and text from outside shown as visible escapes. [Output and Rendering](Output-and-Rendering)
- `explain`, which shows you the plan — provider, capability, privilege, risk — before a single
  byte of it happens. [Help and Discovery](Help-and-Discovery)
- Remote links that authenticate both ends, refuse an unpinned host and an unauthorized client,
  and fall back to a *visibly* reduced provider set where the far side has no agent.
  [Remote Links](Remote-Links)
- Plugins that run as WebAssembly components or confined processes, signed by a key or by a CI
  identity, and permitted in words a person decides. [Plugins](Plugins-KUANG-11)
- Ordinary Unix underneath, unharmed: `git log --oneline | grep fix` is still just that.
  [Running Unix Programs](Running-Unix-Programs)

## What will bite you

Read [What Is Not Built Yet](What-Is-Not-Built-Yet) before you get attached. The short version:
most mutations that need root are proven to *refuse* correctly, and only a few — the account
tools and a package hold — are proven succeeding as root, in the acceptance container;
`changes --since` answers an interval nothing recorded with an empty success; and a few renderings
are rough. `get package` speaks dpkg/apt and the RPM database through
`dnf`, `yum` or `zypper`; other package managers are refused by name. If you are upgrading from
v0.4.x, read the upgrade notes on [Install](Install) — a component plugin needs `kuang-compile`
once after every upgrade that changes the WebAssembly engine, v0.7.1 the latest of them. The
[Deck](The-Deck) is new and opt-in: one person has evaluated it, and its value is not yet
confirmed by sustained use.

---

*Ono-Sendai builds the cyberspace decks in Gibson's Sprawl. The command is `ono`, the extension
runtime is called KUANG/11, and yes, the naming is entirely on purpose. See
[Under the Hood](Under-the-Hood) if you want the project's own documents — the specifications,
nearly a thousand architecture decision records, and the gate that has to go green.*

**Version documented here:** **v0.8.0**, released on 2026-12-06 — `ono --version` answers
`ono 0.8.0`. It is the latest tagged release, with installable `.deb`/`.rpm` packages for x86_64
and aarch64 attached to it; see [Install](Install). Linux only. Every page describes the product
as of Ono 0.8.0.
