# Users, Groups and Environment

Three small families that mostly answer questions you would otherwise ask `getent`, `id` and
`env`. Reading works; account management does not.

| Command | Status | Notes |
|---|---|---|
| `get user` | works | from NSS |
| `get group` | works | from NSS |
| `get env` | works | the environment as records |
| `set env` | works | a shell builtin |
| `remove env` | works | a shell builtin |
| `get session` | declared | no provider answers `session` in this build |
| `add/remove/set user`, `add/remove/set group` | declared | use `useradd` and friends |
| `watch user`, `watch group`, `trace user` | declared | |
| `enter user`, `enter group` | declared | |

## Users

```text
local://~ > get user | take 3
UID  NAME    HOME       SHELL
  0  root    /root      /bin/bash
  1  daemon  /usr/sbin  /usr/sbin/nologin
  2  bin     /bin       /usr/sbin/nologin

local://~ > get user root
local://~ > get user | where shell !~= /nologin|false/ | select uid name shell
```

The name selector works. The numeric one does not: `get user 0` returns nothing rather than
root, and the same goes for `get group 0`. Resolve by name, or filter with `where uid == 0`.

`ono.user/1` carries `uid`, `name`, `primary_group` (a `ref<ono.group/1>`), `home`, `shell` and
`gecos`. Identity is the `uid`, so a user whose name cannot be resolved still arrives as a
usable object with its number intact — which is exactly what you want when you are staring at a
file owned by `1004` on a box whose LDAP is down.

The provider is NSS, and it says so:

```text
"provenance": {"provider": "linux.nss", "source": "getpwnam(3) / getpwuid(3)", …}
```

## Groups

```text
local://~ > get group | take 3
GID  NAME    MEMBERS
  0  root    []
  1  daemon  []
  2  bin     []

local://~ > get group root
local://~ > get group | where "you" in members | select name members
NAME  MEMBERS
adm   [syslog, you, deploy]
```

`ono.group/1` is `gid`, `name`, `members`. Note that `members` holds the *supplementary*
membership list from the group database — a user's primary group does not appear there, exactly
as `getent group` shows it.

## Environment

```text
local://~ > get env | take 3
NAME       VALUE                      EXPORTED
AI_AGENT   claude-code                true
CLAUDECODE 1                          true

local://~ > get env PATH
local://~ > get env | where name ~= /^ONO_/ | select name value
local://~ > get env --exported | count
```

Records, not a flat string namespace — so you can filter, sort and count them like anything
else. `$env.PATH` is the expression form of the same data, and `$PATH` finds the shell binding
first and the environment second.

### Setting and unsetting

```text
local://~ > set env FOO = bar
local://~ > echo $FOO
bar
local://~ > get env | where name == "FOO"
NAME  VALUE  EXPORTED
FOO   bar    true

local://~ > remove env FOO
local://~ > echo "[$FOO]"
[]
```

`set env` and `remove env` are shell builtins rather than provider commands, because the
environment is the session's. `set` and `remove` with any *other* target report
`resolve.target_not_found` — that is the builtin claiming the name, not the registry being
confused:

```text
local://~ > set file /etc/hostname --mode 0644
ono: Ono-Sendai-E0102 `set` has no target `file`
  `set env` and `set config` are the targets phase A carries
```

## Sessions

```text
local://~ > get session
ono: Ono-Sendai-E0102 no provider answers `session`
```

Declared, contracted, and without a provider in this build. `loginctl` is over there.

## Recipes

```text
# accounts a human could actually log into
get user | where shell !~= /nologin|false/ | select uid name shell home

# who owns the processes on this machine
get process | group user.name

# system accounts vs real ones
get user | where uid < 1000 | count

# every ONO_ setting in this session
get env | where name ~= /^ONO_/ | select name value

# does PATH contain what I think it does
get env PATH | to text --field value
```

---

Next: [Network](Network).
