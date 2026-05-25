# `uncorrupt-action` : GitHub Action

Scans supplementary spreadsheets in a repository for Excel-style gene-symbol corruption and gates the PR.

## Usage

```yaml
name: data-quality
on: [pull_request]

jobs:
  uncorrupt-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shitcoinsherpa/uncorrupt-action@v1
        with:
          path: supplementary/
          recursive: true
          fail-on: high  # high | mid | any | never
      - name: Attach report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: uncorrupt-report
          path: uncorrupt-report.json
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `path` | `.` | Folder (or single file) to scan |
| `recursive` | `true` | Walk subdirectories |
| `fail-on` | `high` | `high` (≥0.95 conf), `mid` (≥0.30), `any`, or `never` |
| `uncorrupt-version` | latest | Pin a specific PyPI version |
| `output-json` | `uncorrupt-report.json` | Where to write the JSON report |

## Outputs

| Output | Description |
|---|---|
| `report-path` | Path to the JSON audit report |
| `files-flagged` | Count of files with at least one corruption flag |
| `exit-code` | Final exit code (0 = clean, non-zero = fail-on threshold tripped) |

## What gets annotated on the PR

When run on a `pull_request`, the action writes a Markdown table to `GITHUB_STEP_SUMMARY` listing every file with corruption flags, the high/mid count, and the kind tags (`gene-date`, `gene-date-serial`, `id-float`, `homoglyph`, …).

## Marketplace publishing

This action is published at `shitcoinsherpa/uncorrupt-action` (separate repo from the main `uncorrupt` Python package). Releasing a new tag (e.g. `v1.2`) triggers an automatic Marketplace update via the action's own `release.yml`.

To pin to a specific minor: `uses: shitcoinsherpa/uncorrupt-action@v1.2`.
To always track v1 latest: `uses: shitcoinsherpa/uncorrupt-action@v1`.
