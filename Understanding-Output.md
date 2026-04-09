# Understanding Output

Harrier Ops Kube writes table, JSON, CSV, and loot artifacts from the same underlying command
result.
That means the formats are different views of the same collected data, not separate collectors.

## Output Modes

- `--output table` for quick operator reading in the terminal
- `--output json` for structured review and automation
- `--output csv` for spreadsheet-style inspection

Example:

```bash
harrierops-kube whoami --output json --outdir ./harrierops-kube-demo
```

## Artifact Layout

When `--outdir` is set, Harrier Ops Kube writes under `<outdir>/`:

- `loot/<command>.json`
- `json/<command>.json`
- `table/<command>.txt`
- `csv/<command>.csv`

## Practical Reading Pattern

1. Start with terminal table output for fast triage.
2. Open the JSON artifact when you want the exact structured record.
3. Use the saved table or CSV later when you want a portable view outside the terminal.
4. Treat `loot/` as the smaller handoff layer for the highest-value command result.

## Contract Expectations

- JSON output is deterministic.
- Table output should only render fields present in the JSON contract.
- Schemas live under `schemas/`.
- Golden snapshots under `testdata/golden/` are the regression baseline.

If you need the versioned contract detail, use the repo docs rather than the wiki:

- `docs/output-contracts.md`
