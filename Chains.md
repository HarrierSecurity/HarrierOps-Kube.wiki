# `chains`

`chains` is the grouped path command in HarrierOps Kube.

Use it when a single command row is no longer enough and you want the shortest honest Kubernetes
path story from the foothold you already have.
This is where HarrierOps Kube stops leaving you with five separate tables and starts giving you a
ranked family of joined paths worth chasing next.

## What This Command Gives You

- a ranked family overview instead of scattered clues across separate command pages
- the current claim boundary before you trust a chained conclusion
- the backing commands that feed each family
- the fastest answer to which family is worth opening next

## Run It

```bash
harrierops-kube chains --output table
```

If you want a saved structured artifact:

```bash
harrierops-kube chains --output json --outdir ./harrierops-kube-demo
```

## Example Table Output

| family | state | summary | backing commands |
| --- | --- | --- | --- |
| `workload-identity-pivot` | `implemented` | `Follow the shortest visible workload-to-identity pivot toward stronger service-account-backed Kubernetes control.` | `workloads`, `service-accounts`, `permissions`, `privesc`, `secrets` |

## When To Use It

- when `workloads`, `service-accounts`, `permissions`, `secrets`, or `privesc` already hint at a
  path but the joined story matters more than any one row
- when the next question is not "what object exists" but "what path should I pressure next"
- when you want HarrierOps Kube to narrow the next review lane instead of manually correlating
  five command outputs
- when you want the allowed claim boundary up front instead of hidden in release notes or help text

## What To Look For

- the family that already looks like the clearest next path from the current foothold
- the allowed-claim boundary, because that tells you how hard you can trust the row
- the backing commands, because those tell you where to verify the path if it matters
- the family gap language, because that is where HarrierOps Kube tells you what it still refuses
  to pretend is proven

## Why It Matters

Good chained output is only useful if it shortens the next decision without lying about proof.

`chains` matters because it tells you which bounded story HarrierOps Kube can support from current
scope right now, what evidence feeds it, and where the command stops short on purpose.

That is the operator value here.
You should not have to read `workloads`, `service-accounts`, `permissions`, `secrets`, and
`privesc` separately just to decide which workload-linked path deserves the next fifteen minutes.
`chains` is supposed to turn that into a smaller ranked queue without pretending the queue is
already exploitation proof.

## What Should Stand Out First

- implemented families before planned ones
- the rows or families that already read like a real next move
- claim boundaries that keep a strong-looking path from being oversold
- next-review guidance that is obvious on first read

The page should feel like a path queue, not a feature index.
The strongest family should rise first because it already looks more consequential, more direct, or
more worth validating than the surrounding surfaces.

## Current Runnable Family

- [workload-identity-pivot](Workload-Identity-Pivot)

## If You See..., Go Next To...

- If you see a workload-linked family rise first, go next to
  [workload-identity-pivot](Workload-Identity-Pivot) because that is the current live joined path
  surface.
- If the family boundary sounds stronger than the underlying command evidence you remember, go next
  to [workloads](Workloads), [service-accounts](Service-Accounts), or [permissions](Permissions)
  because those are the shortest places to confirm the weak edge.
- If the family is interesting but still bounded by blocked visibility, go next to the flat command
  named in the family backing list instead of guessing harder from the grouped output alone.

## What To Do Next

- Start with the family overview first.
- Open the family that already looks like the clearest next path from current scope.
- Treat the family contract as part of the output, not as side documentation.
- Use the grouped view to choose the next flat command, then prove or reject the path there.

## Boundary

`chains` is a grouped path surface.

It is not permission to overclaim successful action, secret use, token use, or stronger control
that the backing evidence does not yet prove.
