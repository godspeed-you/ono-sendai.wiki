# Network

Sockets, interfaces, routes and neighbours, straight from netlink and `sock_diag`. No `ss`
output was parsed in the making of this page. (If your fingers type `ss -tln` or `ip a` anyway,
their adapters answer with the same `ono.socket/1` and `ono.interface-address/1` records, and
`ss`'s own `RTNETLINK answers:` lines stay off the terminal when it succeeds; see
[External Command Adapters](External-Command-Adapters).)

| Command | Status | Notes |
|---|---|---|
| `get socket` | works | with endpoints and owning process |
| `get connection` | works | the connection-oriented view |
| `get interface` | works | addresses, state, counters |
| `get address` | works | one record per configured address *(new in v0.6.4)* |
| `get route` | works | routing table entries |
| `get neighbor` | works | ARP / NDP |
| `watch socket` | works | live socket lifecycle |
| `trace socket` | works | socket → process → service |
| `trace connection` | works | |
| `watch interface`, `watch route` | works | rtnetlink subscription, snapshots and changes |
| `trace interface`, `trace route` | works | routes, neighbours, bound sockets; via |
| `enter interface`, `enter socket` | works | object contexts |
| `resolve dns` | works | the system resolver, or one nameserver with `--server` |
| `test port` | works | a TCP probe with timing and error |
| `stop socket`, `set/add/remove interface`, `start/stop interface`, `add/remove/set route` | works | over rtnetlink / sock_diag; need `CAP_NET_ADMIN` |

## Sockets

```text
local://~ > get socket --listening | select local.port protocol state | take 5
PORT  PROTOCOL  STATE
53    tcp       listen
22    tcp       listen
8082  tcp       listen
631   tcp       listen
53    tcp       listen
```

Options: `--listening`, `--protocol <string>`, `--resolve` (reverse-resolve peer names — off by
default, because the result is derived data and resolution can block). The selector is a port.

`local` and `remote` are `ref<ono.endpoint/1>` values, and a table shows each one as the
`address:port` you would type:

```text
local://~ > get socket --listening | select local protocol state | take 3
LOCAL          PROTOCOL  STATE
127.0.0.53:53  tcp       listen
0.0.0.0:22     tcp       listen
0.0.0.0:8082   tcp       listen
```

The value behind the cell is still the whole record — `to json` writes
`{"address":"0.0.0.0","port":22,"path":null,"host":null}`.

Reach through them in `select` and `sort` when you want one part:

```text
get socket --listening | select local.port protocol state
get socket --listening | select local.port protocol | sort port
```

### Ports in predicates

Both spellings work — the port selector and a predicate over the endpoint:

```text
local://~ > get socket 22 | select local.port protocol state
PORT  PROTOCOL  STATE
22    tcp       listen
22    tcp       listen

local://~ > get socket | where local.port == 22 | select local.port protocol state
note: 865 values excluded because the condition could not be decided on them (spec §10.5)
PORT  PROTOCOL  STATE
22    tcp       listen
22    tcp       listen
```

The note counts the sockets that have no port to compare — Unix sockets, mostly — so the
predicate was unknown for them. It goes to stderr and never into the data.

`port` is a semantic scalar, and it compares against an integer — `where port > 1000` and
`where local.port == 22` are ordinary comparisons, not type errors. A field the endpoint does
not have is still refused before anything is enumerated.

## Connections

```text
local://~ > get connection | where state == "established" | select {lport: local.port} {raddr: remote.address} {rport: remote.port} | take 4
LPORT  RADDR          RPORT
34130  160.79.104.10  443
34334  160.79.104.10  443
39984  160.79.104.10  443
44408  160.79.104.10  443
```

Two `.port` paths in one `select` collide on the field name `port`, which is why the record
literals are doing the renaming. See [Values and Types](Values-and-Types).

## Interfaces

