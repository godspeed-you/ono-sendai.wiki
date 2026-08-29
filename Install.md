# Install

Ten minutes, most of which is Rust compiling if you go that route. Linux only — Ono talks to
procfs, netlink, NSS and systemd directly, and none of those exist on the other operating
systems.

## Option 1: install the package

The [v0.4.0 release](https://github.com/godspeed-you/ono-sendai/releases/tag/v0.4.0) ships a
`.deb` and an `.rpm` for x86_64 and aarch64 as release assets, built by CI on native runners for
each architecture (`.github/workflows/release.yml`: `ubuntu-24.04` and `ubuntu-24.04-arm`) and
installed into fresh Debian and Fedora containers on both architectures — as root, and as an
unprivileged user whose login shell is `ono` — before anything is published
(`scripts/package-check.sh`). They need glibc 2.34 or newer: Debian 12, Ubuntu 22.04, Fedora
and RHEL 9 and their relatives.

```bash
# Debian, Ubuntu and relatives
sudo apt install ./ono_0.4.0_amd64.deb          # or ono_0.4.0_arm64.deb
# Fedora, RHEL and relatives
sudo dnf install ./ono-0.4.0-1.x86_64.rpm       # or ono-0.4.0-1.aarch64.rpm
```

The package installs `/usr/bin/ono`, the licence and the generated command reference under
`/usr/share/doc/ono/`, and registers `/usr/bin/ono` in `/etc/shells` (ADR-0122) — so `chsh`
accepts it without further ceremony:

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
ono --version      # ono 0.4.0
ono -c 'get process | count'
```

(v0.3.0 is the previous release: 170 commands, no spatial interface and no host-key pinning.
The v0.2.0 release carried only a bare x86-64 binary, running 56 of the 170 it declared.)

## Option 2: build it yourself

You need Rust **1.94 or newer**. The repository pins the toolchain in `rust-toolchain.toml`,
so rustup picks the right one without being asked.

```bash
git clone https://github.com/godspeed-you/ono-sendai
cd ono-sendai
cargo build --release -p ono-cli
install -m 0755 target/release/ono ~/.local/bin/ono
```

The workspace is 30 crates, so the first build is a decent coffee. Incremental builds after
that are quick.

`main` holds the released v0.4.0 and is what this wiki documents; `implementation` is where
work happens and may be ahead of it. Both answer `ono --version` with the workspace version.

## Option 3: build the packages yourself

`scripts/package.sh` builds the same `.deb` and `.rpm` the release ships, into `dist/`
(ADR-0121, ADR-0123). It needs `cargo-deb`, `cargo-generate-rpm` and `cross`
(`cargo install --locked <tool>`) plus a container runtime — the binary is always compiled
inside a pinned container (`rust:1.94-slim-bookworm` for the host's own architecture), never
with the host toolchain, so the packages require the image's glibc rather than your machine's:

```bash
scripts/package.sh                                   # dist/ono_0.4.0_amd64.deb, dist/ono-0.4.0-1.x86_64.rpm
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
| Pinned remote host keys | `~/.config/ono/hosts.json` | `XDG_CONFIG_HOME` |
| This host's agent key | `~/.config/ono/host_key.pem` | `--host-key <path>` |
| KUANG/11 capability policy | `~/.config/ono/kuang/policy.yaml` | `XDG_CONFIG_HOME` |
| KUANG/11 publisher trust | `~/.config/ono/kuang/trust.yaml`, `/etc/ono/kuang/trust.yaml` | `ONO_KUANG_SYSTEM_TRUST` |
| KUANG/11 packages | `~/.config/ono/plugins` | `ONO_PLUGIN_PATH` |
| History | `~/.local/state/ono/history.jsonl` | `XDG_STATE_HOME` |
| Spatial pins | `~/.local/state/ono/pins.json` | `XDG_STATE_HOME` |
| KUANG/11 audit trail | `~/.local/state/ono/kuang/audit.jsonl` | `XDG_STATE_HOME` |

Nothing is created until it is needed, and history is not even read until you reach for it.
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
```

Useful flags: `--config <path>` to use exactly one file, `--no-config` to use none (your
escape hatch when a config file misbehaves), `-V`, `-h`. The `--agent` family is not in `-h`,
because it is machinery for the far end of a link rather than something you type by hand — see
[Remote Links](Remote-Links).

A bare `ono` decides between "prompt" and "script" by looking at whether stdin is a terminal,
not by how it was invoked. That is deliberate: the alternative silently ignores a piped script
and exits successfully having done nothing at all.

## Upgrading

Install the new package, or replace the binary. There is no state migration to do, no daemon
to restart, and the history file is append-only JSON Lines that older and newer builds both
read. A package upgrade keeps the `/etc/shells` entry in place (ADR-0122), so a login shell
survives it.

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
rm -rf ~/.config/ono ~/.local/state/ono
```

For a hand-installed binary:

```bash
rm ~/.local/bin/ono
rm -rf ~/.config/ono ~/.local/state/ono
```

If you had linked remote hosts or installed packages, `rm -rf ~/.config/ono` takes the pinned
host keys, the publisher trust store and the capability policy with it — deliberate, but worth
knowing before you type it.

No hooks, no litter, nothing left in a systemd unit somewhere.

---

Next: [First Five Minutes](First-Five-Minutes).
