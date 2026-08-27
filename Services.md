# Services

Units as the service manager sees them, over systemd's D-Bus API. Not `systemctl` output with a
regex on top.

| Command | Status | Notes |
|---|---|---|
| `get service` | works | list or resolve units |
| `start service` | works | needs privilege |
| `stop service` | works | needs privilege |
| `restart service` | works | needs privilege |
| `watch service` | works | live state transitions |
| `trace service` | works | unit → processes → sockets → files |
| `enter service` | works | the object context |
| `set service` | declared | use `systemctl enable/disable` |

## Listing

```text
local://~ > get service | where name ~= /ssh/ | select name state substate enabled
NAME                      STATE     SUBSTATE   ENABLED
ssh.socket                active    running    true
sshd-keygen.service       inactive  dead       true
ssh.service               active    running    false

local://~ > get service | group state
KEY       COUNT
active      415
inactive    210

local://~ > get service | where state == "failed" | select name description
```

`ono.service/1` carries `name`, `description`, `state`, `substate`, `pid`, `enabled`, `since`,
`provider` and `unit_file`. The selector is a unit name — `get service ssh.service` — and
`--provider` picks a named service provider instead of the active one.

On a machine without systemd the provider degrades honestly to `provider.unavailable` rather
than answering an empty list, so "there is no service manager here" stays distinguishable from
"there are no services".

## Starting, stopping, restarting

```text
start service nginx
stop service nginx
restart service nginx
get service | where state == "failed" | restart service
```

All three are `privilege: elevated`, and the answer is an `ActionResult` per target rather than
a thrown error:

```text
local://~ > stop service ssh.service
TARGET                               OPERATION  STATUS  CHANGED  DURATION
ono.service/1[systemd, ssh.service]  stop       failed  false        19ms
```

That is what a refusal looks like when you are not root. Nothing was stopped, nothing threw,
and the row is data you can filter. Elevate the way you always did (`sudo ono -c '…'`), or run
Ono as a privileged user for that session — there is no persistent root context in v0.2.0.

**Remember that a `failed` row still exits 0 in this build.** If a script depends on the
outcome, check the rows:

```text
get service | where state == "failed" | restart service | where status == failed | count
```

## Standing inside a service

```text
local://~ > enter service ssh.service
local://service/ssh.service > get process | select pid name
PID    NAME
18118  sshd

local://service/ssh.service > get context
DEPTH  KIND    TARGET   IDENTITY     SELECTOR
0      local   null     null         null
1      object  service  ssh.service  --service ssh.service

local://service/ssh.service > leave
```

The frame contributes an implicit selector and nothing else. `get process` inside it is exactly
`get process --service ssh.service`, and `explain` will print that explicit form when you ask.
A command with no meaning for a service fails with `resolve.target_not_found` naming the frame
— it never quietly widens back to the whole machine. That refusal is the entire safety argument
for object contexts. More in [Context and Navigation](Context-and-Navigation).

## Watching

```text
watch service
watch service --every 5s | to json
```

State transitions arrive as events. In a terminal the table updates in place; piped, you get
plain event values. Piping an unbounded live stream into something that is neither a terminal
nor a serialiser is refused with the fix named:

```text
local://~ > watch service
ono: Ono-Sendai-E0801 a live stream needs a representation when nobody is watching
```

(That is what you see when stdout is not a terminal — at a prompt you get the live table.)

## Tracing

```text
local://~ > trace service ssh.service
ssh.service
+-- owns -> process/18118 sshd
|   +-- parent -> process/1 systemd
```

Unit to processes, sockets, configuration files and dependencies. `--depth` and `--relations`
narrow it. `trace service <name> | view tree` if you would rather walk it with arrow keys.

## Recipes

```text
# what is broken
get service | where state == "failed" | select name description

# what is enabled but not running
get service | where enabled == true | where state != "active" | select name state

# restart everything that failed, and report what refused
get service | where state == "failed" | restart service | where status == failed

# what is this unit actually running
enter service nginx
get process
leave

# the shape of the machine
get service | group state
```

---

Next: [Storage](Storage).
