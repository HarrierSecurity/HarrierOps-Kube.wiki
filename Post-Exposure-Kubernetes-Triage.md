# Post-Exposure Kubernetes Triage

Harrier Ops Kube is most useful in the part of Kubernetes response that matters right after initial
exposure:
figuring out what the foothold actually is, which paths look reachable, which workloads matter, and
how far trust could spread next.

Use this workflow when the reader arrived worried about a compromised workstation, a stolen
`kubeconfig`, a reused token, a suspicious pod shell, or a cluster that may already have been
touched by someone else.

The goal is not to run every command at random.
The goal is to confirm the foothold, identify exposed or high-consequence workloads, and then move
through identity, secrets, and escalation questions in a practical order.

## What This Workflow Is For

Use this workflow when you need to answer questions like:

- what cluster and identity am I really looking at
- does this foothold look broad, narrow, or partially blocked
- which outside-facing paths or risky workloads deserve attention first
- where do service-account, secret, and escalation paths actually start to matter

## Collect One Artifact Set First

Write the main passes into one directory so the output stays together.
If you want saved artifacts, add `--outdir ./harrierops-kube-ir` or point `--outdir` at any
directory you prefer.

```bash
harrierops-kube whoami --output table
harrierops-kube inventory --output table
harrierops-kube exposure --output table
harrierops-kube workloads --output table
harrierops-kube service-accounts --output table
harrierops-kube rbac --output table
harrierops-kube permissions --output table
harrierops-kube secrets --output table
harrierops-kube privesc --output table
```

## Work The Triage In This Order

## 1. Confirm The Foothold

Start with [Whoami](Whoami).

Focus on:

- cluster, API server, context, and namespace
- identity confidence
- auth material and execution origin
- whether the session already looks broader or narrower than expected

If the starting point is wrong, the rest of the output can still be technically correct while
telling the wrong story.

## 2. Check Cluster Shape And The Edge

Move into [Inventory](Inventory) and [Exposure](Exposure).

Focus on:

- whether the visible slice looks broad or partial
- whether exposed paths are already visible
- whether management-facing or workload-facing edges stand out
- which next command the routing output already points to

This is the fastest way to separate a quiet namespace view from a cluster that already has a real
outside-facing story.

## 3. Identify The Running Things That Matter

Open [Workloads](Workloads).

Focus on:

- exposed workloads
- workloads with strong service-account linkage
- privileged or host-touching workloads
- workloads that look central enough to change the next move

This is where cluster shape becomes workload consequence.

## 4. Follow Identity And Grant Paths

Move into:

- [Service Accounts](Service-Accounts)
- [RBAC](RBAC)
- [Permissions](Permissions)

Use this phase to answer:

- which workload-linked identities matter first
- which bindings actually support that story
- what the current session can do now, if anything is directly visible

Treat `rbac` and `permissions` as a pair:

- `rbac` grounds the assignment evidence
- `permissions` tells you whether the current foothold already has a practical action path

## 5. Pull In Secret And Escalation Follow-Up

Finish with:

- [Secrets](Secrets)
- [Privesc](Privesc)

Focus on:

- service-account tokens and registry credentials
- trust material tied to exposed or risky workloads
- short, credible paths that could broaden control
- posture-only leads that are worth keeping visible without overselling them

## Why Harrier Ops Kube Matters Here

Post-exposure Kubernetes work usually stalls in one of two places:

- the operator never really confirms what foothold they are using
- the operator sees too many objects and not enough prioritization

Harrier Ops Kube is useful because it keeps the first questions practical:

- what is this foothold
- what looks reachable
- which workload matters first
- which identity, secret, or escalation path changes the next move
