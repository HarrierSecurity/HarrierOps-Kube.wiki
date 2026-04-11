# Getting Started

This page is the fastest path from install to a believable first HarrierOps Kube run.

## 1. Get The Binary

Download the right binary for your platform from GitHub Releases and extract it.

The normal command shape is:

```bash
harrierops-kube <command> [global options]
```

## 2. Know What This Build Expects

HarrierOps Kube reuses Kubernetes access you already have.
It is not a login manager or a separate auth flow.
It now talks to the Kubernetes API through its own wrapper/provider layer instead of depending on
`kubectl` command execution for collection.

The intended live operator path is:

- a working Kubernetes context
- a readable `kubeconfig`
- optional `--context` or `--namespace` overrides when you need them

In practice, that means:

- HarrierOps Kube reads the same kubeconfig and context information you already use
- it talks to the Kubernetes API directly through its own client layer
- `kubectl` is still a useful sanity check, but it is no longer the collection engine behind the
  tool

Current build note:

- the normal path is live API-backed collection from your kubeconfig and current scope
- example output in this wiki still comes from the repo's reference fixtures for repeatability
- if you want to reproduce those examples exactly, set `HARRIEROPS_KUBE_FIXTURE_DIR` to a fixture
  directory

Example:

```bash
HARRIEROPS_KUBE_FIXTURE_DIR=/path/to/fixtures \
  harrierops-kube whoami --output table
```

Live example:

```bash
harrierops-kube whoami --output table
```

## 3. Pick An Output Directory

By default, HarrierOps Kube writes the selected output format to stdout only.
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

HarrierOps Kube supports root and command help:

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
