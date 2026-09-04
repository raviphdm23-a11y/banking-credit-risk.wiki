# Performance Analytics

`/analytics/` — cross-bank analytics and time-series views, sitting alongside [[Banking Operations]] but focused on trends rather than per-customer operational detail.

## Routes

| Route | Purpose |
|---|---|
| `GET /analytics/api/banks` | Cross-bank analytics summary |
| `GET /analytics/api/timeseries` | Time-series data for charts |

This is the smallest and newest department's API surface — check `app.py` (grep for `/analytics/api`) for the current exact set, since it's the one most likely to grow as new analytics views get added. If you add a route here, add it to this page and to [[API Reference]] too.

## Related

[[Model Governance]]'s KPI history (PSI/AUC/fairness over time) is a *governance-specific* time series, distinct from this department's general analytics — don't conflate the two when deciding where a new chart belongs.