```text
local://~ > get interface
NAME     STATE    ADDRESSES                               MTU  MAC
lo       unknown  [127.0.0.1/8, ::1/128]                65536  null
eth0     up       [192.168.0.167/24, fd3f:1d0f:fe5b...   1500  00:15:5d:00:2a:00
docker0  down     [172.17.0.1/16, fe80::c8bc:cfff:f...   1500  ca:bc:cf:f5:5e:38
```

Addresses are a list of `ipnetwork` values, ready to compare as they are.

`get address` *(new in v0.6.4)* lists the same addresses as records of their own,
`ono.interface-address/1`, one per address the kernel's address dump holds, with the interface,
the family, the scope (`global`, `site`, `link`, `host`), the label and whether it is `dynamic`:

```text
local://~ > get address | take 5
INTERFACE  FAMILY  ADDRESS                                 SCOPE
lo         inet    127.0.0.1/8                             host
eth0       inet    192.168.0.167/24                        global
docker0    inet    172.17.0.1/16                           global
lo         inet6   ::1/128                                 host
eth0       inet6   fd3f:1d0f:fe5b:0:215:5dff:fe00:2a00/64  global
```

These are the records the `ip address` adapter hands over too, and the members of the network
place's `addresses` exit.

```text
get interface | where state == "up" | select name addresses
get interface | where name ~= /^veth/ | count
get interface | inspect            # counters, flags, everything netlink offered
```

## Routes and neighbours

```text
local://~ > get route | take 4
DESTINATION     GATEWAY      INTERFACE  METRIC  PROTOCOL
null            192.168.0.1  eth0          100  dhcp
172.17.0.0/16   null         docker0      null  kernel
192.168.0.0/24  null         eth0          100  kernel
127.0.0.0/8     null         lo           null  kernel

local://~ > get neighbor | take 3
ADDRESS        MAC                INTERFACE  STATE
224.0.0.251    01:00:5e:00:00:fb  eth0       noarp
224.0.0.251    01:00:5e:00:00:fb  docker0    noarp
192.168.0.147  1c:86:9a:31:70:d6  eth0       stale
```

A `null` destination is the default route. `get route --table <name>` reads another routing
table (`local`, `main`, …), `--family inet|inet6` restricts the address family, and
`--interface <name>` is what `enter interface` fills in — all three are honoured.

```text
get route | where destination == null | select gateway interface
get route --table local | count
get route --family inet6 | count
get neighbor | where state == "reachable" | select address mac interface
```

## Names and reachability

```text
local://~ > resolve dns localhost
NAME       TYPE  ADDRESS
localhost  A     127.0.0.1

local://~ > resolve dns 127.0.0.1 | select type name address | to json
[{"type":"PTR","name":"localhost","address":"127.0.0.1"}]

local://~ > resolve dns example.com --server 1.1.1.1 --type A
NAME         TYPE  ADDRESS
example.com  A     172.66.147.243
example.com  A     104.20.23.154

local://~ > resolve dns localhost --server 1.1.1.1
ono: error: Ono-Sendai-E0301 io.not_found 1.1.1.1 answered NXDOMAIN for `localhost`
  help: the nameserver states that the name does not exist

local://~ > test port 127.0.0.1 22
HOST       PORT  PROTOCOL  REACHABLE  DURATION  ERROR
127.0.0.1    22  tcp       true          123us  null

local://~ > test port 127.0.0.1 1
HOST       PORT  PROTOCOL  REACHABLE  DURATION  ERROR
127.0.0.1     1  tcp       false          92us  Connection refused (os error ...
```

`resolve dns <name|address> [--type A|AAAA|…]` asks the resolver every program on this machine
uses — `resolv.conf` and NSS — and an address performs a reverse lookup. `--server <ip>` skips
all of that and asks one nameserver directly, with Ono's own DNS client; that is how you compare
what the local resolver says against what the outside world says. A name nothing answers to is a
structured error naming who said so, never an empty list.

