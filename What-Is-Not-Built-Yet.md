# What Is Not Built Yet

Ono v0.2.0 declares 170 commands and runs 56 of them. That sounds like a scandal until you see
how the shell behaves about it: every gap is documented, every refusal is structured, and
nothing pretends.

This page is the map, organised by what you were probably trying to do. The per-command view is
in the [Command Index](Command-Index).

## Why the gap exists at all

The project treats the machine-readable contract as the product surface: schemas, options,
error codes and capabilities are written first, `help` and the reference pages are generated
from them, and the implementation fills in behind. A command with a contract and no code is
answered with:

```text
ono: Ono-Sendai-E0101 `ono.file.read` is declared but this build implements nothing for it
  `help` lists what this shell can do; the rest is scheduled, not hidden
```

The alternative — a stub that fails halfway through doing something — is worse, and the project
says so in as many words.

## Language gaps that will affect you today

| Gap | What happens | Work around it with |
|---|---|---|
| **No pipeline capture** | `let n = get process \| count` runs the pipeline, prints it, binds `$n` to the exit status | keep the whole job in one pipeline |
| **No command substitution** | `$(cmd)` substitutes the exit status; the output goes to the terminal | as above |
| **No callable functions** | `fn` declares; calling reports `no function to call` | separate script files |
| **No `alias`** | `command not found: alias` | — |
| **No `now()`** | `no function to call` | — |
| **No timestamp literal** | `2026-01-01T00:00:00Z` parses as a field path | sort by time instead of filtering |
| **No prefix assignment** | `FOO=bar cmd` is `command not found: FOO=bar` | `set env`, or the `env` program |
| **Blocks in `each`** | `each { … }` reports E0402 | `each <expression>`, or a `for` statement |
| **Statement arithmetic** | `let i = $i + 1` binds `$i`, drops the rest | `let i = ($i + 1)` |
| **`sort` needs a key** | a stream of bare scalars will not sort itself | `sort <expression>` |
| **Backgrounding native stages** | `get process \| count &` is not supported | another terminal |
| **`kill %1`** | job specs reach `/usr/bin/kill`, which rejects them | `fg` then Ctrl-C |

## Files: look, do not touch

`read file`, `write file`, `copy file`, `move file`, `remove file`, `remove dir`, `set file`,
`set dir`, `open file`, `tail file`, `watch file`, `trace file`, `enter file` — all declared,
none implemented.

What works: `get file`, `get dir`, `find file`, `enter dir`.

Use `cat`, `cp`, `mv`, `rm`, `chmod`, `tail -f`. They are one word away.

Also note: **globs are not resolved for native selectors.** `get file *.md` looks for a file
literally called `*.md`. Word-mode globbing works for external programs.

## Options that are accepted and ignored

This one deserves its own heading, because it fails silently rather than loudly. The shell
accepts a declared option, does not pass it to the provider, and answers as though you had not
written it.

| Command | Ignored option | Symptom |
|---|---|---|
| `get process` | `--user`, `--tree` | `--user root` answers with every process |
| `find file` | `--name`, `--depth`, `--kind`, `--follow-symlinks` | `--name "*.md"` returns everything |
| `get route` | `--table`, `--family` | |
| `get filesystem` | `--mounted` | |
| `trace socket` | `--port` | traces some other socket |
| `trace connection` | `--remote` | |
| `to` | `--human` | canonical values regardless |
| `format` | `--max-rows` | no truncation |

The project's own board calls this out and wants ignoring an option to become impossible, the
way ignoring a selector already is. Until then: **filter with `where`**, which is more
expressive anyway.

Options that do work include `get file --recursive`, `get dir --all/--recursive`,
`get socket --listening/--protocol`, `watch * --every`, `trace process --depth`,
`to --pretty`, `to text --field`, `format --columns`, `stop process --confirm`.

## Selectors that do not resolve

| What you write | What happens |
|---|---|
| `get user 0` / `get group 0` | empty result; use the name, or `where uid == 0` |
| `get socket \| where local.port == 22` | 0 results; endpoint refs do not resolve in predicates — use the selector `get socket 22` |

## Targets with no provider

```text
get session   →  no provider answers `session`
get device    →  no provider answers `device`
get job       →  no provider answers `job`
```

The shell's own job control (`jobs`, `fg`, `bg`, `&`) is unaffected and works.

## Configuration does nothing yet

`set config <key> = <value>` binds a value that nothing reads. `get config` is unimplemented.
Themes, prompt shape, table limits and confirmation thresholds are all designed and inert. What
you *can* control lives in [Configuration](Configuration).

## Remote links: read-only, agent-only

Works: `link host` (over ssh, or `--transport local`), `get link`, `enter link`, and reads,
watches and traces across the link.

Missing: agentless mode (`--agentless` is declared, so the far side needs `ono` installed),
**mutations across a link** (the mounted provider refuses rather than forwarding an action it
cannot faithfully reconstruct), and the whole `get host` / `test host` / `detach link` /
`rename link` family.

## KUANG/11: discovery and load, nothing else

Works: `get plugin`, `load plugin`, and calling a loaded package's commands as
`package:command`.

Missing: `install plugin`, `verify plugin`, `unload plugin`, `inspect plugin`, `find plugin`,
signing and integrity, `get plugin` returning proper filterable records, capability
grant/revoke, the audit trail, on-disk plugin state, hot reload, and the wasm-component tier.

## Assistants and models: contracts only

`get assistant`, `ask assistant`, `get model`, `get finding`, `get audit` — all declared, none
implemented. The design is extensive (autonomy levels, action plans, a model broker with data
classification, a rule that untrusted data never becomes an instruction) and none of it runs.

## Whole families that are `planned` in the registry

These are marked `planned` in the contract itself — no phase delivers them, and the project
wants their usefulness validated rather than implemented for symmetry:

**Containers** — `get/start/stop/restart/enter/trace/watch/remove/set container`, `get image`.
**Packages** — `get/find/add/remove/set package`.
**Logs** — `get log`, `get journal`, `tail journal`.
**Network mutation** — `add/remove/set route`, `set/start/stop/add/remove interface`,
`stop socket`.
**Account management** — `add/remove/set user`, `add/remove/set group`.
**Storage mutation** — `mount/unmount filesystem` and the `mount` verbs.
**Data** — `tail`, `join`, `diff`.
**Hosts** — `add/remove/set host`, `send signal`, `set process`, `open file`.

## Behaviour that differs from the contract

| Contract says | v0.2.0 does |
|---|---|
| a mutation with any `failed` result exits 1 | exits 0 — check the rows |
| narrow terminals switch to stacked records | truncates cells with `...` |
| completion offers schema fields after `where` | completes names and paths only |
| globs resolve to exact objects before a command acts | native selectors receive the glob as text |

## The good news

None of this is hidden. `help` describes the whole surface, `explain` shows the plan, the error
messages name the gap, and the project's own board — `docs/STATE.md` in the repository — lists
every item above with the test that will close it. See [Under the Hood](Under-the-Hood) if you
want to read along.

---

Back to [Command Index](Command-Index) or [Home](Home).
