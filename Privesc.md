# `privesc`

`privesc` is the escalation-triage command in Harrier Ops Kube.

Use it when you want the shortest honest answer to which visible path could broaden the current
foothold into more control.

## What This Command Answers

- Which path could realistically turn the current foothold into more power?
- Is the row an immediate identity-control path, an execution-control path, a workload-backed path,
  or only posture?
- What action connects the current foothold to the stronger outcome?
- Which path deserves immediate drill-down next?

## Run It

```bash
harrierops-kube privesc --output table
```

If you want a saved structured artifact:

```bash
harrierops-kube privesc --output json --outdir ./harrierops-kube-demo
```

## Example Table Output

| priority | class | foothold | action | outcome |
| --- | --- | --- | --- | --- |
| `low` | `posture-only` | `fox-operator (current foothold)` | `no current action is proven against default/fox-admin` | `stronger service-account path if control is gained -> has cluster-wide admin-like access` |
| `low` | `posture-only` | `fox-operator (current foothold)` | `no current action is proven against storefront/web-5d4f6` | `stronger execution path if workload control is gained -> can change workloads` |

## When To Use It

- after `permissions`, `service-accounts`, `workloads`, or `secrets` raises a path that may widen
  control
- when you need a short escalation queue instead of a long posture list
- when you want to know whether the current foothold already connects to something stronger

## What To Look For

- path class first: immediate, workload-backed, or posture-only
- the current foothold label
- the action that is or is not already proven
- the stronger outcome the row is pointing at

## Why It Matters

Not every privileged-looking object is a real next move.

`privesc` matters because it compresses the environment into the smaller set of paths that could
actually broaden control.
It should keep posture-only leads visible without pretending they are already ready paths.

## What Should Stand Out First

- immediate action paths if they exist
- rows where the current foothold is clearly connected to a stronger outcome
- posture-only rows that still point to a meaningful identity or workload path
- proof-boundary wording that explains what is missing

## If You See..., Go Next To...

- If you see an identity-control path, go next to [RBAC](RBAC) or [Permissions](Permissions)
  because the next question is which right makes it real.
- If you see an execution-control path, go next to [Workloads](Workloads) because the next
  question is what runtime consequence that control unlocks.
- If you see a workload-backed or secret-backed path, go next to
  [Service Accounts](Service-Accounts) or [Secrets](Secrets) depending on what the row is anchored
  to.

## What To Do Next

- Prioritize rows that connect the current foothold to a stronger outcome with the least missing
  proof.
- Keep posture-only rows in view, but do not treat them as direct escalation just because they look
  scary.
- Use `rbac`, `permissions`, `workloads`, or `secrets` based on which part of the path still needs
  evidence.

## Boundary

`privesc` is high-signal escalation triage.

It is not exploit proof, speculative multi-hop chaining, or a generic list of every dangerous
object in the cluster.