`test port <host> <port> [--timeout] [--protocol]` is a TCP connect with timing. A closed port
is `reachable: false` with the error text in the row and exit status **0** — the probe answered;
it is the port that did not.

## Changing the network

```text
local://~ > add route 10.99.0.0/24 --gateway 127.0.0.1 --interface lo | to json
[{"target":"ono.route/1[10.99.0.0/24]","operation":"ono.route.add","status":"failed","changed":false,
"message":"the kernel refused the netlink request: operation not permitted (EPERM)",
"error":{"code":"Ono-Sendai-E0302","name":"io.permission_denied","kind":"permission", …,
"help":"NETLINK_ROUTE needs CAP_NET_ADMIN for this; `explain` reports the privilege a command needs before it runs", …},
"duration":"389102ns"}]
```

(One line of JSON, wrapped here.)

`add/remove/set route`, `add/remove/set interface`, `start/stop interface` and `stop socket`
are real requests over rtnetlink and `sock_diag`. Unprivileged, the kernel refuses each with
`EPERM`, which arrives as one `failed` row per target with `io.permission_denied` and exit
status 1 — nothing is changed, and `get route` afterwards proves it. That refusal is what the
acceptance suite proves; the privileged success paths are not exercised there. `set interface`
without a property is refused before anything is resolved (`name what should change: --mtu,
--up`), and `stop socket` is destructive, so in a script it needs `--confirm`:

```text
local://~ > get socket --listening | take 1 | stop socket
ono: error: Ono-Sendai-E0701 safety.confirmation_required `stop socket` is destructive and was not confirmed
  help: nothing was changed. Write `stop socket --confirm` to act (spec §17.4)
```

The route and interface write commands take `--dry-run`: the provider builds the netlink
request, sends nothing, and answers `skipped` with what it would have done:

```text
local://~ > add route 10.99.0.0/24 --gateway 127.0.0.1 --interface lo --dry-run | select status message | to json
[{"status":"skipped","message":"would add the route 10.99.0.0/24 via 127.0.0.1"}]
```

`plan` goes further and asks what the change would cut off. Put it in front of the same command:

```text
local://~ > plan stop interface eth0
PLAN / ac27  rev 1  sealed

intent
  stop interface eth0
…
impact
  direct        eth0
  related       14 direct dependents
  unknown       ? its `addresses`, its `routes`, eth0

protection
  UNPROTECTED !

  by domain
    network-runtime       no-recovery-required  COMPENSATABLE  ⇝
    remote-system         compensate            UNPROTECTED    !
…
risk
  HIGH
…
verification
  interface eth0 state == down
…
PLAN NOT EXECUTED
```

When a connected remote link (`tcp` or `ssh` transport) leaves this host through the interface
or route a plan touches, the plan says so as a CRITICAL risk naming the link — the change would
cut the line you are standing on. [Changing Things](Changing-Things) explains plans,
protection and approval.

## Watching

```text
watch socket
watch socket --every 1s | to jsonl
watch interface | take 1 | to json
watch route | take 1 | select kind source | to json
```

Events carry `kind`, `at`, the object (`socket`, `interface`, `route`) and the changed fields,
exactly like process events, and every one says how it was obtained. Since v0.4 `watch
interface` and `watch route` say `source: subscription` — they listen on the rtnetlink multicast
groups — while `watch socket` still says `poll`. Neither of the netlink pair takes `--every`;
there is no interval to set when the kernel is doing the telling. See
[Live Watching](Live-Watching).

## Tracing

```text
local://~ > trace socket --port 22
tcp/:22

local://~ > get connection | where state == "established" | take 1 | trace connection
tcp/192.168.0.167:35172
+-- owner -> process/855671 2.1.286
|   +-- parent -> process/4204 claude
|   |   +-- parent -> process/3831 bash
…

local://~ > trace interface lo
lo
+-- route -> route/local
|   +-- via -> lo (already shown)
…
+-- neighbor -> neighbor/0.0.0.0
+-- neighbor -> neighbor/::1
+-- neighbor -> neighbor/ff02::16
…

local://~ > trace route 127.0.0.0/8
route/local
+-- via -> lo
|   +-- route -> route/local (already shown)
…
```

