# Kubernetes Reference

The lookup page for the Kubernetes provider. The guided tour is [Kubernetes](Kubernetes).
Everything here comes from the package's own declarations — `help get k8s-pod` and
`help set k8s-resource` print the same option lists from the same source.

Provider v0.2.3. Package id `io.github.godspeed-you.kubernetes`, short name `kubernetes`.

---

## Targets

The package contributes 47 nouns, all read with `get`, and two commands that write.

### Curated kinds

Each reads one Kubernetes kind and takes the [common options](#common-options).

| Noun | Kind | Scope |
|---|---|---|
| `k8s-namespace` | Namespace | cluster |
| `k8s-node` | Node | cluster |
| `k8s-pod` | Pod | namespace |
| `k8s-deployment` | Deployment | namespace |
| `k8s-replicaset` | ReplicaSet | namespace |
| `k8s-statefulset` | StatefulSet | namespace |
| `k8s-daemonset` | DaemonSet | namespace |
| `k8s-job` | Job | namespace |
| `k8s-cronjob` | CronJob | namespace |
| `k8s-service` | Service | namespace |
| `k8s-endpointslice` | EndpointSlice | namespace |
| `k8s-ingress` | Ingress | namespace |
| `k8s-configmap` | ConfigMap | namespace |
| `k8s-secret` | Secret — key names and consumers, never values | namespace |
| `k8s-serviceaccount` | ServiceAccount | namespace |
| `k8s-persistentvolumeclaim` | PersistentVolumeClaim | namespace |
| `k8s-persistentvolume` | PersistentVolume | cluster |
| `k8s-storageclass` | StorageClass | cluster |
| `k8s-networkpolicy` | NetworkPolicy | namespace |
| `k8s-horizontalpodautoscaler` | HorizontalPodAutoscaler | namespace |
| `k8s-poddisruptionbudget` | PodDisruptionBudget | namespace |
| `k8s-resourcequota` | ResourceQuota | namespace |
| `k8s-limitrange` | LimitRange | namespace |
| `k8s-role` | Role | namespace |
| `k8s-clusterrole` | ClusterRole | cluster |
| `k8s-rolebinding` | RoleBinding | namespace |
| `k8s-clusterrolebinding` | ClusterRoleBinding | cluster |
| `k8s-lease` | Lease | namespace |
| `k8s-priorityclass` | PriorityClass | cluster |
| `k8s-runtimeclass` | RuntimeClass | cluster |
| `k8s-csidriver` | CSIDriver | cluster |
| `k8s-csinode` | CSINode | cluster |
| `k8s-volumeattachment` | VolumeAttachment | cluster |
| `k8s-mutatingwebhookconfiguration` | MutatingWebhookConfiguration | cluster |
| `k8s-validatingwebhookconfiguration` | ValidatingWebhookConfiguration | cluster |
| `k8s-validatingadmissionpolicy` | ValidatingAdmissionPolicy | cluster |

The scope column is what Kubernetes serves; the provider learns it from discovery on every
cluster. `--namespace` is accepted on cluster-scoped kinds and has no effect there.

### Questions about objects

| Noun | Answers | Options beyond the connection options |
|---|---|---|
| `k8s-cluster` | which cluster, reachable, who you are to it; answers when the cluster is down | — (only `context`, `kubeconfig`, `host`, `port`) |
| `k8s-resource` | any kind the server serves, CRDs included | `kind`, `group`, `version`, `resource`, `name`, `selector`, `field_selector`, scope and budget options |
| `k8s-relation` | the edges of one object, with evidence | `kind`, `group`, `version`, `resource`, `name`, `relation`, scope and budget options |
| `k8s-condition` | the conditions controllers wrote on one object | object options |
| `k8s-event` | the Events about one object | object options |
| `k8s-timeline` | what is known to have happened to one object | object options |
| `k8s-why` | what may be said about an object's state | object options, `depth` (1–3, default 1), `within_ms` |
| `k8s-evidence` | cross-system identity facts | `kind` (`Node` default, `Pod`, `Service`, `Ingress`, `PersistentVolume`), `name`, `namespace` |
| `k8s-log` | one container's log, as lines | `name` (the Pod), `container`, `previous`, `timestamps`, `tail_lines`, `since_seconds`, `limit_bytes`, `follow` |
| `k8s-change` | a live watch of a collection, gaps included | `kind`, `group`, `version`, `resource`, `max_changes`, `reacquire` (default true), `stale_after_ms` (default 30000) |
| `k8s-plan` | what a change would do, without doing it | object options, `action` (`apply`/`delete`), `set`, `unset`, `propagation` |

*Object options* are `kind`, `group`, `version`, `resource`, `name` plus the connection and scope
options. `k8s-log` and `k8s-change` are live streams: in a pipeline or script bound them with
`take`, `--max_changes` or `to json`.

---

## Common options

| Option | Type | Default | Meaning |
|---|---|---|---|
| `--context` | string | the kubeconfig's `current-context` | which context: server, credential, default namespace |
| `--kubeconfig` | string | `~/.kube/config` | one path, or a colon-separated list merged in order. `$KUBECONFIG` is not read unless you pass it here |
| `--host` | string | — | an API server address to connect to directly, with no kubeconfig; plain HTTP/1.1, anonymous, meant for `kubectl proxy` |
| `--port` | int | 8001 with `--host` | the port for `--host` |
| `--namespace` | string | the context's namespace | one namespace |
| `--all_namespaces` | bool | false | every namespace you may see |
| `--name` | string | — | one object, read at its own endpoint |
| `--selector` | string | — | label selector, sent to the API server verbatim: `app=api,tier!=cache`, `env in (staging, prod)` |
| `--field_selector` | string | — | field selector, e.g. `status.phase=Running`; one the server cannot index is refused by name |
| `--max_pages` | int | unlimited | stop a listing after N pages of 500; the answer says more exists |
| `--max_requests` | int | 64 | requests one query may send |
| `--max_scopes` | int | 32 | namespaces and API group-versions one query may touch |
| `--budget_ms` | int | 10000 | how long one query may take |

When a query names neither `--context` nor `--host`, Ono reuses the connection options of the
last query in the same session that named one, then falls back to the kubeconfig's
`current-context`.

---

## Commands that write

Both need the `cluster-mutation` permission (`set permission kubernetes --profile operate`), and
both are a server dry run unless `--dry_run false` is given.

### `set k8s-resource` — risk `mutate`

| Option | Meaning |
|---|---|
| `--context`, `--kubeconfig`, `--host`, `--port`, `--namespace` | which cluster and namespace |
| `--kind`, `--group`, `--version`, `--resource`, `--name` | which object; `--name` is required |
| `--dry_run` | default `true` |
| `--replicas <n>` | scale |
| `--image <container>=<image>` | set an image; repeatable |
| `--restart_rollout true` | restart the rollout; nothing is deleted |
| `--schedulable false\|true` | cordon or uncordon a Node |
| `--label <k>=<v>` | set a label, `<k>=` removes it; repeatable |
| `--annotation <k>=<v>` | set an annotation, `<k>=` removes it; repeatable |
| `--set '{"<pointer>": <value>}'` | low-level: set fields by JSON pointer |
| `--unset <pointer>` | low-level: give up a field; repeatable |
| `--field_manager` | default `ono-sendai` |
| `--force_because '<reason>'` | take ownership from a conflicting field manager, with a reason |

Exactly one action per command: `--replicas` and `--image` together are refused.

### `remove k8s-resource` — risk `destructive`

| Option | Meaning |
|---|---|
| connection and object options | as above; `--name` is required |
| `--dry_run` | default `true` |
| `--propagation` | `Foreground`, `Background` (default) or `Orphan` |

### The result record (`mutation/1`)

| Field | Values |
|---|---|
| `action` | `scale`, `set-image`, `restart-rollout`, `cordon`, `uncordon`, `label`, `annotate` for the curated flags; `apply` for `--set`/`--unset`; `delete` |
| `changes` | `[<pointer>: <before> -> <after>]` |
| `acceptance` | `dry run`, `persisted`, `conflict`, `precondition failed`, `refused` |
| `stage` | `API accepted desired-state change`, or null |
| `verdict` | `confirmed`, `refuted`, `pending`, `inconclusive` — from a follow-up observation of up to 60 s |
| `conflict_fields`, `conflict_managers` | on a conflict: which fields, owned by whom |
| `statement` | one sentence summarising the outcome |

---

## Permissions

| Permission | Title | Default | Capability |
|---|---|---|---|
| `cluster-access` | Connect to Kubernetes clusters | allowed | `network.connect` |
| `kubeconfig-read` | Read Kubernetes configuration | allowed, paths `~/.kube/config`, `~/.kube/*.yaml` | `filesystem.read` |
| `credential-use` | Use Kubernetes credentials | allowed | `secret.use` |
| `spatial-relations` | Add Kubernetes relationships to Ono | automatic | `relation.write` |
| `plugin-state` | Keep plugin state and read the clock | automatic | `state.persist`, `clock.read` |
| `credential-helper` | Run an external login helper | asked at first use, per program | `process.exec` |
| `cluster-mutation` | Change Kubernetes resources | denied until `--profile operate` | `provider.mutate` |

```text
set permission kubernetes --profile operate                                     # allow writes
set permission kubernetes cluster-mutation --decision deny                      # take them back
set permission kubernetes credential-helper --decision allow --scope programs=/usr/local/bin/aws
set permission kubernetes kubeconfig-read --scope "paths=~/.kube/config,~/.kube/*.yaml,/srv/k8s/*.yaml"
set permission kubernetes spatial-relations --decision deny                     # no Kubernetes exits in look/near
```

`--scope` replaces the list it names. Decisions are stored in
`~/.config/ono/kuang/permissions.yaml` and `~/.config/ono/kuang/policy.yaml`.

---

## Kubeconfig support

| Kubeconfig field | Supported |
|---|---|
| `clusters[].cluster.server` | yes, `https://` and `http://`, with path prefix |
| `certificate-authority-data`, `certificate-authority` | yes; files need `kubeconfig-read` |
| `insecure-skip-tls-verify` | yes; wins over a CA |
| `users[].user.token` | yes |
| `client-certificate[-data]`, `client-key[-data]` | yes; files need `kubeconfig-read` |
| `exec` (`client.authentication.k8s.io/v1`, `v1beta1`) | yes, under `credential-helper`; environment only from `exec.env` |
| `contexts[].context.namespace` | yes |
| `tokenFile`, `auth-provider`, `username`/`password`, `proxy-url`, `tls-server-name`, `as` | ignored — the entry connects anonymously |

Files larger than 4 MiB are refused. Relative paths in a kubeconfig resolve against the directory
of the file that names them.

---

## Places

| Place | Prompt | Entered by |
|---|---|---|
| a cluster | `local/kubernetescluster/<context>` | `get k8s-cluster \| enter` |
| a namespace | `local/kubernetesnamespace/<name>` | `get k8s-namespace \| where name == "…" \| enter`, or `follow …namespace_to_cluster.inverse <name>` |
| any object | `local/kubernetes<kind>/<name>` | `get k8s-<kind> … \| take 1 \| enter`, or `follow <relation> <name>` |

Spatial types: `KubernetesCluster`, `KubernetesNamespace`, `KubernetesNode`, `KubernetesPod`,
`KubernetesDeployment`, `KubernetesReplicaSet`, `KubernetesService`, `KubernetesEndpointSlice`,
`KubernetesServiceAccount`, `KubernetesConfigMap`, `KubernetesSecret`,
`KubernetesPersistentVolumeClaim`, and so on for each kind.

`up` walks object → namespace → cluster. The cluster is the top; `up` from there is
`spatial.no_parent`.

### Relation ids

Exits and `follow` use `io.github.godspeed-you.kubernetes.<from>_to_<to>`, and `.inverse` for the
reverse direction.

| Relation | From → to |
|---|---|
| `pod_to_node` | Pod → the Node it is scheduled on |
| `pod_to_replicaset`, `pod_to_statefulset`, `pod_to_daemonset`, `pod_to_job` | Pod → its controller |
| `replicaset_to_deployment`, `job_to_cronjob` | controller → its controller |
| `pod_to_serviceaccount`, `pod_to_configmap`, `pod_to_secret`, `pod_to_persistentvolumeclaim` | Pod → what it runs as and mounts |
| `service_to_pod`, `service_to_endpointslice`, `endpointslice_to_pod`, `ingress_to_service` | the network path |
| `networkpolicy_to_pod` | policy → the Pods it governs |
| `<kind>_to_namespace` | namespaced object → its namespace |
| `namespace_to_cluster`, `node_to_cluster`, `persistentvolume_to_cluster`, `storageclass_to_cluster` | cluster-scoped object → the cluster |

### Object addresses

Relation records name objects with a URI of their own:

```text
k8s://<context>/ns/<namespace>/<type>/<name>     namespaced, e.g. k8s://prod/ns/shop/pod/api-7d9f
k8s://<context>/cluster/<type>/<name>            cluster-scoped, e.g. k8s://prod/cluster/node/worker-3
```

`<type>` is lower case and group-qualified outside the core group: `pod`, `replicaset.apps`,
`endpointslice.discovery.k8s.io`.

---

## Relationship words and evidence

`get k8s-relation` uses the Kubernetes words:

`owns`, `owned-by`, `controls`, `controlled-by`, `scheduled-on`, `runs-as`, `references-config`,
`selects`, `selected-by`, `represented-by`, `in-namespace`, `bound-to`, `binds`.

| `evidence_class` | Meaning |
|---|---|
| `owner-reference` | `metadata.ownerReferences`, stated by the API server |
| `native-field` | a field of the object names the other end; `evidence_path` says which |
| `selector` | a label selector the provider evaluated against labels |
| `convention` | a naming or labelling convention |

`asserted: true` marks an edge the cluster states; `false` marks one the provider derived.

---

## Errors

| Code | Name | Typical cause |
|---|---|---|
| `Ono-Sendai-E0401` | `provider.unavailable` | unknown context, unreadable kubeconfig, a denial or gap in the answer |
| `Ono-Sendai-E0402` | `provider.unsupported` | a feature the provider does not offer |
| `Ono-Sendai-E0404` | `provider.inconclusive` | e.g. a log read that returned no line |
| `Ono-Sendai-E0405` | `provider.authentication_failed` | the credential was refused, also after a fresh one |
| `Ono-Sendai-E0103` | `resolve.ambiguous` | `--kind` matches several groups; add `--group` |
| `Ono-Sendai-K11901` | `contribution.refused` | the API server's permission check refused a write |
| `Ono-Sendai-E0801` | `stream.unbounded_operation` | a live stream without `take`, `--max_changes` or `to json` |
| `permission.required` | — | a login helper needs a decision and nobody can be asked |
| `permission.denied` | — | a permission is denied, e.g. `cluster-mutation` |
| `Ono-Sendai-E1001`, `E1002`, `E1005` | `spatial.*` | see [Spatial Navigation](Spatial-Navigation#the-refusals-in-one-table) |

When an answer is incomplete, the records that arrived are delivered first, then the command
fails naming each gap with one of these words: `absent`, `not served`, `namespace absent`,
`read denied`, `list denied`, `disconnected`, `request failed`, `unavailable`, `not queried`.

---

## Limits and defaults

| Setting | Value |
|---|---|
| page size | 500 objects |
| requests per query | 64 (`--max_requests`) |
| scopes per query | 32 (`--max_scopes`) |
| time per query | 10 s (`--budget_ms`) |
| retries | 3, backoff 100 ms – 2 s |
| watch staleness | 30 s (`--stale_after_ms`) |
| write verification window | 60 s |
| credential refresh | 30 s before expiry, in memory only |
| kubeconfig size | 4 MiB |
| plugin memory | 256 MiB |
| concurrent invocations | 3 |

The provider keeps no files of its own: sessions, caches and credentials live as long as the
plugin process.

---

Back to [Kubernetes](Kubernetes).
