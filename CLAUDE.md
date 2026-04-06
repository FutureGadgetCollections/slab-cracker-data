# slab-cracker-data

Static JSON data repo for Slab Cracker. All files are auto-published by the backend -- do not manually edit.

## Sibling Repos

| Repo | Purpose |
|------|---------|
| `slab-cracker-frontend-admin` | Admin UI (central hub) |
| `slab-cracker-backend` | Publishes data to this repo |
| `slab-cracker-frontend-public` | Reads from this repo |
| `slab-cracker-data` | This repo |

## Data Files

| File | Contents |
|------|----------|
| `data/stats.json` | Dashboard summary (reference count, scan count, analysis count, candidate count) |
| `data/recent-analyses.json` | Array of recent analysis results with similarity scores |
| `data/candidates.json` | Array of ranked re-submission candidates |
| `data/defect-patterns.json` | Defect summary + per-card defect patterns |
