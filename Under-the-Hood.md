# Under the Hood

For the people who want to read along with the project as well as use it. Everything below lives
in the [repository](https://github.com/godspeed-you/ono-sendai). This wiki documents **v0.8.0**,
tagged on 2026-12-06 and released from `main`; a build from it answers `ono --version` with
`ono 0.8.0`. The numbers on this page are as of Ono 0.8.0, counted from the repository at the
`v0.8.0` tag.

## The documents that matter

| Path | What it is |
|---|---|
| `docs/specs/` | eleven specifications, each immutable and checksummed (`spec.sha256`): v0.2 the base (5 805 lines), v0.3 adapters, v0.4 spatial, v0.4.1 hardening, v0.5 temporal, v0.6 change and recovery, v0.6.1 polish, v0.7 presentation and the rich terminal, v0.8 the Deck — all built — and v0.9 live-view integration and v0.10 native AI assistance, written and not yet built |
| `docs/specs/kuang11/` | the KUANG/11 addenda: installation and permissions, package acquisition and system distribution |
| `docs/contracts/` | the machine-readable contracts the shell dispatches from: commands, schemas, verbs, targets, errors, capabilities, the grammar, providers, adapters, spatial relations, temporal sources and causality rules, change and recovery registries, KUANG/11, hardening limits and release verification |
| `docs/reference/` | generated from `docs/contracts/` — every command, verb, target, schema, error, capability, the adapters, release verification, remote trust |
| `docs/architecture/` | among others Security Specification 01, governed execution, which v0.10 builds on; nothing of it is implemented |
| `docs/adr/` | 986 architecture decision records, up to ADR-1468 |
| `docs/guides/` | the long-form user guides: `output.md` (what a terminal shows, v0.7), `deck.md` (the Deck, v0.8), `temporal.md` (time) and `change.md` (planned change) |
| `docs/MIGRATION.md` | what an upgrade asks of you, path by path — §1–§5 for v0.4.1, §6–§13 up to v0.6.3, then one section per release: §14 v0.6.4, §15 v0.6.5, §16 v0.6.6, §17 v0.7, §18 v0.7.1, §19 v0.8 |
| `docs/releases/` | the written release notes, one file per version, v0.3.0 to v0.8.0 |
| `docs/runs/` | the record of each release run: what was executed, on which tree, with which result |
| `docs/baselines/` | frozen snapshots, one per tranche (v0.4.1, v0.5.0, v0.7.0), and the binary-size record |
| `docs/ACCEPTANCE.md` | what "finished" means, in boxes a script can check |
| `docs/STATE.md` | the work board; open problems live as GitHub issues, one problem on one surface (ADR-0425) |
| `AGENTS.md` | the contract the development agents work under |

The specifications are layered: each later one is an enhancement over the earlier, and where two
overlap the later wins — which is how a failed `enter` came to answer `spatial.not_found`
(ADR-0191). A specification is never edited after the fact. Where it turned out to be ambiguous
or wrong, the document stays exactly as written and the deviation is recorded in an ADR, so the
complete list of divergences is one `grep` away. Twice that has meant renumbering an error family
whose codes were already spent (ADR-0610, ADR-0801).

## The contract is the product surface

`docs/contracts/commands/*.yaml` is what the shell dispatches from. `help`, completion,
`explain` and the reference pages are all generated from it, which is why they cannot drift.
Sixteen files, one per family, 229 commands:

```yaml
  - id: ono.process.get
    verb: get
    target: process
    summary: Enumerate or resolve processes.
    stability: stable
    argument_mode: words
    input: "null"
    output: stream<ono.process/1>
    provider_capability: process.list
    selectors:
      - {name: pid, type: int, doc: "Resolve one process by id, as in `get process 4419` (spec §6.1)."}
      - {name: name, type: string, doc: "Resolve processes whose name matches exactly."}
    options:
      - {name: user, type: "ref<ono.user/1>", repeatable: false, doc: "Restrict to processes of one user."}
      - {name: tree, type: bool, doc: "Emit the parent/child structure rather than a flat stream."}
      - {name: sample, type: duration, doc: "Measure `cpu` over this interval …"}
      - {name: at, type: string, doc: "Evaluate at this instant without changing the session's coordinate …"}
    privilege: none
    streaming: true
    phase: C
```

The other registries work the same way: `errors.yaml` (181 codes), `verbs.yaml` (80),
`targets.yaml` (76), the plannable operations of `change/`, the causal rules of
`temporal/causality.yaml`, the size budgets of `hardening/limits.yaml`. `spec-check` holds the code
to them in both directions on every gate run.

## The ADRs worth reading

Each one records a decision the specification did not fix, why, and what test pins it. A few
from each era:

| ADR | What it decides |
|---|---|
| 0006, 0008 | the error model and its closed, additive taxonomy; the exit-status contract |
| 0009–0011 | the grammar and argument modes; configuration and its layers; name resolution and namespaces |
| 0014 | null semantics, three-valued comparison, and why `where` admits only `true` |
| 0019 | word expansion — and why a variable is always exactly one argument |
| 0024, 0034 | live semantics, identity-based sameness; why `watch` polls where it must and says so |
| 0054 | `raw` and `adapt`, the two explicit answers to adaptation |
| 0124, 0191 | spatial verbs that collide with Unix programs (`look`); a failed `enter` is `spatial.not_found` |
| 0422 | the RPM database as one provider with three front-ends |
| 0425 | the backlog is the issue tracker: one problem lives on one surface |
| 0566, 0569 | the model broker; the WebAssembly component tier |
| 0600–0609 | KUANG/11 install by name, permissions, acquisition, keyless package signing |
| 0610–0613, 0775–0786 | the temporal tranche: renumbered errors, evidence, coverage, the recorder, retention |
| 0800–0850 | the change tranche: plans, protection per domain, ZFS and Btrfs, recovery, plans over links |
| 0853 | the gate selects test packages by what the diff touched |
| 0862–0927 | the v0.6.2 foundation: size budgets, `kuang-compile`, the core build, tests that hold under load |
| 0928 | the toolchain moves to Rust 1.95 so the component runtime can take wasmtime's fixes |
| 0929–0956 | the v0.6.3 stabilization: one operator semantics, typed evaluated arguments, refusals that print their fields, functions and blocks as streaming stages, `to jsonl`, `explain` as data that runs nothing, completion without a terminal, command examples checked against their schemas |
| 0957–0989 | v0.6.4: jobs with an evaluator of their own (0957–0959), cgroups, namespaces and addresses as provider targets (0971), a `where` handed to the provider (0980), container and namespace boundaries (0983), one object asked for where one is named (0986) |
| 0990–1031 | v0.6.5: a job runs packages in the session's instances (0995), a contribution's risk never below its capabilities (1000), a destructive contribution confirmed as a core command is (1001), no secret store (1016) |
| 1032–1126 | v0.6.6: the prompt reads where the session stands (1032), one writer for the trust stores (1041), a late handshake told so (1057), one plan per observation (1081), a connection correlated with the linked host by graded evidence (1098) |
| 1127–1397 | v0.7: the view tree and the plain renderer (1158), the rich projection (1171), the result footer and `@-N` (1196), the relative performance gate (1386) |
| 1400–1443 | v0.7.1, the security fixes: recovery through held descriptors (1400), observation without file content or environment values (1416), cgroup attribution (1443) |
| 1450–1468 | v0.8: the terminal lease (1451), the full-screen host `ono-view-host` (1452), the Deck as a tier of the full build (1453), its entry and fallback (1454), its evaluator (1455), the budgets it raised (1466, 1468) and the deferred dogfood gate (1467) |

## The architecture

49 crates. Roughly in dependency order:

```text
ono-core, ono-value          codes and names; the value model, schemas, provenance, serialisation
ono-parser                   lexer, grammar, incremental parse for the line editor
ono-process, ono-pipeline    external execution, PTYs, signals, jobs; the stream engine
ono-command, ono-render      the registry and transforms; the view tree, plain and rich rendering, themes
ono-editor, ono-history      the line editor, its latency budget and the terminal lease; the semantic history
ono-view-host                the full-screen host: one screen, one writer, for the map, the timeline, views and the Deck (v0.8)
ono-graph                    graph values for trace
ono-provider-api             the provider trait, capabilities, snapshot/subscribe/watch
ono-provider-linux, -netlink, -systemd, -net, -container
ono-adapter                  the external-command adapters (v0.3)
ono-spatial-core, -index, -query, -events, -render       the machine as a place (v0.4)
ono-protocol, ono-remote     the link protocol, trust and authorization; both ends of a link
ono-temporal-core, -ledger, -reconstruct, -query, -render, ono-recorder   time (v0.5)
ono-change-core, -plan, -impact, -protection, -actions, -executor, -render,
ono-change-recovery, ono-recovery-zfs, -btrfs, -files                    change (v0.6)
ono-kuang-protocol, -supervisor, -sdk, -testhost, ono-model-broker        KUANG/11
ono-testkit                  the test harness
ono-cli                      the `ono` binary
```

Each tranche is a set of crates with its place in the layering written down, and
`xtask architecture` checks the dependency graph against it — a renderer that could reach a
provider, a ledger or the network would fail the gate. The workspace declares 8,869 test
functions, and 9,014 tests passed in the v0.8.0 release check. The Deck itself lives in `ono-cli`
and draws through `ono-view-host`.

## The gate

```bash
scripts/gate.sh            # format, lint, test, fuzz, supply chain, contracts, docs
scripts/acceptance.sh      # a container, the real binary as a login shell, network cut
scripts/release-check.sh   # all of it on a committed tree, plus the packages and the checklist
scripts/package.sh         # build the .deb and .rpm into dist/, in a pinned container, within budget
scripts/package-check.sh   # install and run them in fresh Debian and Fedora containers
scripts/rebuild-check.sh   # two clean builds, byte-identical packages
scripts/binary-size.sh     # the stripped size of each shipped binary against its budget
scripts/build-core.sh      # the static musl core build, checked and held to its budget
scripts/verify-release.sh  # the release verification sequence, on a download directory
scripts/perf-gate.sh       # this tree's release `ono` against the previous release's, sampled alternately
```

`gate.sh` tests the packages the diff touched and the ones that depend on them (ADR-0853);
`ONO_TESTS=all` tests every package. It refuses to run on `main` unless you set
`ONO_ALLOW_MAIN=1`, because implementation belongs on the `implementation` branch.

`acceptance.sh` is the interesting one: it builds a clean Debian image, installs `ono` as an
unprivileged user's login shell, cuts the network, and asks the binary to prove each advertised
capability against a process table nobody tuned for the test — **409 cases**, from "a person can
do ordinary work in ono instead of bash" through hostile filenames, live watches, remote links
with mutual authentication, KUANG/11 packages installed, compiled, confined and removed, the
adapters, the spatial interface, the temporal coordinate, and plans applied and recovered against
real ZFS and Btrfs filesystems the suite creates on loop devices, the rich terminal and the Deck
at a pseudo-terminal. The v0.8.0 release check ran the full profile's 404 cases with none failing.
`--profile core` runs 30 cases against the static core build in a `FROM scratch` image;
`--group` and `--fail-fast` run a subset.

The gate also runs twenty-one fuzz targets — the five areas of spec §35.6 and those the later
tranches added, among them the Deck's input and rendered values (v0.7, v0.8) — with a corpus and a
bounded run, a generated provider conformance suite against `docs/contracts/providers/*.yaml`, a
generated command conformance suite (since v0.6.3: each command example that can run hermetically
is run through the binary and every value it produces is checked against the command's declared
output schema; ADR-0935, ADR-0941; since v0.6.4 it runs `conditional` commands that vouch for an
unprivileged example, ADR-0967), `skip-check`
(every permitted test skip declared, every declared skip still happening), and the terminology
check that holds this wiki's Install page to the release verification contract and its plugin
pages to the trust statement of v0.4.1 §15.2.

## Branches and tags

- `main` — the released product. `v0.4.1` … `v0.4.4`, `v0.5.0`, `v0.6.0` … `v0.6.6`, `v0.7.0`,
  `v0.7.1` and `v0.8.0` are tagged here; 1,540 commits lie between `v0.4.0` and `v0.8.0`.
- `implementation` — where work happens; promoted to `main` deliberately, by a human. A
  sub-branch is named `implementation-<slug>`.
- `phase-a` … `phase-j` — one annotated tag per completed phase of the base shell.

```bash
git tag -n99 phase-c            # what Phase C delivered, and what proves it
git switch --detach v0.8.0      # the tree this wiki documents
```

Every release since v0.4.1 is signed keylessly by the release workflow; see [Install](Install)
for the verification sequence. The releases since the last full pass of this wiki:

| Tag | Date | What it is |
|---|---|---|
| `v0.6.4` | 2026-11-10 | system and spatial model stabilization: cgroups, namespaces and addresses, boundaries, cheaper answers |
| `v0.6.5` | 2026-11-11 | KUANG/11 ecosystem stabilization: a destructive plugin command needs `--confirm` |
| `v0.6.6` | 2026-11-30 | remote and change stabilization: refusals that say why, link probes, one observation per plan |
| `v0.7.0` | 2026-12-04 | presentation consolidation and the rich terminal |
| `v0.7.1` | 2026-12-05 | security fixes, nine advisories |
| `v0.8.0` | 2026-12-06 | the Deck and one terminal owner |

## How it was built

Test-driven and largely agent-driven, under the contract in `AGENTS.md`: no production code
before a failing test, every decision the spec does not fix made autonomously and recorded as
an ADR, and a run that ends when `release-check.sh` prints `the shell is release-ready`.

That is also the honest context for this wiki's favourite subject. The contract-first approach
produced a very complete design first and a partial implementation (v0.2.0), and the shell was
built to be candid about which is which. The same discipline closed the gap, tranche by tranche,
each with its own acceptance checklist in `docs/ACCEPTANCE.md` whose every box names an automated
proof. What remains is depth and a list of defects with issue numbers, and the board says so.

## Performance, treated as a product feature

Cold start, the first rows of `get process`, `look`, a first map frame, and the temporal and
change paths are measured against the budgets in the specifications, and `xtask perf` refuses to
call a figure from a loaded machine or a debug build a regression. Since v0.7 a release is also
held to the release before it (ADR-1386): `scripts/perf-gate.sh` samples both release binaries
alternately on one named host, 31 iterations a side, and every row must stay within ten per cent
plus two milliseconds of the previous release's median, the keystroke rows within twenty-five per
cent plus half a millisecond of the figure recorded for that host. v0.8.0 held all 12 rows against
v0.7.1, with a cold start of 7.48 ms median on the reference i7. Startup loads no plugin, opens no
temporal store and no plan store, queries no network-backed configuration, and does not read
history until you reach for it — and the acceptance suite checks that.

Size has budgets too, in `docs/contracts/hardening/limits.yaml`, checked against every binary CI
builds; raising one is a decision with an ADR saying what the bytes buy (ADR-0863). At v0.8.0,
stripped:

| Binary | Size | Budget |
|---|---|---|
| `ono`, x86_64 | 24,379,648 bytes | 24,750,000 (ADR-1466, raised for the Deck) |
| `ono`, aarch64 | 21,521,384 bytes | 21,850,000 (ADR-1468) |
| `ono` core build, static musl | 7,998,048 bytes | 7,999,999 (#343 tracks how little room is left) |
| `kuang-compile`, x86_64 | 7,440,288 bytes | 8,045,823 |

The component runtime is wasmtime 48.0.11 (since v0.7.1), built with Rust 1.95 (ADR-0928). An
artifact `kuang-compile` writes is keyed on the exact wasmtime release, which is why v0.6.4, v0.6.6
and v0.7.1 each asked for one recompile, and v0.8.0 asked for none.

## Reading the source

```bash
git clone https://github.com/godspeed-you/ono-sendai
cd ono-sendai
cargo doc --open -p ono-value       # the value model is the best entry point
```

Start with `crates/ono-value` for how values work, `crates/ono-command` for the registry and the
transforms, and `crates/ono-cli/src/eval/` for how a statement and a pipeline are evaluated —
`eval/pipeline.rs` is where a pipeline is split into native and external runs. The spatial,
temporal and change layers and the Deck each have a directory of their own in
`crates/ono-cli/src/` (`spatial/`, `temporal/`, `change/`, `deck/`) that wires the engine crates
into the session.

---

Back to [Home](Home).
