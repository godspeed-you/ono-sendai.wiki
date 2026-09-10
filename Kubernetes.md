# Kubernetes

> Kubernetes is not a command namespace inside Ono. It is a system Ono can understand.

The Kubernetes provider is a KUANG/11 package, `ono-plugin-kubernetes`, maintained in its own
repository: [ono-sendai-kubernetes](https://github.com/godspeed-you/ono-sendai-kubernetes). It
speaks HTTPS to the API server itself, with no `kubectl` anywhere in the path. It turns every kind
the cluster serves into typed objects, and it puts the cluster into the same geography that
`look`, `near`, `enter` and `follow` already walk.

This page takes you from nothing to working inside a cluster, in the order you will need it:

1. [Install the plugin](#1-install-the-plugin)
2. [Give Ono access to a cluster](#2-give-ono-access-to-a-cluster) — the kubeconfig
3. [Check the connection](#3-check-the-connection) — `get k8s-cluster`
4. [Read the cluster](#4-read-the-cluster) — `get k8s-pod` and friends
5. [Enter the cluster](#5-enter-the-cluster) — `enter`, `look`, `near`, `follow`
6. [Investigate](#6-investigate) — relations, `why`, conditions, events, logs, watches
7. [Change something](#7-change-something) — `set` and `remove`, dry run first
8. [Cloud clusters and login helpers](#8-cloud-clusters-and-login-helpers) — EKS, GKE, AKS
9. [A playground cluster in two minutes](#9-a-playground-cluster-in-two-minutes)
10. [Troubleshooting](#10-troubleshooting)
11. [Limits and rough edges](#11-limits-and-rough-edges)

Every flag, field and error code is listed in the [Kubernetes Reference](Kubernetes-Reference).

**Verified against:** the provider at v0.2.3, Ono-Sendai built from `implementation` after
v0.5.0, and a `kind` cluster running Kubernetes v1.37.0, on 2026-09-10. Every output on this
page comes from that run. The names in it — the context `ono-admin`, the namespaces `ono-alpha`
and `ono-beta`, the Deployment `checkout` — come from the provider's demo fixtures, which
[section 9](#9-a-playground-cluster-in-two-minutes) builds for you.

---

## 1. Install the plugin

Requirements: Linux on x86_64, `ono` **0.4.4 or newer**.

Download the `.deb` or `.rpm` from the
[provider's releases](https://github.com/godspeed-you/ono-sendai-kubernetes/releases) and install
it with your package manager:

```bash
sudo apt install ./ono-plugin-kubernetes_0.2.3_amd64.deb     # Debian, Ubuntu
sudo dnf install ./ono-plugin-kubernetes-0.2.3-1.x86_64.rpm  # Fedora, RHEL
```

The package places a signed payload under `/usr/lib/ono-sendai/plugin-sources/` and does
nothing else. Ono installs it into its own store, and asks you what it may do:

```text
$ ono
local://~ > install plugin kubernetes
Source: system package (ono-plugin-kubernetes)

Recommended access:
  - Connect to Kubernetes clusters
  - Read Kubernetes configuration (paths ~/.kube/config, ~/.kube/*.yaml)
  - Use Kubernetes credentials
  - Add Kubernetes relationships to Ono
  - Keep plugin state and read the clock

Asked only when needed:
  - Run an external login helper

Not granted:
  - Change Kubernetes resources

Install with recommended access? [Y/n/details]
```

Answer `y`. The recommended access can read every cluster your kubeconfig reaches and can change
none of them; [section 7](#7-change-something) turns on writing when you want it.

`get permission kubernetes` shows what was decided, at any time:

```text
local://~ > get permission kubernetes
TITLE                        STATE     WHEN         SCOPE
Connect to Kubernetes cl...  allowed   always       the exact value in use, d...
Read Kubernetes configur...  allowed   always       paths ~/.kube/config, ~/....
Use Kubernetes credentials   allowed   always       unscoped
Add Kubernetes relations...  included  automatic    the package's own declare...
Keep plugin state and re...  included  automatic    null
Run an external login he...  ask       when-needed  the exact value in use, d...
Change Kubernetes resources  denied    explicit     the provider instance it ...
```

Nothing else is needed. The package loads by itself at the first `get k8s-…` of a session; you
never have to type `load plugin`.

Signature trust, upgrades and removal are covered in [Plugins (KUANG/11)](Plugins-KUANG-11) and
the provider's [README](https://github.com/godspeed-you/ono-sendai-kubernetes#verifying-the-package).

---

## 2. Give Ono access to a cluster

Ono reaches a cluster through the same file `kubectl` uses: a **kubeconfig**. A kubeconfig names
clusters (an API server address and its certificate authority), users (a credential) and
**contexts**, each of which pairs one cluster with one user and optionally a default namespace.
One of the contexts is the `current-context`.

If `kubectl get pods` works on your machine today, you already have one at `~/.kube/config`,
and Ono can use it as it is. Skip ahead to [section 3](#3-check-the-connection).

### Where Ono looks

| You write | Ono reads |
|---|---|
| nothing | `~/.kube/config` |
| `--kubeconfig ~/.kube/lab.yaml` | that one file |
| `--kubeconfig ~/.kube/config:~/.kube/lab.yaml` | both, merged in order the way `kubectl` merges them: the first file to define a name wins, and the first non-empty `current-context` wins |

Three things about this table surprise people who come from `kubectl`:

- **`$KUBECONFIG` is invisible to the plugin.** A KUANG/11 package starts with an environment
  built from `PATH`, `HOME`, `LC_ALL` and `TZ` alone. Hand your list over explicitly:
  `--kubeconfig $KUBECONFIG`. `get k8s-cluster` states this itself, in its `capabilities` field.
- **`~/.kube/*.yaml` is a permission, and Ono reads no file from it by itself.** The plugin may
  read any file matching that pattern; you choose which by naming it with `--kubeconfig`.
- **Every file the kubeconfig points to counts.** A kubeconfig that names its certificates as
  file paths — `certificate-authority: /…/ca.crt`, `client-certificate:`, `client-key:` — makes
  the plugin read those files too, under the same permission. Inline `…-data:` fields need no
  extra read.

### A kubeconfig outside `~/.kube`

The plugin may read `~/.kube/config` and `~/.kube/*.yaml`, and nothing else. A file elsewhere is
refused, with the path it tried:

```text
local://~ > get k8s-cluster --kubeconfig ~/elsewhere.yaml
ono: Ono-Sendai-E0401 provider.unavailable the query named neither a kubeconfig `context` nor a
  `host`, and this provider does not guess an API server
  … The kubeconfig that would have supplied a default was not read: the kubeconfig at
  `/home/me/elsewhere.yaml` could not be read: `filesystem.read` is granted, but
  `/home/me/elsewhere.yaml` is outside the granted scope
```

You have two ways out.

**Copy the file into `~/.kube/`** — the simplest, and what the k3s recipe below does.

**Or widen the permission**, naming *every* path the plugin should read:

```text
local://~ > set permission kubernetes kubeconfig-read --scope "paths=~/.kube/config,~/.kube/*.yaml,~/elsewhere.yaml"
TITLE                          STATE   WHEN    SCOPE
Read Kubernetes configuration  custom  always  paths ~/.kube/config, ~/.kube/...
```

> **Careful:** `--scope` *replaces* the path list. `--scope paths=~/elsewhere.yaml` on its own
> makes `~/.kube/config` unreadable, and every command without `--kubeconfig` fails. Always
> repeat `~/.kube/config,~/.kube/*.yaml` in the list. The decision is stored in
> `~/.config/ono/kuang/policy.yaml`; the `SCOPE` column of `get permission` still shows the
> package's default list after a change, so read that file when you want certainty.
> ([ono-sendai#128](https://github.com/godspeed-you/ono-sendai/issues/128))

The same applies to certificate files: a minikube kubeconfig points into `~/.minikube/`, so add
that directory, e.g. `paths=~/.kube/config,~/.kube/*.yaml,~/.minikube/**`.

### Getting a kubeconfig in the first place

Whoever runs the cluster decides how you get a credential. The common cases:

| Cluster | How the kubeconfig reaches you |
|---|---|
| **kind** | `kind create cluster --name play` writes the context `kind-play` into `~/.kube/config` and makes it current. Certificates are inline. Works immediately. |
| **k3s** (on this machine) | k3s writes `/etc/rancher/k3s/k3s.yaml`, readable only by root. Copy it: `sudo install -m 600 -o $USER /etc/rancher/k3s/k3s.yaml ~/.kube/k3s.yaml`, then `--kubeconfig ~/.kube/k3s.yaml`. For a remote k3s host, copy the file over and change `server: https://127.0.0.1:6443` to the host's address. |
| **minikube** | Writes the context `minikube` into `~/.kube/config`, with certificates as files under `~/.minikube/`. Widen the permission as shown above. |
| **EKS, GKE, AKS** | The cloud CLI writes the context, and a login helper produces the token. See [section 8](#8-cloud-clusters-and-login-helpers). |
| **a colleague or a platform team** | Usually a kubeconfig file with an inline `token:` or client certificate. Save it as `~/.kube/<name>.yaml` (mode `600`). |

What the plugin understands in a kubeconfig:

- **Credentials:** an inline bearer `token`, client certificates (inline or as files), and `exec`
  login helpers (`client.authentication.k8s.io/v1` and `v1beta1`). When a user entry has several,
  the token wins, then the helper, then the certificate.
- **Trust:** `certificate-authority-data`, `certificate-authority`, and `insecure-skip-tls-verify`.
  Plain `http://` servers and servers with a path prefix work too.
- **Contexts:** `cluster`, `user`, `namespace`.

What it silently ignores, so that such a user entry connects **anonymously** and the API server
answers with its own refusal: `tokenFile`, the legacy `auth-provider`, `username`/`password`,
`proxy-url`, `tls-server-name` and impersonation (`as`). If your cluster needs one of these, put
the token inline, or run `kubectl proxy` and point Ono at it with `--host 127.0.0.1` (port 8001
is the default for `--host`; the proxy adds the credential, and the provider speaks plain
HTTP/1.1 to it).

---

## 3. Check the connection

`get k8s-cluster` is the first command to run against any cluster. It answers even when the
cluster is unreachable, so it is also the first command when something is wrong.

```text
local://~ > get k8s-cluster
uid                    kubernetes:ono-admin
name                   ono-admin
server                 https://127.0.0.1:40429
reachable              true
server_version         v1.37.0
tls                    verified
fingerprint            2914c051924e1e42c1a850975ed9391fe1de3c5ca05d070aa2fb3a...
fingerprint_signals    [origin, server-public-key, kube-system-uid]
kube_system_uid        fc573ef0-72ed-484c-bda3-fb44d46bdc66
credential_identity    kubernetes-admin
effective_identity     kubernetes-admin
effective_groups       [kubeadm:cluster-admins, system:authenticated]
impersonating          false
unknowns               []
probes                 {GET /version: answered 200, GET /api: answered 200, G...
latency_ms             {GET /version: 42, GET /api: 1, GET /apis: 2, GET /api...
capabilities           {watch: supported by provider, available on resource, ...
…
```

What to read in it:

| Field | Tells you |
|---|---|
| `reachable` | whether the API server answered at all. `false` comes with a reason in `unknowns`. |
| `tls` | `verified`, `insecure: certificate verification disabled`, or `none: plain HTTP/1.1` |
| `effective_identity`, `effective_groups` | who the API server thinks you are. This decides what RBAC lets you see. |
| `fingerprint` | which cluster this is, from signals a reused name cannot fake. Two contexts that reach one cluster share it. |
| `capabilities` | per feature: whether the provider supports it and whether this cluster and your identity allow it |

For the one-line version: `get k8s-cluster | select name reachable server_version effective_identity`.

### Choosing a context

Without `--context` Ono uses the kubeconfig's `current-context`. Name another one on any command:

```text
local://~ > get k8s-cluster --context ono-restricted | select name reachable effective_identity
NAME            REACHABLE  EFFECTIVE_IDENTITY
ono-restricted  true       system:serviceaccount:ono-alpha:reader
```

There is no `get k8s-context` yet. To list the contexts your kubeconfig defines, name one that
does not exist — the refusal lists the real ones:

```text
local://~ > get k8s-cluster --context nope
ono: Ono-Sendai-E0401 provider.unavailable the kubeconfig defines no context `nope`; naming a
  context that is not there is a different answer from connecting to the wrong one
  the kubeconfig (~/.kube/config) defines these contexts: ono-admin, ono-restricted. …
```

### Saving keystrokes

If you work with one non-default kubeconfig or context all day, an alias in
`~/.config/ono/config.ono` carries the flags for you, and extra flags append to it:

```text
alias kpod = get k8s-pod --context ono-admin
```

```text
local://~ > kpod --namespace ono-beta | select name namespace
NAME    NAMESPACE
pair-a  ono-beta
pair-b  ono-beta
```

Use `alias`. A `fn` wrapping a `get k8s-…` fails in this build
([section 11](#11-limits-and-rough-edges)).

---

## 4. Read the cluster

Every kind has a noun, prefixed `k8s-`, and `get` reads it:

```text
local://~ > get k8s-pod --all_namespaces | select name namespace phase node
NAME                         NAMESPACE           PHASE    NODE
coredns-559f6c778d-b5tv9     kube-system         Running  ono-demo-control-plane
etcd-ono-demo-control-plane  kube-system         Running  ono-demo-control-plane
…
checkout-59c64c85cf-22hrb    ono-alpha           Running  ono-demo-control-plane
pair-a                       ono-beta            Running  ono-demo-control-plane
```

The nouns for everyday work: `k8s-namespace`, `k8s-node`, `k8s-pod`, `k8s-deployment`,
`k8s-replicaset`, `k8s-statefulset`, `k8s-daemonset`, `k8s-job`, `k8s-cronjob`, `k8s-service`,
`k8s-endpointslice`, `k8s-ingress`, `k8s-configmap`, `k8s-secret`, `k8s-serviceaccount`,
`k8s-persistentvolumeclaim`, `k8s-persistentvolume`, `k8s-storageclass`, `k8s-networkpolicy`.
RBAC, quotas, webhooks and the rest of the platform kinds have nouns too — the full list is in
the [reference](Kubernetes-Reference#targets). `get k8s-<TAB>` completes them.

### Which namespace

In order of precedence:

1. `--namespace <ns>`, or `--all_namespaces`;
2. the options of the **last query in this session that named a `--context`** — Ono replays its
   context, kubeconfig and namespace for a query that names none;
3. the default namespace of the context in the kubeconfig.

```text
local://~ > get k8s-pod --context ono-admin --namespace ono-beta | count
VALUE
2
local://~ > get k8s-pod | select name namespace
NAME    NAMESPACE
pair-a  ono-beta
pair-b  ono-beta
```

Rule 2 is convenient at a prompt and confusing in a script. In scripts, write `--context` and
`--namespace` on every command.

### Shaping the answer

The provider's records are wide. At a terminal a bare `get` prints every field of every object,
one block per object; `select` picks the columns you care about, and the rest of the language
applies unchanged:

```text
local://~ > get k8s-deployment --namespace ono-alpha | select name desired_replicas ready_replicas
local://~ > get k8s-pod --all_namespaces | where restarts > 0 | sort restarts desc
local://~ > get k8s-pod --all_namespaces | where namespace == "kube-system" | count
local://~ > get k8s-pod --namespace shop | to json
```

Two filters run on the API server, exactly as Kubernetes defines them:

```text
local://~ > get k8s-pod --selector 'app=api,tier!=cache'
local://~ > get k8s-pod --field_selector 'status.phase=Running'
```

`--name <name>` reads one object at its own address. `--name` needs the object's own
permission and `get … | where name == …` needs the list permission; with tight RBAC one of them
may work where the other is refused.

### Any kind at all, including CRDs

`k8s-resource` reads whatever the server serves, including custom resources nobody compiled into
the plugin:

```text
local://~ > get k8s-resource --namespace ono-alpha --kind Widget --group ono.test | select name spec
```

`--kind` is resolved against the cluster's own discovery; add `--group` where two groups serve
the same kind, `--version` for a version other than the preferred one, `--resource` for the REST
name (`widgets`) when the kind is ambiguous.

### Secrets

`get k8s-secret` shows which keys exist and what mounts them. The values stay on the server.

### When the answer is incomplete

A namespace you may not list comes back as a refusal naming what is missing, after any records
that did arrive:

```text
local://~ > get k8s-pod --context ono-restricted --namespace ono-beta
ono: Ono-Sendai-E0401 provider.unavailable the query did not see everything it asked about:
  namespace/ono-beta: list denied
  The records that did arrive are true. What is missing is named above — a denial, an unserved
  API, an API group whose own server did not answer and an exhausted budget are different
  things, and none of them means the cluster is empty.
```

An empty table always means the cluster answered "nothing here". A denial is always an error
that says *denied*.

---

## 5. Enter the cluster

Here is the part the `get` commands do not show you: a cluster, its namespaces and its objects
are **places**. You can stand in one, look around, and walk along the relationships Kubernetes
asserts. The commands are the ordinary spatial ones from [Spatial Navigation](Spatial-Navigation).

### Stepping in

You enter a Kubernetes place by piping exactly one object into `enter`:

```text
local://~ > get k8s-cluster | enter
local/kubernetescluster/ono-admin://~ >
```

The prompt now names the place. Any `k8s-` object works the same way:

```text
local://~ > get k8s-namespace | where name == "ono-alpha" | enter
local/kubernetesnamespace/ono-alpha://~ >

local://~ > get k8s-pod --namespace ono-alpha | take 1 | enter
local/kubernetespod/checkout-59c64c85cf-22hrb://~ >
```

If the pipe carries more than one object, `take 1` or a `where` narrows it first.

### Looking around

`look` describes where you stand:

```text
local/kubernetescluster/ono-admin://~ > look
ono-admin / PC12-Ubuntu   local/kubernetescluster/ono-admin

 exits
   io.github.godspeed-you.kubernetes.namespace_to_cluster.inverse 7
   io.github.godspeed-you.kubernetes.node_to_cluster.inverse 1
   io.github.godspeed-you.kubernetes.persistentvolume_to_cluster.inverse 1
   io.github.godspeed-you.kubernetes.storageclass_to_cluster.inverse 2

 landmarks
   kube-system    recently changed — created 2026-09-10T07:41:36Z
   ono-alpha      recently changed — created 2026-09-10T07:41:56Z
   …
```

**Reading the exits.** Each exit is a relation with a count. The names are the plugin's full
relation ids, and they read as `<from>_to_<to>`: `pod_to_node` leads from a Pod to its Node.
`.inverse` walks the same edge backwards, so at the cluster,
`namespace_to_cluster.inverse 7` means *the seven namespaces that belong to this cluster*.
In a namespace the exits are its contents:

```text
local/kubernetesnamespace/ono-alpha://~ > look
ono-alpha / PC12-Ubuntu   local/kubernetesnamespace/ono-alpha

 exits
   io.github.godspeed-you.kubernetes.pod_to_namespace.inverse 4
   io.github.godspeed-you.kubernetes.service_to_namespace.inverse 1
   io.github.godspeed-you.kubernetes.replicaset_to_namespace.inverse 3
   io.github.godspeed-you.kubernetes.deployment_to_namespace.inverse 3
   io.github.godspeed-you.kubernetes.configmap_to_namespace.inverse 4
   io.github.godspeed-you.kubernetes.secret_to_namespace.inverse 1
   io.github.godspeed-you.kubernetes.namespace_to_cluster 1
   io.github.godspeed-you.kubernetes.ingress_to_namespace.inverse 0
   …
```

And at a Pod, the exits are what it hangs off — its Node, its ReplicaSet, its ServiceAccount, the
ConfigMaps it mounts — plus the Services and EndpointSlices that point at it:

```text
local/kubernetespod/checkout-59c64c85cf-22hrb://~ > look
 exits
   io.github.godspeed-you.kubernetes.service_to_pod.inverse 1
   io.github.godspeed-you.kubernetes.endpointslice_to_pod.inverse 1
   io.github.godspeed-you.kubernetes.pod_to_node 1
   io.github.godspeed-you.kubernetes.pod_to_replicaset 1
   io.github.godspeed-you.kubernetes.pod_to_serviceaccount 1
   io.github.godspeed-you.kubernetes.pod_to_configmap 1
   io.github.godspeed-you.kubernetes.pod_to_namespace 1
   io.github.godspeed-you.kubernetes.pod_to_secret 0
   …
```

`0` is a real answer: the Pod mounts no Secret.

### What is next to me

`near` lists the neighbours as objects, one per row:

```text
local/kubernetespod/checkout-59c64c85cf-22hrb://~ > near | select display_name spatial_type
DISPLAY_NAME            SPATIAL_TYPE
checkout                KubernetesService
checkout-grm7t          KubernetesEndpointSlice
ono-demo-control-plane  KubernetesNode
checkout-59c64c85cf     KubernetesReplicaSet
checkout-sa             KubernetesServiceAccount
kube-root-ca.crt        KubernetesConfigMap
ono-alpha               KubernetesNamespace
```

`near <relation>` looks along one exit:

```text
local/kubernetesnamespace/ono-alpha://~ > near io.github.godspeed-you.kubernetes.deployment_to_namespace.inverse
RELATION                           DISPLAY_NAME  SPATIAL_TYPE          STATE
io.github.godspeed-you.kuberne...  checkout      KubernetesDeployment  available
io.github.godspeed-you.kuberne...  rollout       KubernetesDeployment  available
io.github.godspeed-you.kuberne...  scaler        KubernetesDeployment  available
```

### Walking: `follow`

`follow <relation>` moves along an exit. Where it leads to exactly one place, that is enough:

```text
local/kubernetespod/checkout-59c64c85cf-22hrb://~ > follow io.github.godspeed-you.kubernetes.pod_to_node
local/kubernetesnode/ono-demo-control-plane://~ >
```

Where it leads to several, `follow` lists them and waits for you to name one:

```text
local/kubernetesnamespace/ono-alpha://~ > follow io.github.godspeed-you.kubernetes.deployment_to_namespace.inverse
ono: Ono-Sendai-E1002 spatial.ambiguous_selector `…deployment_to_namespace.inverse` reaches 3 places:
  checkout  ono:lifetime:e5f904690cd6e78839675a97e4d9614d
  rollout   ono:lifetime:7e46a25e7f3139b70ca5f09d99fd759c
  scaler    ono:lifetime:1e3b1d0f1b6ebe16dfc7a0efcc89cb0d
  name which one — `follow … <selector>` — or list them with `near …`
```

So a full walk from the cluster down to a Pod reads:

```text
local://~ > get k8s-cluster | enter
local/kubernetescluster/ono-admin://~ > follow io.github.godspeed-you.kubernetes.namespace_to_cluster.inverse ono-alpha
local/kubernetesnamespace/ono-alpha://~ > follow io.github.godspeed-you.kubernetes.pod_to_namespace.inverse checkout-59c64c85cf-22hrb
local/kubernetespod/checkout-59c64c85cf-22hrb://~ > trail --compact
local > ono-admin > ono-alpha > checkout-59c64c85cf-22hrb
```

The relation ids are long; `<TAB>` completes them, and every refusal lists the ones the current
place has. `enter <name>` inside a Kubernetes place answers `spatial.not_found` — use `follow`,
or pipe the object in with `get … | enter`.

### Getting back

| Command | Takes you |
|---|---|
| `up` | one step up the hierarchy: Pod → namespace → cluster |
| `back` | to where you were before the last move |
| `home` | to the root of your own machine, `local` |
| `trail` | nowhere — it shows the path you took |

```text
local/kubernetespod/checkout-59c64c85cf-22hrb://~ > up
local/kubernetesnamespace/ono-alpha://~ > up
local/kubernetescluster/ono-admin://~ > up
ono: Ono-Sendai-E1005 spatial.no_parent … `KubernetesCluster` is the top of what its package
  contributes, so `up` has nowhere to go from here
local/kubernetescluster/ono-admin://~ > home
local://~ >
```

### A place is a view, and `get` stays explicit

Standing in a namespace changes what `look` and `near` show. It leaves `get` alone: in
`ono-beta`, a plain `get k8s-pod` still answers with the namespace from
[the precedence rules above](#which-namespace). Write `--namespace` when you mean one.

Where you stand also resets with the session: the trail is session state, and pins on Kubernetes
places do not work yet ([section 11](#11-limits-and-rough-edges)).

---

## 6. Investigate

Once you know *where* something is, these nouns say *how it is connected* and *what state it is
in*. Most take the object as `--kind` and `--name` (plus `--namespace`).

### Relationships, with evidence

```text
local://~ > get k8s-relation --namespace ono-alpha --kind Pod --name checkout-59c64c85cf-22hrb | select relation target_kind target_name evidence_class asserted
RELATION           TARGET_KIND     TARGET_NAME         EVIDENCE_CLASS   ASSERTED
owned-by           ReplicaSet      checkout-59c64c...  owner-reference  true
controlled-by      ReplicaSet      checkout-59c64c...  owner-reference  true
scheduled-on       Node            ono-demo-contro...  native-field     true
runs-as            ServiceAccount  checkout-sa         native-field     true
references-config  ConfigMap       kube-root-ca.crt    native-field     true
selected-by        Service         checkout            selector         false
```

Every edge names how it is known: `owner-reference` and `native-field` are stated by the API
server, `selector` is a label selector the provider evaluated, `convention` is a naming or
labelling convention. `evidence_path` names the field it was read from. `asserted: false` marks
an edge the provider derived. `--relation selects` narrows to one word.

These are the same edges `near` and `follow` walk; `get k8s-relation` is the tabular view.

### State and history

| Question | Command |
|---|---|
| What do the controllers say about it? | `get k8s-condition --kind Deployment --name checkout` — one record per condition, with the generation it was written about |
| What did the cluster report recently? | `get k8s-event --kind Deployment --name checkout` — Events are kept for minutes; an empty search says so explicitly |
| What is known to have happened to it? | `get k8s-timeline --kind Pod --name …` — with the clock behind every time and the periods nobody observed |
| Why could it be in this state? | `get k8s-why --kind Pod --name … --depth 2` — correlations, orderings and dependency paths, up to 3 hops. It never names a cause, and says `insufficient evidence` when that is the truth |
| What machine, image or load balancer is behind it? | `get k8s-evidence --kind Node --name …` (also `Pod`, `Service`, `Ingress`, `PersistentVolume`) — provider IDs, addresses, image digests, as evidence for other tools |

### Logs

```text
local://~ > get k8s-log --namespace kube-system --name coredns-559f6c778d-b5tv9 --tail_lines 2 | take 2 | select line text
LINE  TEXT
   1  CoreDNS-1.14.6
   2  linux/amd64, go1.26.5, 424d125
```

`--name` is the Pod. `--container` picks one where the Pod has several, `--previous` reads the
last terminated run, `--since_seconds`, `--tail_lines` and `--limit_bytes` bound the read, and
`--follow` streams new lines until you press Ctrl-C. Each line carries `bounds`, a list of what
limited the read (rotation, a tail, a byte limit).

A log is a live stream. At a terminal it just prints; in a pipeline or script, end it with
`take N` or `to json`, or Ono stops with `stream.unbounded_operation`.

### Watching changes

```text
local://~ > get k8s-change --namespace ono-alpha --kind Pod
```

lists the collection, then shows each change as it happens, until you press Ctrl-C. A broken
watch produces a **gap record** (`gap_reason`, e.g. `watch_expired_410`), and everything after it
carries `continuous: false`. In a script, bound it: `--max_changes 10 | to json`.

---

## 7. Change something

Reading is the default. Writing takes two deliberate steps.

**First, allow it — once:**

```text
local://~ > set permission kubernetes --profile operate
Kubernetes will be allowed to change Kubernetes resources.
Individual mutate/destructive commands keep their own confirmations and dry-run rules.
Allow changes? [y/N/details] y
```

Until then every write fails with `permission.denied` naming `cluster-mutation`.
`set permission kubernetes cluster-mutation --decision deny` takes it back.

**Second, say that you mean it — every time.** Both write commands default to a **server dry
run**: the API server runs admission and validation and stores nothing. `--dry_run false` makes
the change real.

### `set k8s-resource`

One curated action per command:

```text
set k8s-resource --kind Deployment --name api --replicas 3                         # scale
set k8s-resource --kind Deployment --name api --image web=registry.example/web:1.4 # set an image
set k8s-resource --kind Deployment --name api --restart_rollout true               # rollout restart
set k8s-resource --kind Node --name node-7 --schedulable false                     # cordon
set k8s-resource --kind Deployment --name api --label tier=edge                    # label (tier= removes)
set k8s-resource --kind Deployment --name api --annotation owner=team-a            # annotate
```

`--set '{"/spec/minReadySeconds": 10}'` and `--unset <pointer>` change a raw field by JSON
pointer — the expert path, for anything the curated actions do not cover.

What comes back is a record describing the change:

```text
local://~ > set k8s-resource --namespace ono-alpha --kind Deployment --name scaler --replicas 2
name              scaler
action            scale
changes           [/spec/replicas: 1 -> 2]
acceptance        conflict
dry_run           true
conflict_fields   [.spec.replicas]
conflict_managers [curl]
statement         apply conflict: .spec.replicas is owned by curl. …
```

The fields that matter:

| Field | Values |
|---|---|
| `acceptance` | `dry run`, `persisted`, `conflict`, `precondition failed`, `refused` |
| `verdict` | after a real write, Ono watches the controller for up to 60 s: `confirmed`, `refuted`, `pending`, `inconclusive` |
| `changes` | the fields and their before → after |

A **conflict** means another tool (here `curl`, often Helm, Argo CD or `kubectl`) owns that
field. Ono will not silently take it over. If you mean to, give the reason:

```text
set k8s-resource --kind Deployment --name checkout --replicas 2 --dry_run false --force_because 'hotfix, ticket OPS-123'
```

### `remove k8s-resource`

```text
remove k8s-resource --kind ConfigMap --name stale                   # dry run
remove k8s-resource --kind ConfigMap --name stale --dry_run false   # delete
```

`--propagation Foreground|Background|Orphan` decides what happens to dependents (default
`Background`). Deletion is marked `destructive`, and Ono's own confirmation applies on top.

### Plan first

`get k8s-plan` describes a change without touching the cluster — what it would change, what
it depends on, whether it can be undone:

```text
local://~ > get k8s-plan --namespace ono-alpha --kind Deployment --name checkout --set '{"/spec/replicas": 3}' | select changes reversibility
CHANGES                   REVERSIBILITY
[/spec/replicas: 2 -> 3]  configuration reapplicable
```

Quote the `--set` record in single quotes, as above.

It takes `--set`, `--unset` and `--action delete`; the curated flags exist only on
`set k8s-resource`.

---

## 8. Cloud clusters and login helpers

Managed clusters usually authenticate through a **login helper**: the kubeconfig's user entry
has an `exec:` block that runs a program (`aws`, `gke-gcloud-auth-plugin`, `kubelogin`) which
prints a short-lived token. The cloud CLIs write that for you:

```bash
aws eks update-kubeconfig --region eu-central-1 --name prod --profile prod     # EKS
gcloud container clusters get-credentials prod --region europe-west3           # GKE
az aks get-credentials --resource-group rg-prod --name prod                    # AKS
kubelogin convert-kubeconfig -l azurecli                                       # AKS with Entra ID
```

Running a program is a separate permission, asked at the moment it is first needed, about that
exact program:

```text
local://~ > get k8s-cluster --context arn:aws:eks:eu-central-1:123456789012:cluster/prod
Kubernetes needs to run an external program to authenticate to the selected context:
  /usr/local/bin/aws
Allow this helper? [o] once  [s] this session  [a] always for this program  [n] deny  [d] details
```

`a` remembers it for that program only. A script cannot be asked; it gets `permission.required`
with the command that allows it. You can decide ahead of time:

```text
local://~ > set permission kubernetes credential-helper --decision allow --scope programs=/usr/local/bin/aws
```

**The helper runs with the environment your kubeconfig declares, and inherits nothing from your
shell.** A profile, region or config path the helper needs must be in the `exec.env` list of the
kubeconfig. `aws eks update-kubeconfig --profile …` writes `AWS_PROFILE` there; for other
helpers, add it by hand:

```yaml
users:
- name: prod
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1beta1
      command: aws
      args: [eks, get-token, --cluster-name, prod, --region, eu-central-1]
      env:
      - name: AWS_PROFILE
        value: prod
```

A helper that insists on a terminal (`interactiveMode: Always`) is refused. Log in with the
cloud CLI first, so that the helper can answer from its cache. Tokens are cached in memory and
refreshed shortly before they expire; on a `401` the helper is run once more before Ono reports
`provider.authentication_failed`.

---

## 9. A playground cluster in two minutes

You need Docker and [kind](https://kind.sigs.k8s.io/).

**Plain kind** — an empty cluster, ready for Ono at once, since kind writes and selects its
context in `~/.kube/config`:

```bash
kind create cluster --name play
ono
```

```text
local://~ > get k8s-cluster | select name reachable server_version
local://~ > get k8s-pod --all_namespaces | select name namespace phase
local://~ > get k8s-cluster | enter
```

`kind delete cluster --name play` removes it and its context.

**The provider's demo cluster** — the one every output on this page comes from, with two
namespaces, Deployments, Services, CRDs, storage and a restricted identity:

```bash
git clone https://github.com/godspeed-you/ono-sendai-kubernetes
cd ono-sendai-kubernetes
scripts/cluster.sh up --name ono-demo               # prints the path of the kubeconfig it wrote
cp target/kind/ono-demo.kubeconfig ~/.kube/ono-demo.yaml
```

```text
local://~ > get k8s-cluster --kubeconfig ~/.kube/ono-demo.yaml --context ono-admin
local://~ > get k8s-pod --context ono-restricted --namespace ono-beta     # meets a real denial
```

It has two contexts: `ono-admin` (cluster admin) and `ono-restricted` (a ServiceAccount that may
read `ono-alpha` only, token valid for two hours). Both default to the namespace `ono-alpha`.
`scripts/cluster.sh down --name ono-demo` removes it. `scripts/demo.sh --keep` builds the
same cluster and runs a narrated tour through everything above; it expects an `ono` built from
a sibling `ono-sendai` checkout, or `ONO_BINARY=/path/to/ono`.

---

## 10. Troubleshooting

| You see | Meaning | Do this |
|---|---|---|
| `the kubeconfig defines no context `x`` | typo, or the context lives in another file | the message lists the contexts that exist; add `--kubeconfig` for another file |
| `… elects no current-context to fall back to` | the kubeconfig has no `current-context` | pass `--context`; the message lists them |
| `no kubeconfig was read; `…` does not exist` | no `~/.kube/config` | create one ([section 2](#getting-a-kubeconfig-in-the-first-place)) or pass `--kubeconfig` |
| `… is outside the granted scope` | kubeconfig or certificate file outside `~/.kube` | copy it into `~/.kube/`, or [widen the permission](#a-kubeconfig-outside-kube) with the full list |
| every command without `--kubeconfig` suddenly fails | `--scope paths=` replaced the default list | set it again, including `~/.kube/config,~/.kube/*.yaml` |
| `reachable false` in `get k8s-cluster` | the API server does not answer | look at `unknowns` and `probes`; check VPN, firewall, the `server:` address |
| `cannot open a TLS session` / `TLS handshake failed` | the server's certificate is not trusted | put the cluster's CA into the kubeconfig as `certificate-authority-data` |
| `E0401 … list denied` / `read denied` | RBAC: your identity may not do that | check `effective_identity`; ask for a Role, or use another context |
| everything is empty or denied although the kubeconfig has credentials | the user entry uses `tokenFile`, `auth-provider` or `username`/`password`, which connect anonymously | inline the token, or use `kubectl proxy` with `--host 127.0.0.1` |
| `credential plugin … running a login helper is denied` | you answered `n` at the helper prompt | `set permission kubernetes credential-helper --decision allow --scope programs=<path>` |
| `permission.required` in a script | a helper needs a decision and there is nobody to ask | allow it ahead of time (same command) |
| `E0405 provider.authentication_failed` | the credential was refused twice | log in again with the cloud CLI; check the helper's `env` |
| `permission.denied` naming `cluster-mutation` | writing is off | `set permission kubernetes --profile operate` |
| `acceptance: conflict` | another field manager owns that field | leave it, or `--force_because '<reason>'` |
| `E0801 stream.unbounded_operation` | a live stream (`k8s-log`, `k8s-change`) in a pipeline or script | add `take N`, `--max_changes N`, or `to json` |
| `E1001 spatial.not_found` after `enter <name>` | Kubernetes places are entered by pipe or `follow` | `get … \| enter`, or `follow <relation> <name>` |
| `E1005 spatial.no_parent` | `up` from the cluster | `home` or `back` |
| `a log is read from one Pod, and the query named no namespace` | the context has no default namespace | add `--namespace` |

---

## 11. Limits and rough edges

**Not built, by design or waiting on Ono core:**

- **No shell inside a container.** `exec`, `attach` and `port-forward` need a terminal-ownership
  contract that core has specified and not built. `get k8s-cluster` lists them as
  `not supported by provider`. For now, use `kubectl exec -it … -- sh` from Ono like any other
  program.
- `trace` and `diff` reach no Kubernetes noun. Walk the graph with `near`, `follow`,
  `get k8s-relation` and `get k8s-why`.
- No Helm, no GitOps, no metrics. The provider reads and makes bounded changes to objects.
- The provider has been exercised against `kind` at v1.35.8, v1.36.4 and v1.37.0. It has not yet
  been run against a production cluster.

**Rough edges seen while writing this page** (provider v0.2.3, Ono after v0.5.0):

- **Pins do not work on Kubernetes places.** `pin` accepts one, but `jump @name` answers
  `spatial.unsupported … names the type KubernetesNamespace, which the geography does not have`,
  `unpin` fails the same way, and while the pin exists `find place` fails too. If that has
  happened to you, delete the entry from `~/.local/state/ono/pins.json`.
  ([ono-sendai#129](https://github.com/godspeed-you/ono-sendai/issues/129))
- `find place --type KubernetesPod`, `find place --role workload` and `jump` do not know
  Kubernetes places. Enter them by pipe.
  ([ono-sendai#129](https://github.com/godspeed-you/ono-sendai/issues/129))
- A place does not scope `get`; see [section 5](#a-place-is-a-view-and-get-stays-explicit).
  ([ono-sendai-kubernetes#1](https://github.com/godspeed-you/ono-sendai-kubernetes/issues/1))
- Exits and `near` show full relation ids such as
  `io.github.godspeed-you.kubernetes.pod_to_node`; the Kubernetes words (`scheduled-on`) appear in
  `get k8s-relation`.
- A `fn` whose body runs a `get k8s-…` fails with `resolve.command_not_found`. An `alias` works.
  ([ono-sendai#130](https://github.com/godspeed-you/ono-sendai/issues/130))
- After `set permission kubernetes kubeconfig-read --scope …`, `get permission` still shows the
  default paths in its `SCOPE` column.
  ([ono-sendai#128](https://github.com/godspeed-you/ono-sendai/issues/128))
- A bare `get` of a Kubernetes noun prints every field, one block per object. `select` gives you
  a table.

The provider's own list of what is and is not built is
[`docs/coverage.md`](https://github.com/godspeed-you/ono-sendai-kubernetes/blob/main/docs/coverage.md).

---

Next: [Kubernetes Reference](Kubernetes-Reference). Or back to [Plugins (KUANG/11)](Plugins-KUANG-11).
