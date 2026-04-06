# slab-cracker-data

Static JSON data files for **Slab Cracker**, auto-published by the backend.

**Do not manually edit files in `data/`.** The backend owns all writes to this repo.

## Structure

```
data/
  stats.json              -- Dashboard summary stats
  recent-analyses.json    -- Latest analysis results
  candidates.json         -- Ranked re-submission candidates
  defect-patterns.json    -- Aggregated defect data per card
```

## How Data Gets Here

1. Admin submits a PSA cert via the frontend
2. Backend fetches scans, runs ML analysis, writes results to BigQuery
3. Backend publishes updated JSON snapshots to this repo via GitHub API
4. Both frontends read from this repo (GitHub Raw) with GCS fallback