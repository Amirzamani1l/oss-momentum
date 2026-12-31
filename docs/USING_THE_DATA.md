# Using the dataset

`data/observations.csv` is a daily time series for the 42 tracked
projects: one row per `(date, repo)`, collected three times a day with
the last write of the day winning. Raw API responses are archived under
`data/snapshots/`, so the table can be rebuilt from source. Metric
definitions and their known biases are in
[`METHODOLOGY.md`](METHODOLOGY.md) — read the limitations there before
drawing conclusions from star counts.

## Load it with pandas

From a clone of this repo:

```python
import pandas as pd

obs = pd.read_csv("data/observations.csv", parse_dates=["date"])

# Latest snapshot, one row per project
latest = obs.sort_values("date").groupby("repo").tail(1)

# Star history for one project
history = obs[obs["repo"] == "pydantic/pydantic"][["date", "stars"]]

# 30-day relative growth for every project, using the same
# date-anchored baseline as the pipeline (newest row at or
# before the cutoff, not a fixed row offset)
cutoff = obs["date"].max() - pd.Timedelta(days=30)
baseline = (
    obs[obs["date"] <= cutoff]
    .sort_values("date")
    .groupby("repo")
    .tail(1)[["repo", "stars"]]
    .rename(columns={"stars": "stars_baseline"})
)
growth = latest[["repo", "stars"]].merge(baseline, on="repo")
growth["growth_30d_pct"] = (
    (growth["stars"] - growth["stars_baseline"]) / growth["stars_baseline"] * 100
)
print(growth.sort_values("growth_30d_pct", ascending=False).head(10))
```

Or read it straight from GitHub without cloning:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Amirzamani1l/oss-momentum/main/data/observations.csv"
obs = pd.read_csv(url, parse_dates=["date"])
```

## Columns

| Column | Meaning |
| --- | --- |
| `date`, `repo`, `category` | Observation day, `owner/name`, tracked category |
| `stars`, `forks`, `watchers` | GitHub counts (`watchers` is subscribers) |
| `open_issues` | GitHub open issues **including pull requests** |
| `size_kb`, `language`, `license` | Repo size and metadata |
| `days_since_push` | Days since the last push to any branch |
| `release_tag`, `days_since_release` | Latest GitHub release |
| `pypi_version`, `pypi_releases`, `pypi_cadence_days`, `requires_python` | PyPI metadata (empty for projects not on PyPI) |

Derived metrics (30-day growth, momentum z-score, issue pressure,
staleness) are computed by `src/radar/analyze.py` and defined in
[`METHODOLOGY.md`](METHODOLOGY.md); the current values are in the
generated report section of the README and in
`data/latest_report.json`.

## Citing

If you use this dataset in research or a post, please cite it — see
[`CITATION.cff`](../CITATION.cff) (GitHub's "Cite this repository"
button uses it) — and link back to this repo so readers can check the
methodology and coverage dates. The data is MIT-licensed like the code.
