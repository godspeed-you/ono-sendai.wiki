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
local://~ > get user root | inspect | select provenance | to json
[{"provenance":{"provider":"linux.nss","observed":"2026-12-06T13:36:49.851963151Z","source":"getpwnam(3) / getpwuid(3)","link":"local","schema":"ono.user/1","confidence":null}}]
```

Wherever another record points at a user — a process's `user`, a file's `owner` — the table
shows the name (`root`), and the whole `ono.user/1` travels underneath.

## Groups

```text
local://~ > get group | take 3
GID  NAME    MEMBERS
  0  root    []
  1  daemon  []
  2  bin     []

local://~ > get group root
local://~ > get group | where "operator" in members | select name members | take 2
NAME   MEMBERS
adm    [syslog, operator]
cdrom  [operator]
```

`ono.group/1` is `gid`, `name`, `members`. Note that `members` holds the *supplementary*
membership list from the group database — a user's primary group does not appear there, exactly
as `getent group` shows it.

## Environment

```text
local://~ > get env | take 2
NAME  VALUE           EXPORTED
HOME  /home/operator  true
LANG  C.UTF-8         true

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

`set env` and `remove env` are shell builtins, with no provider behind them, because the
environment is the session's. `set` and `remove` with any other target — `set file`,
`set service`, `remove user` — go to the registry like every other command.

`get env` answers from the session's live environment, and says where each variable came from:

```text
local://~ > set env FOO = bar; get env FOO | to json
[{"name":"FOO","value":"bar","exported":true,"source":"shell"}]
local://~ > get env HOME | select name source | to json
[{"name":"HOME","source":"inherited"}]
local://~ > set env FOO = bar; remove env FOO; get env FOO | count
VALUE
0
```

### Over a link

A remote client sees a host's environment only when it was granted `env.read` *(since v0.7.1)*.
A client added with `add client-key` observes, and an observer is refused `get env` over the link
with `Ono-Sendai-E1203 remote.capability_denied` (`denied_because=read_not_granted`); `set
client-key <fingerprint> --allow env.read` grants it, together with the actions the client
already holds, since `--allow` sets the exact list. Whatever the grant, an agent serves a
variable as `<redacted>` when its name contains `PASSWORD`, `TOKEN`, `SECRET`, `API_KEY`,
`CREDENTIAL`, `PASSWD`, `PASSPHRASE`, `PRIVATE_KEY`, `_PWD`, `AUTH`, `DSN` or `COOKIE`, in any
case, or when its value is a URL with credentials (`scheme://user:pass@host`). `PWD` and `OLDPWD`
are still served; `SSH_AUTH_SOCK` and `XAUTHORITY` are redacted. Locally, `get env` prints every
value as it is. See [Remote Links](Remote-Links).

## Sessions

```text
local://~ > get session
ID  USER      SEAT   TTY   TYPE         STATE   SINCE
1   operator  seat0  tty2  wayland      active  2026-10-01 09:03:11 +02:00
2   operator  null   null  unspecified  active  2026-10-01 09:03:11 +02:00

local://~ > get session --user operator | select id type state
```

`ono.session/1` comes from systemd-logind over D-Bus: `id`, `user`, `seat`, `tty`, `type`,
`class`, `state`, `since`, `leader`, `service`, `scope`, `remote` and `remote_host`. A machine
without logind answers `provider.unavailable` (E0401) with the reason — never "nobody is logged
in".

## Account management

```text
local://~ > add user testuser-ono --shell /bin/false
TARGET                    OPERATION     STATUS  CHANGED  DURATION
ono.user/1[testuser-ono]  ono.user.add  failed  false       185us

local://~ > add user testuser-ono --shell /bin/false | to json
[{"target":"ono.user/1[testuser-ono]","operation":"ono.user.add","status":"failed","changed":false,
"message":"changing the account database needs root, and this shell runs as uid 1000",
"error":{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission", …,
"help":"`useradd --shell /bin/false testuser-ono` is what would run; elevate explicitly (spec §17.2) rather than re-running blind", …},
"duration":"170501ns"}]
```

(The JSON is one line; it is wrapped here to fit.)

`add user <name> [--uid] [--home] [--shell] [--group]`, `set user <name> [--shell] [--home]
[--group]`, `remove user <name>`, and `add/remove/set group` (`--gid`; `--member <user>` adds or
removes a membership instead of creating or deleting the group) run `useradd`, `usermod`,
`userdel`, `groupadd`, `groupmod`, `groupdel` and `gpasswd`, read by exit status. Unprivileged,
each is one `failed` row before anything runs, with the exact command that would have run in
the help text, and the exit status is 1; the account database is provably untouched. That is
what the acceptance suite proves — the privileged success path is unproven there. A `set` with
nothing to set is refused first (`name what should change: --shell, --home, --group`), and
removing an account that is not there is `io.not_found` naming it.

Before you elevate, `plan` with the same command shows what the change would touch and how far
it could be undone — and runs nothing, as any user:

```text
local://~ > plan add user testuser-ono --shell /bin/false
PLAN / de0e  rev 1  sealed

intent
  add user testuser-ono --shell /bin/false
…
protection
  UNPROTECTED !

  by domain
    filesystem-persistent    preserve-exact    UNPROTECTED    !
    identity-security-state  preserve-exact    COMPENSATABLE  !
…
risk
  HIGH
    irreversibility - 1 effect(s) cannot be undone by any recovery asset: the...
…
verification
  user testuser-ono exists
```

Account changes plan as UNPROTECTED as a whole: the account database entry could be written
back, the home directory a new account gets could not. [Changing Things](Changing-Things)
explains the levels.

## Tracing, entering, watching

```text
local://~ > trace user root
root
+-- runs -> process/1 systemd
|   +-- child -> process/449 systemd-oomd
|   |   +-- parent -> process/1 systemd (already shown)
…

local://~ > enter user root
local://user/root > get process | count
VALUE
174
local://user/root > look
root / example   local/user/root

 exits
   groups         1
   processes      unknown — available on request
   files          unsupported — no provider answers for the `files` of a User
local://user/root > leave

local://~ > watch user | take 1 | select kind source | to json
[{"kind":"snapshot","source":"poll"}]
```

`trace user` draws the processes a user runs and the primary group (`runs`, `primary-group`);
it takes no `--depth`. Inside `enter user root`, `get process` is `get process --user root`;
inside `enter group root` only commands with a group to narrow by have a meaning — `get user`
there is refused, never widened. `watch user` and `watch group` poll the account database.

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
IDENTITY / example   local/identity

 exits
   users          51
   groups         82
   sessions       2

 67 more neighbours not shown — `near` lists them
```

`enter user root` both pushes a context frame and moves you to the place `local/user/root`
(the `look` header above); from there `near` lists what the account reaches. See [Spatial Navigation](Spatial-Navigation).

---

Next: [Network](Network).
