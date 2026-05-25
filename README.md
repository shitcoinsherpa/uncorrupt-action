# uncorrupt-action

**Catch Excel-mangled gene names in supplementary spreadsheets before they get merged.**

Drops a check into any GitHub repository. On every pull request that touches a `.xlsx` / `.csv` / `.tsv`, scans the file for the corruption patterns documented by Ziemann 2016/2021 (`SEPT2` becomes `2-Sep`, RIKEN IDs become floats, etc.) and fails the check if anything high-confidence is found.

## Use it

```yaml
# .github/workflows/data-quality.yml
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
          fail-on: high   # block the PR on anything >= 0.95 confidence
```

Result: every PR that introduces a corrupted supplementary file shows a red X. The reviewer sees the exact rows and what they should be. You merge the fix, not the broken file.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `path` | `.` | Folder or single file to scan |
| `recursive` | `true` | Walk subdirectories |
| `fail-on` | `high` | `high` (block on >=0.95 confidence), `mid` (>=0.30), `any` (anything), `never` (report-only) |
| `uncorrupt-version` | `latest` | Pin a specific PyPI version of the underlying detector |
| `output-json` | `uncorrupt-report.json` | Where to write the structured report |

## Outputs

| Output | Description |
|---|---|
| `report-path` | Path to the JSON audit report (attach as artifact for the reviewer) |
| `files-flagged` | Count of files with at least one corruption flag |
| `exit-code` | `0` = clean, non-zero = `fail-on` threshold tripped |

## What appears on the PR

A table in `GITHUB_STEP_SUMMARY` listing every file with flags, the high/medium count, and a one-line description per corruption type ("Date mistaken for gene name", "Excel-serial integer in gene column", etc.).

## See also

- [`shitcoinsherpa/UnCorrupt`](https://github.com/shitcoinsherpa/UnCorrupt) : the Python package and Gradio UI
- [HuggingFace Space](https://huggingface.co/spaces/Sherpa/uncorrupt) : try it in your browser without setting anything up

## License

Apache-2.0.
