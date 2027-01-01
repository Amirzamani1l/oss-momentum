# Ecosystem Radar (oss-momentum)

[![CI](https://github.com/Amirzamani1l/oss-momentum/actions/workflows/ci.yml/badge.svg)](https://github.com/Amirzamani1l/oss-momentum/actions/workflows/ci.yml)
[![Collect](https://github.com/Amirzamani1l/oss-momentum/actions/workflows/collect.yml/badge.svg)](https://github.com/Amirzamani1l/oss-momentum/actions/workflows/collect.yml)

A self-updating dataset tracking momentum across 42 major open-source
projects. Three times a day it pulls fresh metrics from the GitHub and
PyPI APIs, appends them to a growing time series, and rewrites the report
below.

The interesting part is not the star counts — it is the **relative growth**.
A project adding 800 stars a month on a base of 8,000 is moving faster than
one adding 2,000 on a base of 200,000, and only the second number ever
makes it into a headline.

## Features

- Daily time series for 42 tracked projects in `data/observations.csv`, rebuilt from archived raw API snapshots under `data/snapshots/`
- Relative-growth ranking (30-day star growth as a percentage of base) with momentum z-scores, instead of raw star counts
- Automatic staleness, spike, slump and release-drought findings, reconciled into GitHub issues without touching human-opened issues
- Hand-generated SVG charts (no plotting dependency) and a self-updating report section in this README
- Pure, network-free core modules with a pytest suite; only `sources.py` and `storage.py` touch the network or disk

## What it collects

Per project, per day:

| Field | Source | Why |
| --- | --- | --- |
| `stars`, `forks`, `watchers` | GitHub | Adoption signal |
| `open_issues` | GitHub | Maintenance load |
| `days_since_push` | GitHub | Is anyone still working on it |
| `release_tag`, `days_since_release` | GitHub | Shipping cadence |
| `pypi_releases`, `pypi_cadence_days` | PyPI | Median gap between releases |
| `requires_python` | PyPI | Support window drift |

Raw API responses are archived per day under `data/snapshots/`, so the
derived table can always be rebuilt from source.

## What it does with what it finds

The pipeline does not just publish numbers — it acts on them.

**Data lands through a pull request.** Each run commits to a branch,
opens a PR with a diffstat, waits for CI, and squash-merges. Every change
to the dataset is therefore reviewable after the fact, and a run that
produces a broken table fails CI instead of landing on `main`.

**Findings become issues.** After each run the analysis is checked against
five conditions, and open issues are reconciled against them:

| Finding | Condition |
| --- | --- |
| `stalled` | No push in 45 days |
| `spike` | Momentum z-score ≥ 2.5 |
| `slump` | Negative 30-day growth |
| `drought` | No release in 180 days, for a project whose median cadence is under 45 |
| `unreachable` | Three consecutive failed fetches — renamed, private or deleted |

A condition that appears opens an issue. A condition that clears closes it,
with a comment saying why. A condition that persists is left alone, so
nothing churns.

Every generated issue carries an HTML-comment marker in its body, and only
issues carrying that marker are ever touched. **Anything a human opens is
never modified or closed.**

## Layout

```
src/radar/
  config.py      project registry — adding a project is one line
  sources.py     HTTP transport + GitHub/PyPI clients
  transform.py   payloads -> tidy rows (pure)
  analyze.py     deltas, growth, z-scores, aggregates (pure)
  alerts.py      findings + issue reconciliation (pure)
  issues.py      GitHub Issues client
  charts.py      dependency-free SVG
  report.py      Markdown + JSON rendering (pure)
  storage.py     the only module that touches disk
scripts/
  collect.py     pipeline entrypoint
  sync_issues.py issue reconciliation entrypoint
tests/               pytest suite, no network
data/observations.csv   the dataset
```

Everything except `sources.py` and `storage.py` is pure, which is why the
test suite runs in under two seconds with no network and no fixtures on
disk beyond a handful of dicts.

## Running it locally

```bash
pip install -r requirements-dev.txt

pytest                                   # test suite, no network
ruff check . && ruff format --check .    # lint

# Fetch three projects and print the report without writing anything.
GITHUB_TOKEN=ghp_xxx python scripts/collect.py --dry-run --limit 3

# Full run.
GITHUB_TOKEN=ghp_xxx python scripts/collect.py

# Rebuild charts and README from stored data, no network.
python scripts/collect.py --report-only

# Show which issues would be opened, without a token.
python scripts/sync_issues.py --dry-run
```

A token is optional but strongly recommended: unauthenticated GitHub API
access is capped at 60 requests/hour, which is not enough for one full run.

## Design notes

**Date-anchored deltas, not row offsets.** Runs get skipped — Fridays,
API outages, GitHub disabling schedules. `delta_over` finds the newest
observation at or before the cutoff date rather than counting back N rows,
so a missed day shifts the baseline instead of silently corrupting it.

**Idempotent by date.** The pipeline runs three times a day but stores one
row per `(date, repo)`, last write wins. Re-running never duplicates a row,
and the daily diff stays small enough to read.

**Partial failure is survivable.** One dead repo records an error and the
run continues. If more than 40% of fetches fail the run aborts *before*
writing, rather than committing a hollow day that would poison every
subsequent delta.

**SVG, not PNG.** Charts are generated by hand into SVG. matplotlib would
add roughly 30 seconds to every run and commit binary blobs that make the
history unreviewable.

**Reconciliation, not notification.** The issue sync computes a desired
state and diffs it against reality, rather than firing an event whenever
something looks wrong. That is what makes it safe to run three times a day:
a condition that has not changed produces no action at all.

**Issue writes are never fatal.** `apply_plan` catches per-issue failures
and the workflow step is `continue-on-error`. A rejected issue write must
not fail a run whose data has already merged.

## Limitations

- The tracked set is a fixed, hand-picked list of 42 projects (see `src/radar/config.py`) — it is a radar for those projects, not a survey of all of open source, and the momentum z-scores are only meaningful relative to that set.
- Star growth is a noisy adoption signal: a conference talk or a front-page post produces spikes unrelated to real usage, and negative growth usually means GitHub pruned spam accounts rather than users leaving.
- One row per `(date, repo)` is stored even though the pipeline runs three times a day, so the series is daily, not intraday.
- PyPI metrics only exist for projects that publish to PyPI; projects without a PyPI package have no release-cadence data from that source.
- A full local run needs a GitHub token in practice — the unauthenticated API limit (60 requests/hour) is not enough for all 42 projects.

<!-- RADAR:START -->

## Ecosystem Radar

_Last run: **2027-01-01 22:50 UTC** · 42 projects · 5,250 observations · 125 days of history (2026-08-23 → 2027-01-01)_

![Category momentum](charts/categories.svg)

### Fastest growing (30d, star growth as % of base)

| Project | Category | Stars | 30d | Growth | Momentum |
| --- | --- | ---: | ---: | ---: | ---: |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | Machine learning | 30,932 | +1,877 | 6.46% | 4.69 |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | Web & backend | 30,601 | +798 | 2.68% | 1.56 |
| [duckdb/duckdb](https://github.com/duckdb/duckdb) | Data engineering | 44,762 | +1,123 | 2.57% | 1.47 |
| [encode/httpx](https://github.com/encode/httpx) | Web & backend | 16,278 | +352 | 2.21% | 1.17 |
| [postgres/postgres](https://github.com/postgres/postgres) | Databases | 23,425 | +378 | 1.64% | 0.70 |
| [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) | Platform & DevOps | 7,941 | +115 | 1.47% | 0.56 |
| [optuna/optuna](https://github.com/optuna/optuna) | Machine learning | 15,324 | +195 | 1.29% | 0.41 |
| [streamlit/streamlit](https://github.com/streamlit/streamlit) | Visualisation & apps | 47,140 | +537 | 1.15% | 0.30 |


### Losing momentum (30d)

| Project | Category | Stars | 30d | Growth | Momentum |
| --- | --- | ---: | ---: | ---: | ---: |
| [pallets/flask](https://github.com/pallets/flask) | Web & backend | 73,941 | -1,430 | -1.90% | -2.23 |
| [django/django](https://github.com/django/django) | Web & backend | 90,535 | -1,329 | -1.45% | -1.86 |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | Platform & DevOps | 128,121 | -1,365 | -1.05% | -1.53 |
| [matplotlib/matplotlib](https://github.com/matplotlib/matplotlib) | Visualisation & apps | 23,617 | +22 | 0.09% | -0.58 |
| [altair-viz/altair](https://github.com/altair-viz/altair) | Visualisation & apps | 10,542 | +16 | 0.15% | -0.53 |


### Categories

| Category | Projects | Stars | 30d | Median growth | Stale |
| --- | ---: | ---: | ---: | ---: | ---: |
| Machine learning | 8 | 485,470 | +4,848 | 0.66% | 0 |
| Data engineering | 12 | 287,819 | +2,735 | 0.68% | 0 |
| Databases | 6 | 223,442 | +1,682 | 0.68% | 0 |
| Visualisation & apps | 6 | 220,939 | +1,260 | 0.39% | 0 |
| Platform & DevOps | 5 | 334,144 | -176 | 0.53% | 0 |
| Web & backend | 5 | 317,398 | -762 | 0.81% | 1 |


### Watchlist

| Project | Days since push | Open issues / 1k stars | Flag |
| --- | ---: | ---: | --- |
| [pallets/flask](https://github.com/pallets/flask) | 63 | 0.07 | stalled |
| [dbt-labs/dbt-core](https://github.com/dbt-labs/dbt-core) | 3 | 153.71 | issue load |
| [hashicorp/terraform](https://github.com/hashicorp/terraform) | 2 | 38.97 | issue load |
| [redis/redis](https://github.com/redis/redis) | 2 | 41.84 | issue load |
| [delta-io/delta](https://github.com/delta-io/delta) | 1 | 122.41 | issue load |
| [apache/iceberg](https://github.com/apache/iceberg) | 1 | 115.51 | issue load |
| [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) | 1 | 100.11 | issue load |
| [dagster-io/dagster](https://github.com/dagster-io/dagster) | 1 | 161.16 | issue load |


_Generated automatically. Methodology in [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md)._

<!-- RADAR:END -->


## Contributing

Adding a tracked project is one line in `src/radar/config.py`. For that
and everything else, see [CONTRIBUTING.md](CONTRIBUTING.md). Methodology
details live in [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md).

If this dataset or the pipeline design is useful to you, a ⭐ on the repo
helps other people find it.

## Licence

MIT — see [LICENSE](LICENSE).
