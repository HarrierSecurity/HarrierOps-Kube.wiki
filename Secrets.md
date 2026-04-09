# `secrets`

`secrets` is the secret-path triage command in Harrier Ops Kube.

Use it when you need to know where trust material is visible, which secret stories matter first,
and what they are likely to unlock next without dumping values.

## What This Command Answers

- Where do secret-bearing trust paths exist?
- Is the row a service-account token, registry credential, stored secret, or another trust path?
- Which workload or identity path depends on it?
- Does the secret story look close to direct use or only like a weaker clue?

## Run It

```bash
harrierops-kube secrets --output table
```

If you want a saved structured artifact:

```bash
harrierops-kube secrets --output json --outdir ./harrierops-kube-demo
```

## Example Table Output

| priority | story | path | linkage | target |
| --- | --- | --- | --- | --- |
| `high` | `stores-secret` | `service-account secret: fox-admin-token` | `ServiceAccount default/fox-admin -> default/fox-admin` | `service-account token -> kubernetes api (direct)` |
| `medium` | `stores-secret` | `image pull secret: regcred` | `ServiceAccount storefront/web -> storefront/web-5d4f6` | `registry credential -> container registry (likely)` |
| `medium` | `stores-secret` | `service-account secret: default-token-abc` | `ServiceAccount default/default` | `service-account token -> kubernetes api (direct)` |

## When To Use It

- after `service-accounts` raises a token-bearing identity path
- after `workloads` raises an exposed or risky workload
- when the trust question matters more than raw workload posture

## What To Look For

- service-account token paths first
- registry credentials or other secrets tied to exposed workloads
- linkage that keeps the secret story connected to a workload or identity
- target wording such as `direct` or `likely` that tells you how much confidence to place in the
  path

## Why It Matters

Secret paths often widen access faster than broad posture review.

A visible service-account token, registry credential, or other secret-bearing trust path can change
what becomes possible next even when the value itself is never printed.
`secrets` keeps that story aggressive enough to matter while staying inside the recon boundary.

## What Should Stand Out First

- direct-use or near-direct-use secret stories
- secret paths tied to exposed or risky workloads
- service-account tokens attached to stronger identities
- confidence wording that separates direct from likely or weaker inference

## If You See..., Go Next To...

- If you see a service-account token path, go next to [Service Accounts](Service-Accounts) because
  the next question is which identity path the token belongs to.
- If you see a registry or workload-linked secret, go next to [Workloads](Workloads) because the
  next question is how important that workload is.
- If the secret path already suggests broader control, go next to [Privesc](Privesc).

## What To Do Next

- Start with the rows closest to direct use.
- Keep secret linkage tied to workload and identity context instead of reading it as isolated YAML.
- Use `service-accounts`, `workloads`, or `privesc` based on whether the next question is identity,
  runtime consequence, or control expansion.

## Boundary

`secrets` is secret-path triage.

It is not a secret dumper, a token exporter, a kubeconfig recovery workflow, or a full-value
collection surface.
