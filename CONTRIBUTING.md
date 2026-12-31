# Contributing to Ecosystem Radar (oss-momentum)

Thanks for your interest! The most common contributions are adding a
tracked project, fixing a metric, or improving the report.

## Adding a tracked project

The registry lives in `src/radar/config.py` — adding a project is one
line there. In your pull request, say why the project belongs in the set
and which category it fits. Note that the momentum z-scores are computed
across the whole tracked set, so additions change everyone else's scores
slightly; that is expected, but it is why the list stays curated rather
than exhaustive.

Please do not edit `data/observations.csv`, the charts, or the generated
report section of the README (between the `RADAR:START` / `RADAR:END`
markers) by hand — the pipeline regenerates them three times a day.

## Development setup

Requires Python 3.11+ (see `pyproject.toml`).

```bash
git clone https://github.com/Amirzamani1l/oss-momentum.git
cd oss-momentum
pip install -r requirements-dev.txt

pytest                                # test suite, no network
ruff check . && ruff format --check . # lint

# Rebuild charts and README from stored data, no network:
python scripts/collect.py --report-only

# See which issues would be opened, without a token:
python scripts/sync_issues.py --dry-run
```

A full collection run needs a GitHub token (`GITHUB_TOKEN=... python
scripts/collect.py`); unauthenticated API access is capped at 60
requests/hour, which is not enough for one full run. Use `--limit 3
--dry-run` to try the fetch path on three projects without writing.

## Making changes

- Keep the pure/impure split: everything except `sources.py` (network)
  and `storage.py` (disk) is pure, which is what lets the tests run with
  no network. New logic should follow the same rule and come with tests.
- If you change a metric definition, update `docs/METHODOLOGY.md` in the
  same PR.
- Generated issues carry an HTML-comment marker and only those issues are
  ever reconciled — never add code that modifies human-opened issues.

## Using the data

If you just want to analyse the dataset rather than change the pipeline,
see [`docs/USING_THE_DATA.md`](docs/USING_THE_DATA.md) for loading
examples and the column dictionary, and `CITATION.cff` for how to cite
it.

## Reporting bugs

Open an issue using the bug report template, with what you ran, what you
expected, and what happened. For data questions, point at the specific
rows in `data/observations.csv` if you can. To propose a new tracked
project, use the project suggestion template instead.

Note that issues titled like "X looks stalled" are opened and closed
automatically by the pipeline; they need no human action.
