# Command Guides

These pages turn HarrierOps Kube command intent into operator-facing guidance.

They are written to answer four practical questions quickly:

- what the command is for
- when to run it
- what to look for in the output
- what to do next if the command finds something important

## Core Command Guides

- [inventory](Inventory)

## Identity Command Guides

- [whoami](Whoami)
- [rbac](RBAC)
- [service-accounts](Service-Accounts)
- [permissions](Permissions)
- [privesc](Privesc)

## Orchestration Command Guides

- [chains](Chains)
- [workload-identity-pivot](Workload-Identity-Pivot)

## Workload Command Guides

- [workloads](Workloads)

## Exposure Command Guides

- [exposure](Exposure)

## Secrets Command Guides

- [secrets](Secrets)

## Investigations

- [Post-Exposure Kubernetes Triage](Post-Exposure-Kubernetes-Triage)

## Later Depth Surfaces

- `images`

## Recommended Reading Order

Start with:

1. [whoami](Whoami)
2. [inventory](Inventory)

Then pivot based on what you learn:

- use [chains](Chains) when the next useful answer depends on a bounded joined path instead of one
  command at a time
- use [exposure](Exposure) when outside-facing paths are already visible
- use [workloads](Workloads) when the important question is which running thing changes the story
  first
- use [service-accounts](Service-Accounts) when workload-linked identity paths look more important
  than raw grants
- use [rbac](RBAC) when you need the exact assignment evidence behind a capability or identity story
- use [permissions](Permissions) when the real question is what the current session can do now
- use [secrets](Secrets) when trust material or dependency paths matter more than general workload
  posture
- use [privesc](Privesc) when you need the shortest honest answer to which path could broaden power
  next

## Practical Pattern

For a fast first pass:

```bash
harrierops-kube whoami --output table
harrierops-kube inventory --output table
harrierops-kube exposure --output table
harrierops-kube workloads --output table
```

For an identity and access follow-up:

```bash
harrierops-kube service-accounts --output table
harrierops-kube rbac --output table
harrierops-kube permissions --output table
harrierops-kube privesc --output table
harrierops-kube chains workload-identity-pivot --output table
```

For a secret-path follow-up:

```bash
harrierops-kube secrets --output table
```
