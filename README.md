# moderation-map-lint

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check moderation-map-lint`. This repository is archived.

Check moderation policy maps for missing categories and escalation gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-action` | high | Policy category has no action | Declare block, allow, escalate, or transform behavior |
| `missing-human-review` | medium | Human review path is missing | Define escalation criteria and owner |
| `unknown-appeal` | low | Appeal path is unclear | Document user appeal or review process |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/moderation-map-lint.git
cd moderation-map-lint
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
category self-harm action missing human_review none appeal unknown
```

```bash
moderation-map-lint examples/sample.txt
```

```text
# moderation-map-lint report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `missing-action` in `line:1`: policy category has no action
  - next: Declare block, allow, escalate, or transform behavior.
- **medium** `missing-human-review` in `line:1`: human review path is missing
  - next: Define escalation criteria and owner.
- **low** `unknown-appeal` in `line:1`: appeal path is unclear
  - next: Document user appeal or review process.
```

A record that passes every check looks like this:

```text
category self-harm action escalate human_review required appeal documented
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/moderation_map_lint/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
