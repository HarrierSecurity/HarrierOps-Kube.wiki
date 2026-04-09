# `service-accounts`

`service-accounts` is the workload-to-identity triage command in Harrier Ops Kube.

Use it when you need to see which service-account paths matter because of the workloads attached to
them, not just because the identities exist.

## What This Command Answers

- Which workloads use which service accounts?
- Which service accounts look stronger than expected?
- Does the account have visible token posture or secret-path clues?
- Which identity path deserves follow-up first?

## Run It

```bash
harrierops-kube service-accounts --output table
```

If you want a saved structured artifact:

```bash
harrierops-kube service-accounts --output json --outdir ./harrierops-kube-demo
```

## Example Table Output

| priority | service account | workloads | power | token posture |
| --- | --- | --- | --- | --- |
| `high` | `default/fox-admin` | `default/fox-admin` | `has cluster-wide admin-like access` | `token auto-mount is visible on 1 attached workload; legacy token secret is visible` |
| `medium` | `storefront/web` | `storefront/web-5d4f6` | `can change workloads` | `visible workloads disable token auto-mount` |
| `low` | `default/default` | `0 visible workloads` | `no strong power signal` | `service account allows token auto-mount; legacy token secret is visible` |

## When To Use It

- after `workloads` raises a meaningful workload
- when the question is which identity path sits under an exposed or risky workload
- before dropping into raw binding detail in `rbac`

## What To Look For

- service accounts reused by exposed or risky workloads
- service accounts with concrete power summaries
- token posture clues such as auto-mount visibility or legacy token secrets
- identity paths that combine workload consequence with stronger-than-expected access

## Why It Matters

Kubernetes identity usually matters most when it is attached to something already running.

A service account only becomes operationally important when you can see what workload uses it, how
broadly it is reused, and whether it carries enough power to change the next move.
`service-accounts` brings that together on one screen.

## What Should Stand Out First

- service accounts attached to exposed workloads
- service accounts attached to privileged or host-touching workloads
- concrete power summaries such as workload change or cluster-wide admin-like access
- visible token paths that keep the identity path close to direct use

## If You See..., Go Next To...

- If you see a strong or unusual power summary, go next to [RBAC](RBAC) because the next question
  is which binding evidence supports it.
- If you see an exposed workload behind the account, go next to [Workloads](Workloads) because the
  next question is how risky that execution context really is.
- If the row may describe the current foothold or a likely follow-on identity, go next to
  [Permissions](Permissions) because the next question is what that path means in practice.

## What To Do Next

- Start with the service accounts that combine workload consequence and meaningful power.
- Use `rbac` to confirm the access story behind the row.
- Use `workloads` or `secrets` next when the identity path is tightly linked to a workload or a
  token-bearing trust path.

## Boundary

`service-accounts` is workload-linked identity triage.

It is not a raw RBAC dump, a secret-dumping command, or a replacement for full workload analysis.