`trace socket` and `trace connection` resolve a socket to its owning process, its service and
its peer; `trace socket --port <n>` is honoured. A socket owned by another user shows the node
and no `owner` edge — `/proc/<pid>/fd` is not yours to read, and the graph records that under
`ono.graph.failures` instead of guessing. `trace interface` draws the routes, neighbours and
bound sockets of an interface; `trace route <destination>` the interface it goes via. The
route selector is a network, so the default route (destination `null`) is reached through the
pipeline: `get route | where destination == null | take 1 | trace route`.

`trace connection --remote <ip>` finds the connections to that peer by itself. Where there are
none, it says so — with one cosmetic flaw, an empty name in the message:

```text
local://~ > trace connection --remote 203.0.113.9
ono: error: Ono-Sendai-E0102 resolve.target_not_found nothing to trace: no connection answers to ``
  help: `get connection` shows what exists
```

## Standing inside an interface or a socket

```text
local://~ > enter interface lo
local://interface/lo > get route | count
VALUE
4
local://interface/lo > leave
local://~ > enter socket 22
local://socket/0.0.0.0:22 > get socket | select local | to json
[{"local":{"address":"0.0.0.0","port":22,"path":null,"host":null}},{"local":{"address":"::","port":22,"path":null,"host":null}}]
```

`get route` inside an interface frame is `get route --interface lo`. A command the frame cannot
narrow — `get socket` inside `enter interface lo` — is refused, never widened. See
[Context and Navigation](Context-and-Navigation). `get host` and the host-probing family belong
to [Remote Links](Remote-Links).

## Recipes

```text
# what is listening, and on what
get socket --listening | select local.port protocol state | sort port

# is anything on the port I want
get socket 8080 | count

# who am I talking to right now
get connection | where state == "established" | select {peer: remote.address} | group peer

# interfaces that are up and have a v4 address
get interface | where state == "up" | select name addresses

# the default gateway
get route | where destination == null | select gateway interface

# is the database reachable from here, and how fast
test port db.internal 5432 --timeout 2s

# what does this name resolve to
resolve dns example.com --type A
```

## The network as a place

`enter network` stands you in the domain, and every one of its exits is counted. `addresses`
and `namespaces` read `unsupported` up to v0.6.3; since v0.6.4 `get address` and `get namespace`
answer for them:

```text
local://~ > enter network; look
NETWORK / example   local/network

 exits
   interfaces     3
   addresses      8
   routes         24
   neighbors      21
   listeners      87
   connections    804
   namespaces     15

 landmarks
   0.0.0.0:8082   public listener — listening on 0.0.0.0:8082
   :::22          public listener — listening on :::22
   0.0.0.0:22     public listener — listening on 0.0.0.0:22
   :::22          privileged — owned by uid 0
   0.0.0.0:22     privileged — owned by uid 0

 881 more neighbours not shown — `near` lists them
```

`namespaces` holds every kind of namespace, grouped by `type` the way `lsns` shows them, and
`get namespace` lists them with the number of processes in each and the lowest pid with its
command line.

`find place --where local.port == 8080` finds a listener without your knowing what serves it,
and `follow process` walks from there to the process that holds it — where you may read that
process's open files. The other way round works too *(since v0.6.4)*: at a process place the
`endpoints` exit lists the remote ends of the process's connections (`process.connects_to`, read
from the sockets the process holds), so `near endpoints` or `follow endpoint` answers "who does
this process talk to" without a detour through each socket. See
[Spatial Navigation](Spatial-Navigation).

---

Next: [Services](Services).
