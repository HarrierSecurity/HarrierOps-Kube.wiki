# HarrierOps Kube Wiki

HarrierOps Kube is a Go CLI for operator-first Kubernetes recon.
This wiki is the guide layer: quick starts, command walkthroughs, output interpretation, and
practical triage order for people who need useful answers fast.

Repo docs remain the source of truth for versioned behavior and output contracts.

## Start Here

- [Getting Started](Getting-Started)
- [Understanding Output](Understanding-Output)
- [Command Guides](Command-Guides)
- [Chains](Chains)
- [Post-Exposure Kubernetes Triage](Post-Exposure-Kubernetes-Triage)

## Current Command Guide Coverage

- Core: [inventory](Inventory)
- Identity: [whoami](Whoami), [rbac](RBAC), [service-accounts](Service-Accounts),
  [permissions](Permissions), [privesc](Privesc)
- Orchestration: [chains](Chains), [workload-identity-pivot](Workload-Identity-Pivot)
- Workload: [workloads](Workloads)
- Exposure: [exposure](Exposure)
- Secrets: [secrets](Secrets)
- Later depth surface: `images`

If you are new to HarrierOps Kube, start with [Getting Started](Getting-Started), then read
[whoami](Whoami), [inventory](Inventory), and the command pages that match the cluster shape you
actually see.

## Current Runtime Note

The command surface in this wiki matches the current CLI, and the current live path uses
HarrierOps Kube's own Kubernetes API wrapper instead of shelling out to `kubectl`.
It still reuses the same `kubeconfig`, context, and namespace choices you would normally use with
`kubectl`, but collection now happens through the tool's internal live provider.

If you want to reproduce the example output in this wiki exactly from a local checkout, you can
still set `HARRIEROPS_KUBE_FIXTURE_DIR` and run against the repo fixtures instead of a live
cluster.

The operator command shape stays the same:

```bash
harrierops-kube whoami --output table
harrierops-kube inventory --output table
harrierops-kube exposure --output table
```

## Common First Runs

Ground the current session first:

```bash
harrierops-kube whoami --output table
```

Get a fast cluster-shape read:

```bash
harrierops-kube inventory --output table
```

Pivot into the visible edge and the joined workload story:

```bash
harrierops-kube exposure --output table
harrierops-kube workloads --output table
```

Then move into identity, access, and trust paths:

```bash
harrierops-kube service-accounts --output table
harrierops-kube rbac --output table
harrierops-kube permissions --output table
harrierops-kube secrets --output table
harrierops-kube privesc --output table
harrierops-kube chains workload-identity-pivot --output table
```

## What Lives Where

- Wiki: operator walkthroughs, reading order, practical interpretation, and next-step guidance
- Repo docs: output contracts, schemas, and versioned implementation detail
- CLI help: `harrierops-kube help` and `harrierops-kube <command> help`

## Investigation Workflows

- [Post-Exposure Kubernetes Triage](Post-Exposure-Kubernetes-Triage): a practical order for moving
  from foothold confirmation into exposed paths, workload consequence, identity, secrets, and
  escalation follow-up
