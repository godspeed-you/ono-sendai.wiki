# Install

Ten minutes, most of which is Rust compiling if you go that route. Linux only — Ono talks to
procfs, netlink, NSS and systemd directly, and none of those exist on the other operating
systems.

## Option 1: install the package

The [v0.9.1 release](https://github.com/godspeed-you/ono-sendai/releases/tag/v0.9.1), released on
2026-12-08, ships a
`.deb` and an `.rpm` for x86_64 and aarch64 as release assets, built by CI on native runners for
each architecture (`.github/workflows/release.yml`: `ubuntu-24.04` and `ubuntu-24.04-arm`) and
installed into fresh Debian and Fedora containers on both architectures — as root, and as an
unprivileged user whose login shell is `ono` — before anything is published
(`scripts/package-check.sh`). They need glibc 2.34 or newer: Debian 12, Ubuntu 22.04, Fedora
and RHEL 9 and their relatives.

```bash
# Debian, Ubuntu and relatives
sudo apt install ./ono_0.9.1_amd64.deb          # or ono_0.9.1_arm64.deb
# Fedora, RHEL and relatives
sudo dnf install ./ono-0.9.1-1.x86_64.rpm       # or ono-0.9.1-1.aarch64.rpm
```

The package installs `/usr/bin/ono` and, beside it, `/usr/bin/kuang-compile` — the tool
`install plugin` runs once on a WebAssembly component package (since v0.6.2; see
[Plugins](Plugins-KUANG-11)). It also installs the licences of every crate the binaries link
(`THIRD-PARTY-LICENSES`, generated from the lockfile at each build) and the generated command
reference: under `/usr/share/doc/ono/` from the `.deb`, and with the licences under
`/usr/share/licenses/ono/` from the `.rpm`. It registers `/usr/bin/ono` in `/etc/shells`
(ADR-0122) — so `chsh` accepts it without further ceremony:

```bash
chsh -s /usr/bin/ono
```

Removing the package (`sudo apt remove ono`, `sudo dnf remove ono`) unregisters the shell from
`/etc/shells` again; an *upgrade* leaves the entry alone, so nobody is locked out mid-update.
What the package never does is touch anyone's account: if `ono` is your login shell, `chsh`
back to another shell *before* removing it — the same rule as for any other shell on Debian or
Fedora.

Check it landed:

```bash
ono --version      # ono 0.9.1
ono -c 'get process | count'
```

The release binary is 24 MB stripped (22 MB on aarch64), and a size budget in the
build keeps it there; `kuang-compile` beside it is 7 MB.

## Verifying a release before you install it

Every release publishes the SHA-256 digest of every artifact, a keyless Sigstore signature over
that manifest, signed build provenance, and the record of what the build was given. Checking them
takes four commands, and none of them needs an account with anyone.

**Download the artifact you want, and the files beside it:**

```bash
VERSION=0.9.1; ARCH=amd64
BASE=https://github.com/godspeed-you/ono-sendai/releases/download/v$VERSION
curl -fLO $BASE/ono_${VERSION}_${ARCH}.deb
curl -fLO $BASE/SHA256SUMS
curl -fLO $BASE/SHA256SUMS.sigstore.json
curl -fLO $BASE/build-provenance.json
curl -fLO $BASE/build-provenance.json.sigstore.json
```

**Verify the signature over the manifest — first, and this order matters:**

```bash
cosign verify-blob         --bundle SHA256SUMS.sigstore.json         --certificate-oidc-issuer https://token.actions.githubusercontent.com         --certificate-identity-regexp '^https://github\.com/godspeed-you/ono-sendai/\.github/workflows/release\.yml@refs/tags/v'         SHA256SUMS
```

A `Verified OK` here means the manifest was signed by this repository's release workflow, running
on a version tag, and by nobody else. The identity regexp is the whole of the check: without it a
verification accepts a signature from anyone Sigstore has ever issued a certificate to. If it
fails, stop — and report it privately, per
[SECURITY.md](https://github.com/godspeed-you/ono-sendai/blob/main/SECURITY.md).

**Then check the artifact against the manifest you now believe:**

```bash
sha256sum --check --strict --ignore-missing SHA256SUMS
```

`--strict` fails on a malformed line rather than warning about it, and `--ignore-missing` is what
lets you download one package rather than all of them and still get a real answer about that one.

**And, to know where the bytes came from:**

```bash
cosign verify-blob         --bundle build-provenance.json.sigstore.json         --certificate-oidc-issuer https://token.actions.githubusercontent.com         --certificate-identity-regexp '^https://github\.com/godspeed-you/ono-sendai/\.github/workflows/release\.yml@refs/tags/v'         build-provenance.json
grep -o "$(sha256sum ono_${VERSION}_${ARCH}.deb | cut -d' ' -f1)" build-provenance.json
```

The checksum says the bytes are the ones the manifest names. The provenance says which commit,
which workflow run and which toolchain produced them, and the `grep` is your own confirmation
that your file's digest is one of the ones it binds.

**Only then:**

```bash
sudo apt install ./ono_${VERSION}_${ARCH}.deb
```

Done in the other order — checksums first, signature after — the sequence proves only that the
download was not corrupted in transit. A manifest an attacker wrote agrees perfectly with the
artifacts that attacker also wrote.

`cosign` is the one tool you install ([sigstore/cosign](https://github.com/sigstore/cosign)). The
signing is keyless and OIDC-backed, so the project holds no long-lived private signing key and you
need no public key: the bundle carries the signature, the short-lived certificate and the
transparency-log entry together.

v0.4.1 was the first release signed this way, and the sequence above is what every release
workflow since has run before publishing. `scripts/verify-release.sh --dir <dir>` in the repository
runs it byte for byte on a directory you downloaded into.

## Plugins from your distribution's package manager

Since v0.4.3 a KUANG/11 plugin can arrive the way the shell itself does. A plugin publisher may
ship a `.deb` or `.rpm` that places the signed plugin payload under
`/usr/lib/ono-sendai/plugin-sources/` and nothing else. The package manager grants Ono nothing: a
payload under the system root is *available*, and is neither installed into Ono, trusted nor
permitted until you run `install plugin <name>` and accept its prompt. Ono copies the verified
payload into its own store, so a package-manager upgrade produces a new candidate and never
touches the plugin you are running until you install it again; a system copy is preferred over a
network fetch; the same version with different contents from two sources is refused as a
conflict; `remove plugin <name>` removes Ono's copy and tells you the system source remains for
the package manager. `find plugin <name>` shows every source with its kind, and
`inspect plugin <name>` shows where the installed copy came from. A system root writable by
anyone but root is set aside with a warning (`plugin.source_root_rejected`).

The Kubernetes provider ships this way as `ono-plugin-kubernetes`; its installation is described
in [its own wiki](https://github.com/godspeed-you/ono-sendai-kubernetes/wiki). The rules are the
KUANG/11 acquisition addendum in the repository
(`docs/specs/kuang11/kuang11-plugin-package-acquisition-system-distribution.md`); see
[Plugins / KUANG-11](Plugins-KUANG-11).

## Option 2: build it yourself

You need Rust **1.95 or newer**. The repository pins the toolchain in `rust-toolchain.toml`,
so rustup picks the right one without being asked.

```bash
git clone https://github.com/godspeed-you/ono-sendai
cd ono-sendai
cargo build --release -p ono-cli
# `install plugin` compiles a component package with this tool, once; build it in a cargo run of
# its own, so the shell does not link the compiler (docs/MIGRATION.md §10)
cargo build --release -p ono-kuang-sdk --bin kuang-compile
install -m 0755 target/release/ono target/release/kuang-compile ~/.local/bin/   # or anywhere on your PATH
```

Build `kuang-compile` even if you have no plugin in mind: without it on your `PATH` (or beside
`ono`), `install plugin` refuses a component package and names the missing tool.

The workspace is 48 crates, so the first build is a decent coffee. Incremental builds after
that are quick.

`main` holds the last released state, v0.9.1 (most pages of this wiki were written for v0.6.3);
`implementation` is where work happens and may be ahead of it. Both answer `ono --version` with
the workspace version.

### The core build, for containers and embedded Linux *(v0.6.2)*

A second profile builds the object shell alone — the language, the evaluator, typed pipelines,
the native commands, the Linux and network providers — as one static musl binary of about 7 MB:

```bash
scripts/build-core.sh          # builds, checks it is static, runs it, holds it to its size budget
# which is, underneath:
cargo build --release -p ono-cli --no-default-features --features core --target x86_64-unknown-linux-musl
```

It leaves out the systemd, container, remote, spatial, temporal, change, graph, adapter and
KUANG/11 tiers. A command of a tier it leaves out answers `Ono-Sendai-E0104 resolve.not_in_build`,
naming the tier, with status 126; `get service` refuses with the same `provider.unavailable` a full
build gives on a host without systemd; `help` and completion show only what the build carries,
and `ono --version` names the profile. The default build is the full product, unchanged.

## Option 3: build the packages yourself

`scripts/package.sh` builds the same `.deb` and `.rpm` the release ships, into `dist/`
(ADR-0121, ADR-0123). It needs `cargo-deb`, `cargo-generate-rpm` and `cross`
(`cargo install --locked <tool>`) plus a container runtime — the binary is always compiled
inside a pinned Debian bookworm Rust image (named with its digest in `scripts/package.sh`), never
with the host toolchain, so the packages require the image's glibc and nothing newer from your
machine. Each packaged binary is held to the size budget of its target triple, and the RPM is
byte-reproducible:

```bash
scripts/package.sh                                   # dist/ono_0.9.1_amd64.deb, dist/ono-0.9.1-1.x86_64.rpm
scripts/package-check.sh                             # install and run them in fresh Debian and Fedora containers
scripts/package.sh --target aarch64-unknown-linux-gnu    # cross-build the arm64/aarch64 pair
```

A cross-built foreign package has the right architecture, binary and maintainer scripts, but
its library dependencies stay undeclared (`dpkg-shlibdeps` cannot read a foreign ELF) and it
is only checked structurally on this machine — the released packages are built and proven on
native runners for both architectures, which is why option 1 points at the release assets.

## Making it your login shell

This path is tested rather than hoped for: the project's acceptance suite installs `ono` as an
unprivileged user's login shell in a container on every run, cuts the network, and then does a
day's work in it — and `scripts/package-check.sh` proves the same for the packages, in fresh
Debian and Fedora containers on every release.

If you installed the package, `/etc/shells` is already taken care of and `chsh -s /usr/bin/ono`
is the whole step. For a hand-installed binary, register it first:

```bash
command -v ono | sudo tee -a /etc/shells
chsh -s "$(command -v ono)"
```

Log out, log back in. If something goes catastrophically wrong you can always
`chsh -s /bin/bash` from another session — or boot with `init=/bin/bash` if you enjoy drama.

Before you commit to that, read [Coming from Bash](Coming-from-Bash). Ono runs external
programs, pipes, redirections and job control perfectly well, but it does *not* speak POSIX
syntax, so your `.bashrc` is not going to come along for the ride.

## Where Ono keeps its things

Everything follows the XDG base directory spec.

| What | Default path | Override |
|---|---|---|
| Configuration | `~/.config/ono/config.ono` | `XDG_CONFIG_HOME`, `ONO_CONFIG_DIR`, `ONO_CONFIG` |
| System configuration | `/etc/ono/config.ono` | — |
| Themes | `~/.config/ono/themes/<name>.toml` | `XDG_CONFIG_HOME` |
| Pinned remote host keys | `~/.config/ono/trusted_hosts` | `XDG_CONFIG_HOME` |
| Hosts you recorded with `add host` | `~/.config/ono/hosts.json` | `XDG_CONFIG_HOME` |
| This host's link identity | `~/.config/ono/link_identity.pem` | `--host-key <path>` |
| Clients a listening agent here accepts | `~/.config/ono/authorized_clients` | `XDG_CONFIG_HOME` |
| KUANG/11 capability policy | `~/.config/ono/kuang/policy.yaml` | `XDG_CONFIG_HOME` |
| KUANG/11 publisher trust | `~/.config/ono/kuang/trust.yaml`, `/etc/ono/kuang/trust.yaml` | `ONO_KUANG_SYSTEM_TRUST` |
| KUANG/11 permission decisions | `~/.config/ono/kuang/permissions.yaml` | `XDG_CONFIG_HOME` |
| KUANG/11 model providers | `~/.config/ono/kuang/models.yaml` | `XDG_CONFIG_HOME` |
| KUANG/11 operator catalogs | `~/.config/ono/kuang/catalogs/`, `/etc/ono/kuang/catalogs/` | `ONO_SYSTEM_CONFIG_DIR` |
| KUANG/11 packages | `~/.config/ono/plugins` | `ONO_PLUGIN_PATH` |
| KUANG/11 compiled components | `~/.cache/ono/kuang/compiled/`, `/usr/lib/ono-sendai/kuang-compiled/` | `XDG_CACHE_HOME` |
| Temporal ledger (only once you `start recorder`) | `~/.local/share/ono/temporal/ledger.sqlite3` | `XDG_DATA_HOME` |
| Change plans | `~/.local/share/ono/change/plans.sqlite3` | `XDG_DATA_HOME` |
| File recovery points | `~/.local/share/ono/change/recovery/` | `XDG_DATA_HOME` |
| History | `~/.local/state/ono/history.jsonl` | `XDG_STATE_HOME` |
| Spatial pins | `~/.local/state/ono/pins.json` | `XDG_STATE_HOME` |
| KUANG/11 audit trail | `~/.local/state/ono/kuang/audit.jsonl` (moved aside at 16 MiB, three generations kept) | `XDG_STATE_HOME` |
| KUANG/11 package history entries | `~/.local/state/ono/history-packages/<package-id>.jsonl` | `XDG_STATE_HOME` |
| A package's private working directory (`process.exec`) | `~/.local/state/ono/kuang/<id>/work` | `XDG_STATE_HOME` |

Nothing is created until it is needed. The
temporal ledger, the plan store and the recovery store are created `0700`/`0600` the first time
something writes to them; a shell that never records and never plans creates none of them.
Note what is *not* in that table: the navigation trail. It is session state and is not written
to disk unless you set `spatial.trail.persist` (see [Configuration](Configuration)). Pins are,
which is why `jump @edge-proxy` still works tomorrow.

## Running it

```bash
ono                                    # a conversation, when stdin is a terminal
echo 'get process | count' | ono       # …and a script when it is not
ono -c 'get process | where memory > 1GiB'
ono script.ono arg1 arg2               # $args holds the rest
ono -                                  # read a script from stdin, explicitly
ono --agent                            # be the far end of a remote link
ono --agent --listen 127.0.0.1:7734    # …over an authenticated TCP transport
ono --agent --print-host-key           # the fingerprint a peer pins you by
ono --print-peer-key                   # this shell's own fingerprint, for an agent's operator
ono --complete 'get proc'              # what Tab would offer, as one JSON document (v0.6.3)
```

`ono --complete '<line>' [--cursor N]` asks the prompt's own completer about a line without a
terminal and answers one `ono.completion/1` document; `--cursor` is a byte offset into the line
and defaults to its end:

```text
$ ono --complete 'get proc'
{"line":"get proc","cursor":8,"start":4,"end":8,"complete":true,"candidates":[{"text":"process","kind":"target","doc":"A running process, identified by pid and start time to survive pid reuse."}]}
```

Useful flags: `--config <path>` to use exactly one file, `--no-config` to use none (your
escape hatch when a config file misbehaves), `-V`, `-h`. `ono --help` lists those,
`--complete` and `--print-peer-key`, and leaves out the `--agent` family — machinery for the far end of a link,
documented in [Remote Links](Remote-Links).

A bare `ono` decides between "prompt" and "script" by looking at whether stdin is a terminal,
not by how it was invoked. That is deliberate: the alternative silently ignores a piped script
and exits successfully having done nothing at all.

## Upgrading

Install the new package, or replace the binary. There is no daemon to restart, and the history
file is append-only JSON Lines that older and newer builds both read. A package upgrade keeps the
`/etc/shells` entry in place (ADR-0122), so a login shell survives it. The full guide is
[`docs/MIGRATION.md`](https://github.com/godspeed-you/ono-sendai/blob/main/docs/MIGRATION.md) in
the repository; the short version, newest first:

### To v0.9.1 — a security release: some plugin connections now ask once, and old wide grants are retired

Upgrade at once if you run KUANG/11 packages you did not write, above all `wasm-component` ones
(MIGRATION §21, [security advisories](https://github.com/godspeed-you/ono-sendai/security/advisories)).
A permission whose scope a package derives at run time — the Kubernetes provider's
`cluster-access`, for example — is no longer granted at install: the first use asks for the exact
host and port, and a script is refused with the `set permission … --scope hosts=… --scope ports=…`
line to run once. Grants an earlier release stored for such a permission without a value are
retired the first time the new shell reads them; restart open `ono` sessions after upgrading. A
`network.connect` grant must name both `hosts` and `ports` (`ports=*` is every port), host entries
match as written (`*.example.com` now reaches subdomains, a trailing `*` matches nothing), and a
granted name no longer reaches loopback or link-local addresses unless the grant names them.

### To v0.9.0 — nothing to do; a lost link now ends a remote `watch` with an error

Nothing is required (MIGRATION §20): configuration, history, scripts and KUANG/11 packages work as
with v0.8.0, and no component needs `kuang-compile` again. One behaviour of the plain shell changes
on purpose: a remote `watch` whose link is lost now ends with an error that names the link and a
non-zero status, where v0.8 ended it as if the source had finished. In the Deck, live views are
bound to the job that produces them ([The Deck](The-Deck#live-views)); three settings are new,
`deck.live.max_records`, `deck.live.max_bytes` and `deck.live.max_fps` ([Configuration](Configuration)).

### To v0.8.0 — nothing to do; `ono deck` is new

Nothing is required: configuration, history, scripts and KUANG/11 packages work as with v0.7.1, and
plain `ono` is still the normal shell. `ono deck` starts the optional full-screen workspace
([The Deck](The-Deck)); `ono ./deck` runs a script of that name.

### To v0.7.1 — compile your components once, and grant what an observer reads

A security release (MIGRATION §18). wasmtime moves to 48.0.11, so every compiled component is
refused once with `Ono-Sendai-K11105`, naming the `kuang-compile …` command to run; native-process
packages are unaffected. If you run a listening agent:

- **An observing client reads file content and environment values only when granted them by
  name.** `read file`, `tail file` and `get env` over a link answer `E1203 remote.capability_denied`
  until you run `set client-key <fingerprint> --allow file.read --allow env.read` — `--allow` sets
  the exact list, so name what the client already holds in the same command. A secret-named
  environment variable is served as `<redacted>` under every grant, and an agent serves none of its
  account's shell-session state (`get job`, `get link`, `get plugin`, …) to any peer.
- **One source may hold at most four pending handshakes**, and a peer that sends nothing for two
  seconds is closed.
- **A client key's label and a pinned host's name are one word**; a label with whitespace, `=` or
  a leading `#` is refused when written anew.
- **The agent's audit line quotes a value that is not a plain token**
  (`requested_capability="get process"`).

Everywhere else: `read file` reads at most 128 MiB and refuses devices; `tail file` hands a line
longer than 1 MiB over in pieces; a `process.exec` program of a plugin runs in
`~/.local/state/ono/kuang/<id>/work`; a consent answer stores exactly the values it showed — review
`get capability --plugin <id>` for grants an earlier release stored with pattern characters; a
rootless container's processes have `container = null`; `get process --tree` nests at most 256
levels; `explain` and completion start no program to learn an adapter's version.

### To v0.7.0 — the error headline, the preview and expiring results

Nothing is required: no component needs `kuang-compile`, configuration parses as before and the
history file migrates itself. Values, schemas and what `to yaml`, `to csv` and `to text` write are
unchanged. What a script can see (MIGRATION §17, and [Output and Rendering](Output-and-Rendering)):

- **An error reads `ono: error: <code> <name> <message>`**, then `target:`, `caused by:` and
  `help:` lines where the error carries them. A script that matches the code or the name is
  unaffected; one that matches the whole stderr line has to follow.
- **`render.table.max_rows` bounds only what a terminal shows.** A pipe, a file and `ono -c` get
  every value; bound them with `take` where a script relied on the cut.
- **A result reference past retention fails**: `@-N` naming an evicted or aged-out result is
  `E2001 result.expired`, and results expire after a day by default
  (`limits.history_result_age_ms`).
- **No `TERM` is a dumb terminal**, and `NO_COLOR` keeps the layout (`--plain` gives the plain one).
- **`to json` and `to jsonl` escape DEL, the C1 controls and format characters** as `\uXXXX`; the
  document parses to the same value.
- **A job that ended unsuccessfully reads `failed`** in `jobs`, `get job` and the prompt.
- **A completed name that is not a bare word is inserted quoted.**

### To v0.6.6 — compile your components once; a listening agent reads its configuration

wasmtime moves to 48.0.10: compile each component once with the `kuang-compile …` command the
refusal names (MIGRATION §16).

- **A listening agent reads `config.ono` and the `ONO_*` environment, as the shell does, and
  refuses to start on any configuration problem** — an unknown key, an unreadable file or a value
  out of range, a broken `/etc/ono/config.ono` included. Check the configuration before you
  restart an agent.
- **Package names are validated before any package manager runs**: a name beginning with `-`,
  apt patterns and rpm globs are refused with `type.mismatch`. `set package <name> --latest` is new.
- **`changes` refuses a window of more than 50,000 events** with `E1101 resource.item_limit`;
  narrow `--since`/`--until` or name a target.
- **`set client-key --allow a --allow b` grants both**; trust and authorization stores are written
  `0600` under a lock, and an update can be refused `io.busy` while another shell holds it.
- **`ono --agent` over stdio exits 0 after refusing a caller that never said hello**, having
  written the refusal on stdout.
- Event lookups (`at event`, `inspect event`, `why event`) answer with the code that says what
  happened, where they used to say `E1301` for every case.

v0.6.5 and v0.6.6 peers interoperate in both directions.

### To v0.6.5 — a destructive plugin command needs `--confirm`

wasmtime is unchanged, so components compiled by v0.6.4 load (MIGRATION §15).

- **A plugin command declared `risk: destructive` needs `--confirm` on every run**, in a script, a
  job and at a terminal alike. The Kubernetes provider's `remove k8s-resource` is one, so even its
  default server dry run reads `… --confirm`.
- **`get plugin` answers `ono.plugin/2`**, which has no `isolation` field; `execution_tier` names
  what an instance runs in, and `memory`, `cpu_time` and `jobs` are measured.
- **A package whose mutating command declares no risk, or one below its capabilities, is
  `package.invalid`**; its author has to declare it.
- A background job shares the session's plugin instances; an invocation beyond a package's
  concurrency ceiling waits for a slot.

### To v0.6.4 — compile your components once more

wasmtime moves to 48.0.8, so every compiled component is refused once with `Ono-Sendai-K11105`,
naming the `kuang-compile …` command; reinstalling the plugin with `install plugin` does the same
(MIGRATION §14). Nothing a correct v0.6.3 configuration or script relies on was removed. What can
look different: `enter <unit>.service` means the service and a cgroup is named by its path; a
redirected view follows a stated `COLUMNS`; `look` at the local root prints the links; an object
place carries scope markers, and crossing one prints a line on the diagnostic stream; several
schemas gained fields; and a journal entry whose `PRIORITY` is not one digit `0`–`7` is reported as
`E0908`.

### To v0.6.3 — compile your components once more, and read a few answers again

v0.6.3 moves the WebAssembly engine from wasmtime 47.0.4 to 48.0.5. An artifact is keyed on the
exact engine release, so every component package compiled for v0.6.2 is refused once with
`load.component_not_compiled` (`Ono-Sendai-K11105`, `reason: incompatible`), naming the
`kuang-compile …` command that fixes it. Run it once per component. Native-process packages, the
Kubernetes provider among them, are unaffected. They run as processes of your user account under
Ono's confinement, which is not a complete filesystem or network sandbox; install them only from
sources you are willing to run as yourself ([Plugins](Plugins-KUANG-11)).

Nothing a correct v0.6.2 configuration or script relies on was removed. Some answers are stricter
or richer (MIGRATION §11–§13):

- **`history.result_cache` is a retired name** for `limits.history_bytes_total`. Setting it now
  sets the real ceiling — it used to be read by nothing — and the shell says so once per session,
  on standard error; `ONO_HISTORY_RESULT_CACHE` is read as `ONO_LIMITS_HISTORY_BYTES_TOTAL`.
  Rewrite the line to silence the notice.
- **A plain `measure` reports `median` and `percentiles` as `null`.** Add `--median` or
  `--percentiles [90, 99]` where a script reads them.
- **A wrongly typed evaluated argument is refused** with `type.mismatch`, where it used to be
  dropped: `get command --verb ["get"]` no longer answers the whole registry.
- **A refusal prints the fields that decided it** (`stage:`, `limit:`, `setting:` …) between the
  message and the help, so a script that counted stderr lines reads a different part now; catch
  the error instead.
- **A materialization budget of zero is `resource.materialization_limit`** (E1103), raised before
  the stage reads anything.
- **`type`, `inspect`, `inspect limits` and `get context` answer typed records**, so `| to json`
  carries every declared field, `null` included.
- **`explain` with a quoted, braced or `$variable` subject is a producer** of
  `ono.execution-plan/1` and never runs its subject; `get process | explain "…"` is gone.
- **`to` takes a closed list of formats**, `jsonl` among them, and refuses a misspelt one.
- **A background job may not change directory**: `cd` inside `… &` is refused.
- **A redirected stream whose reader leaves ends that line with status 141**, and the shell
  carries on.

### To v0.6.2 — compile your components once

`ono` no longer carries a compiler. A WebAssembly component package installed before v0.6.2 has
no compiled artifact yet, so its first load refuses with `load.component_not_compiled`
(`Ono-Sendai-K11105`) and names the exact `kuang-compile …` command to run. Run it once per
component; the packages install `/usr/bin/kuang-compile`, and a source build needs it built too
(above). Every later upgrade that changes the WebAssembly engine asks again, once. A component
store below a directory other users can write is refused as `untrusted`, naming the directory
(MIGRATION §10).

### To v0.6.0 / v0.6.1 — nothing to do

Planned change is opt-in: a shell that never types `plan` behaves as v0.5 did. The new
`change.*` and `recovery.*` settings default to the reference configuration,
`change.default_protection = prefer` among them.
v0.6.1 is a polish release; a `custom` permission row now shows the scope actually stored.

### To v0.5.0 — nothing starts watching you

Persistent recording is off until you `start recorder` or set `temporal.recording.enabled`.
`look`'s change section can now say `unknown` where v0.4 showed nothing — it reports an absence
only where something was watching. The temporal errors are E1301–E1314 (the specification's
E1101–E1114 were already taken); match on names (MIGRATION §9).

### To v0.4.4 — keyless plugin signatures

Nothing changes for an existing package. A package may now carry a Sigstore bundle, and
`trust.yaml` may enrol a publisher's CI identity under `identities:` (MIGRATION §8).

### To v0.4.3 — plugins installed by name

No manifest migration. Existing grants are kept and shown as permissions (`allowed`, `custom`,
`legacy`); bounded extension-local capabilities such as `clock.read` are now included by default,
and `install plugin` grants a package's recommended, read-only access (MIGRATION §6, §7).

### From v0.4.0 to v0.4.1

v0.4.1 is a hardening release: no new language, no schema you can see, and one required
migration — **only if you run a directly listening agent over TCP**.

**v0.4.1 stops accepting anonymous TLS clients.** In v0.4.0 the agent authenticated itself to the
client and accepted whatever connected. Now both ends prove possession of a key, and an
authenticated client is still refused until an operator authorizes it. There is no flag that turns
that off. Once per client, before you upgrade the agent:

```bash
# On the client
ono --print-peer-key
```

Verify the fingerprint through a channel you already trust — read it aloud, compare it over an
existing SSH session, anything that is not the network you are about to authorize it on. Then on
the agent's host:

```bash
ono -c 'add client-key sha256:... --label my-laptop'
```

That grants observation and nothing else. Since Ono 0.7.1, observation does not include the content of
the agent account's files or the values of its environment: `--allow file.read` and `--allow env.read`
grant those by name, and a secret-named environment variable is never served. To let the client perform one action, name it:
`set client-key sha256:... --allow service.manage`. `get client-key` lists what is authorized and
`remove client-key` revokes. Skip the step and the client is refused with `Ono-Sendai-E1202
remote.unauthorized`, and the refusal carries the fingerprint to add — so the migration is
recoverable from the error message.

Three other things change, and none of them needs an action from you:

- **`host_key.pem` becomes `link_identity.pem`.** The file is copied once, mode `0600` preserved,
  and the old one is never deleted. Your agent keeps the same key and the same fingerprint, so
  clients that pinned it are not asked to re-trust anything.
- **A KUANG/11 plugin that only ran because a confinement control silently failed will now refuse
  to start**, with a diagnostic naming the control. That is the intended change; the remedy is to
  fix what the message names, not to disable the check.
- **A v0.4.0 client cannot talk to a v0.4.1 agent.** It fails safely rather than downgrading
  authentication. Upgrade both ends, or reach the machine over `--transport ssh`.

MIGRATION §1–§5 cover the v0.4.1 paths at length.

### From v0.3.0 to v0.4.0

Three things changed under existing names, and nothing else in the v0.3 surface moved:

- **`look` is now a command.** It shadows util-linux `look(1)`; the program stays reachable as
  `exec:look` (ADR-0124).
- **`find` is unchanged** and still findutils. The spatial search is `find place`, beside
  `find file`.
- **A failed `enter` answers `Ono-Sendai-E1001 spatial.not_found`**, whichever grammar you used
  — including `enter user nobody`, which answered `resolve.target_not_found` in v0.3. A script
  that catches the old code around an `enter` needs updating (ADR-0191).

If you want none of it, `set config spatial.enabled = false` leaves the typed shell and every
ordinary command working, and the spatial verbs refuse by name rather than disappearing.

## Uninstalling

`chsh -s /bin/bash` first if you had made it your login shell. Then, for the package:

```bash
sudo apt remove ono        # or: sudo dnf remove ono — unregisters /usr/bin/ono from /etc/shells
rm -rf ~/.config/ono ~/.local/state/ono ~/.local/share/ono ~/.cache/ono
```

For a hand-installed binary:

```bash
rm ~/.local/bin/ono ~/.local/bin/kuang-compile
rm -rf ~/.config/ono ~/.local/state/ono ~/.local/share/ono ~/.cache/ono
```

`~/.local/share/ono` holds the temporal history, the change plans and the file recovery points:
read `get recovery` before you delete a recovery point you might still want.

If you had linked remote hosts or installed packages, `rm -rf ~/.config/ono` takes the pinned
host keys, this machine's link identity, the authorized clients, the publisher trust store and
the capability policy with it — deliberate, but worth knowing before you type it.

No hooks, no litter, nothing left in a systemd unit somewhere.

---

Next: [First Five Minutes](First-Five-Minutes).
