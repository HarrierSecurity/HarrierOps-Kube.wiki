# `permissions`

`permissions` is the current-foothold capability command in Harrier Ops Kube.

Use it when the real question is not just who is bound to what, but what this session can
realistically do next.

## What This Command Answers

- Can the current foothold read secrets?
- Can it create or change workloads?
- Can it exec into pods, impersonate identities, or change RBAC?
- Does current scope prove any practical action path at all?

## Run It

```bash
harrierops-kube permissions --output table
```

If you want a saved structured artifact:

```bash
harrierops-kube permissions --output json --outdir ./harrierops-kube-demo
```

## Example Table Output

| info |
| --- |
| `No visible current-session capability paths were confirmed from current scope.` |

## When To Use It

- after `whoami` when you need to know what the current session can actually do
- after `rbac` when you want the practical meaning instead of raw binding detail
- when a foothold looks interesting but you need to know whether action is already proven

## What To Look For

- concrete action summaries such as secret read, workload change, exec, impersonation, bind, or
  escalate rights
- whether the row is talking about the current session explicitly
- scope, confidence, and next-review hints
- empty-state language that tells you no current-session capability path was confirmed

## Why It Matters

This is where a foothold stops looking theoretical and starts looking operational.

If the current session can already read secrets, change workloads, or impersonate identities, that
changes what you do next immediately.
If no current-session capability path is confirmed, that matters too, because it keeps you from
overselling a weak foothold.

## What Should Stand Out First

- high-impact action summaries
- whether the subject is the current session
- cluster-wide scope before namespace-local scope
- blocked or empty-state wording that explains why the command stayed quiet

## If You See..., Go Next To...

- If you see broad current-session control, go next to [Privesc](Privesc) because the next
  question is how that power could broaden further.
- If you see service-account-shaped capability paths, go next to
  [Service Accounts](Service-Accounts) because the next question is which workloads sit behind them.
- If the capability summary is surprising or you want the exact evidence, go next to [RBAC](RBAC).

## What To Do Next

- Run `whoami` first if you are not sure the current identity is grounded correctly.
- Treat an empty result as `not confirmed from current scope`, not as proof the cluster is safe.
- Use `rbac`, `service-accounts`, or `privesc` based on whether the next question is evidence,
  workload linkage, or broader control expansion.

## Boundary

`permissions` is practical capability triage for the current foothold.

It is not a raw dump of every Kubernetes verb on every resource, and it should not claim
escalation paths that belong in `privesc`.
