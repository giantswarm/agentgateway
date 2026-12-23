# Upgrading

## 2.8 to 2.9.0

`2.9.0` vendors upstream agentgateway v1.7.0 and runs the `2.7` line of the
Giant Swarm build (`controller.image.tag` and `proxy.image.tag`). The values
keep their shape: a `2.8` values file installs unchanged. The behaviour of the
gateway changes, as upstream's
[v1.7.0 release notes](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0)
describe under "Breaking changes".

### What you have to check

- A gateway that serves Substrate's egress or credential provider needs
  Substrate 2.0: the 2.7 line speaks only Substrate's v1 gRPC names
  (`substrate.ateapi.v1`, `substrate.credprovider.v1`). Move Substrate and
  this chart together.
- Prompt guards inspect tool outputs: the default `scope` now includes
  `ToolOutput`, and every guard except webhooks honours `scope`. Set `scope`
  on a guard that must not see tool results.
- Dynamic backends no longer reach loopback or link-local addresses.
- `llm.serviceTier` is one of `standard`, `flex`, `priority` or `reserved`.
  CEL expressions and dashboards that compare it with a provider's own value,
  such as `default`, need the new values.
- `AGENTGATEWAY_MESSAGES_PREFER_COMPLETIONS` is gone. An OpenAI-compatible
  server without `/v1/responses` needs a custom provider that advertises only
  Chat Completions.
- The CRDs gain fields and no field is removed. Apply them before the
  controller, as for every release (`crds/` or the `agentgateway-crds` chart).

### New in 2.9.0

- `rbac.create`: `false` leaves out the controller's ClusterRole and its
  binding.
- The controller reads ClusterTrustBundles for TLS validation; its role grants
  `get`, `list` and `watch` on them.
- `controller.extraInitContainers`.
- `monitoring.serviceMonitor` and `monitoring.proxy.podMonitor` take
  `scrapeNativeHistograms`, `scrapeClassicHistograms`, `relabelings` and
  `metricRelabelings`.

## 1.x to 2.0.0

`2.0.0` flattens the chart. The upstream controller chart used to be a subchart
under `charts/agentgateway`, so every consumer nested its values under
`agentgateway.*`. The upstream files now sit at the chart root, so upstream keys
move to the top level.

`1.x` is not end-of-life. It continues on the `release-1.x` branch, and CVE and
upstream bumps for the fleet ship from there.

### What you have to change

Drop the `agentgateway:` key and lift everything under it up one level:

```yaml
# 1.x
agentgateway:
  controller:
    replicaCount: 2
  monitoring:
    enabled: true

# 2.0.0
controller:
  replicaCount: 2
monitoring:
  enabled: true
```

`helm show values` of `2.0.0` lists the full set. The chart validates values
against `values.schema.json`, so a leftover `agentgateway:` key fails the
install with `Additional property agentgateway is not allowed` rather than being
ignored.

### What does not change

- Resource names, the pod selector and the namespace. No object is renamed, so
  the upgrade is in place and needs no delete.
- The rendered output for the same effective values, apart from three labels,
  none of them a selector label:
  - `helm.sh/chart` and `app.kubernetes.io/version` now carry this chart's own
    version instead of the upstream one.
  - `application.giantswarm.io/team` is new on every resource. The 1.x wrapper
    set it as a pod annotation only.
- CRD delivery. The `crds/` dir is still app-owned, still annotated
  `helm.sh/resource-policy: keep`, and consumers still apply the chart with
  Flux `crds: CreateReplace`.

### New in 2.0.0

- `agentgateway-crds`, the same CRDs as a chart of their own, published to the
  same catalog and cut from the same tag. It is for consumers that want Helm to
  own the CRD lifecycle. Install it *instead of* relying on the `crds/` dir;
  installing both makes two Helm releases own the same cluster-scoped objects.
