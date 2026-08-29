# Users, Groups and Environment

Three small families that mostly answer questions you would otherwise ask `getent`, `id`,
`loginctl` and `env`. Account management goes through the shadow-utils tools, read by exit
status only — and, unprivileged, answers a structured refusal.

| Command | Status | Notes |
|---|---|---|
| `get user` | works | from NSS |
| `get group` | works | from NSS |
| `get env` | works | the environment as records |
| `set env` | works | a shell builtin |
| `remove env` | works | a shell builtin |
| `get session` | works | from systemd-logind over D-Bus |
| `add/remove/set user`, `add/remove/set group` | works | through `useradd` and friends; need root |
| `watch user`, `watch group`, `trace user` | works | |
| `enter user`, `enter group` | works | object contexts |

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

Both selectors resolve — the name and the number:

```text
local://~ > get user 0
UID  NAME  HOME   SHELL
  0  root  /root  /bin/bash
```

`get group 0` is `root` the same way.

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
local://~ > printenv FOO
bar
local://~ > remove env FOO
local://~ > echo "[$FOO]"
[]
```

`set env` and `remove env` are shell builtins rather than provider commands, because the
environment is the session's. `set` and `remove` with any other target — `set file`,
`set service`, `remove user` — go to the registry like every other command.

`get env` answers from the session's live environment, and says where each variable came from:

```text
local://~ > set env FOO = bar; get env FOO | to json
[{"exported":true,"name":"FOO","source":"shell","value":"bar"}]
local://~ > get env HOME | select name source | to json
[{"name":"HOME","source":"inherited"}]
local://~ > set env FOO = bar; remove env FOO; get env FOO | count
VALUE
0
```

## Sessions

```text
local://~ > get session
ID  USER                  SEAT   TTY   TYPE         STATE   SINCE
2   ono.user/1 {uid: ...  null   null  unspecified  active  2026-08-27 15:37:...
1   ono.user/1 {uid: ...  seat0  tty2  wayland      active  2026-08-27 15:37:...

local://~ > get session --user william | select id type state
```

`ono.session/1` comes from systemd-logind over D-Bus: `id`, `user`, `seat`, `tty`, `type`,
`class`, `state`, `since`, `leader`, `service`, `scope`, `remote` and `remote_host`. A machine
without logind answers `provider.unavailable` (E0401) with the reason — never "nobody is logged
in".

## Account management

```text
local://~ > add user testuser-ono --shell /bin/false
TARGET                    OPERATION     STATUS  CHANGED  DURATION
ono.user/1[testuser-ono]  ono.user.add  failed  false       116us

local://~ > add user testuser-ono --shell /bin/false | to json
[{"changed":false,"error":{"code":"Ono-Sendai-E0302","help":"`useradd --shell /bin/false
testuser-ono` is what would run; elevate explicitly (spec §17.2) rather than re-running blind",
…,"name":"io.permission_denied", …},"message":"changing the account database needs root, and
this shell runs as uid 1000","operation":"ono.user.add","status":"failed", …}]
```

`add user <name> [--uid] [--home] [--shell] [--group]`, `set user <name> [--shell] [--home]
[--group]`, `remove user <name>`, and `add/remove/set group` (`--gid`; `--member <user>` adds or
removes a membership instead of creating or deleting the group) run `useradd`, `usermod`,
`userdel`, `groupadd`, `groupmod`, `groupdel` and `gpasswd`, read by exit status. Unprivileged,
each is one `failed` row before anything runs, with the exact command that would have run in
the help text, and the exit status is 1; the account database is provably untouched. That is
what the acceptance suite proves — the privileged success path is unproven there. A `set` with
nothing to set is refused first (`name what should change: --shell, --home, --group`), and
removing an account that is not there is `io.not_found` naming it.

## Tracing, entering, watching

```text
local://~ > trace user root
root
+-- runs -> process/1 systemd
|   +-- child -> process/399 systemd-journal

local://~ > enter user root
local://user/root > get process | count
VALUE
154
local://user/root > leave

local://~ > watch user | take 1 | select kind source | to json
[{"kind":"snapshot","source":"poll"}]
```

`trace user` draws the processes a user runs and the primary group (`runs`, `primary-group`);
it takes no `--depth`. Inside `enter user root`, `get process` is `get process --user root`;
inside `enter group root` only commands with a group to narrow by have a meaning — `get user`
there is refused, not widened. `watch user` and `watch group` poll the account database.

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

# who is logged in, and how
get session | select id user seat type state
```

## Identity as a place

```text
local://~ > enter identity; look
IDENTITY / PC12-Ubuntu   local/identity

 exits
   users          52
   groups         83
   sessions       2
```

`enter user root` both pushes a context frame and moves you to `local/identity/users/root`; from
there `near` lists what the account reaches. See [Spatial Navigation](Spatial-Navigation).

---

Next: [Network](Network).
