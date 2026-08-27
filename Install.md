# Install

Ten minutes, most of which is Rust compiling if you go that route. Linux only — Ono talks to
procfs, netlink, NSS and systemd directly, and none of those exist on the other operating
systems.

## Option 1: take the prebuilt binary

Every [release](https://github.com/godspeed-you/ono-sendai/releases) carries a Linux x86-64
binary and its checksum. It is dynamically linked against glibc, so any reasonably current
distribution will run it.

```bash
curl -LO https://github.com/godspeed-you/ono-sendai/releases/download/v0.2.0/ono-v0.2.0-linux-x86_64
curl -LO https://github.com/godspeed-you/ono-sendai/releases/download/v0.2.0/ono-v0.2.0-linux-x86_64.sha256

sha256sum ono-v0.2.0-linux-x86_64          # compare the hash with the .sha256 file by eye
chmod +x ono-v0.2.0-linux-x86_64
install -m 0755 ono-v0.2.0-linux-x86_64 ~/.local/bin/ono
```

A small wart: the `.sha256` file records the absolute path of the machine that built it, so
`sha256sum -c` will complain about a missing file unless you rename yours to match. Comparing
the hex by eye works fine and is what the file is for.

Check it landed:

```bash
ono --version      # ono 0.2.0
ono -c 'get process | count'
```

If `~/.local/bin` is not on your `PATH`, this is the moment to fix that, in whatever shell is
currently in charge.

## Option 2: build it yourself

You need Rust **1.94 or newer**. The repository pins the toolchain in `rust-toolchain.toml`,
so rustup picks the right one without being asked.

```bash
git clone https://github.com/godspeed-you/ono-sendai
cd ono-sendai
cargo build --release -p ono-cli
install -m 0755 target/release/ono ~/.local/bin/ono
```

The workspace is 21 crates, so the first build is a decent coffee. Incremental builds after
that are quick.

Note that `main` holds the released v0.2.0 and `implementation` is where work happens. This
wiki documents `implementation` after the run of 2026-08-27, in which every declared command
was delivered; the binary from either branch still answers `ono --version` with `ono 0.2.0`.
The prebuilt v0.2.0 release runs 56 of the 170 commands, so if you want what these pages
describe, build from `implementation`.

## Making it your login shell

This path is tested rather than hoped for: the project's acceptance suite installs `ono` as an
unprivileged user's login shell in a container on every run, cuts the network, and then does a
day's work in it.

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
| History | `~/.local/state/ono/history.jsonl` | `XDG_STATE_HOME` |
| KUANG/11 packages | `~/.config/ono/plugins` | `ONO_PLUGIN_PATH` |

Nothing is created until it is needed, and history is not even read until you reach for it.
See [Configuration](Configuration) for what goes in the config file.

## Running it

```bash
ono                                    # a conversation, when stdin is a terminal
echo 'get process | count' | ono       # …and a script when it is not
ono -c 'get process | where memory > 1GiB'
ono script.ono arg1 arg2               # $args holds the rest
ono -                                  # read a script from stdin, explicitly
ono --agent                            # be the far end of a remote link
```

Useful flags: `--config <path>` to use exactly one file, `--no-config` to use none (your
escape hatch when a config file misbehaves), `-V`, `-h`.

A bare `ono` decides between "prompt" and "script" by looking at whether stdin is a terminal,
not by how it was invoked. That is deliberate: the alternative silently ignores a piped script
and exits successfully having done nothing at all.

## Upgrading

Replace the binary. There is no state migration to do, no daemon to restart, and the history
file is append-only JSON Lines that older and newer builds both read.

## Uninstalling

```bash
rm ~/.local/bin/ono
rm -rf ~/.config/ono ~/.local/state/ono
```

And `chsh -s /bin/bash` if you had made it your login shell. No hooks, no `/usr` litter,
nothing left in a systemd unit somewhere.

---

Next: [First Five Minutes](First-Five-Minutes).
