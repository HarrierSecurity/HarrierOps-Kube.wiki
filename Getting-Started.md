# Getting Started

This page is the fastest path from install to a believable first Harrier Ops Kube run.

## 1. Get The Binary

Download the right binary for your platform from GitHub Releases and extract it.

The normal command shape is:

```bash
harrierops-kube <command> [global options]
```

## 2. Know What This Build Expects

Harrier Ops Kube reuses Kubernetes access you already have.
It is not a login manager or a separate auth flow.

The intended live operator path is:

- a working `kubectl` context
- a readable `kubeconfig`
- optional `--context` or `--namespace` overrides when you need them

Current build note:

- live `kubectl` collection is not wired in this build
- example output in this wiki comes from the repo's reference fixtures
- to reproduce it today, set `HARRIEROPS_KUBE_FIXTURE_DIR` to a fixture directory

Example:

```bash
HARRIEROPS_KUBE_FIXTURE_DIR=/path/to/fixtures \
  harrierops-kube whoami --output table
```

## 3. Pick An Output Directory

By default, Harrier Ops Kube writes the selected output format to stdout only.
If you want saved artifacts, pass `--outdir`:

```bash
harrierops-kube whoami --output table --outdir ./harrierops-kube-demo
```

## 4. Run Your First Commands

Ground the current session first:

```bash
harrierops-kube whoami --output table --outdir ./harrierops-kube-demo
```

Get a fast cluster-shape read:

```bash
harrierops-kube inventory --output table --outdir ./harrierops-kube-demo
```

Then move into the edge, the running workloads, and the identity paths:

```bash
harrierops-kube exposure --output table --outdir ./harrierops-kube-demo
harrierops-kube workloads --output table --outdir ./harrierops-kube-demo
harrierops-kube service-accounts --output table --outdir ./harrierops-kube-demo
```

## 5. Ask For Help

Harrier Ops Kube supports root and command help:

```bash
harrierops-kube help
harrierops-kube whoami help
harrierops-kube permissions help
```

## Where To Go Next

- Use [Understanding Output](Understanding-Output) to learn where artifacts land and how to read
  them
- Use [Command Guides](Command-Guides) when you want the practical meaning of a command instead of
  just its flags
- Use [Post-Exposure Kubernetes Triage](Post-Exposure-Kubernetes-Triage) when you already know you
  are working a worried, time-sensitive review
