# Singtel Pulse

**A browser dashboard for public website reachability and network signals.**

Singtel Pulse displays the latest checks, status changes, and Singapore-time timestamps returned by a monitoring API. Website checks and RIPE network signals appear separately. The interface refreshes every 30 seconds and marks checks older than three minutes as stale.

## Run locally

From the repository root, with Python 3 installed:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000). This frontend has no package installation or build step.

## Connect a backend

[`config.js`](config.js) sets `window.STATUS_API_URL`. The dashboard requests `GET /api/status` from that base URL; the monitoring worker itself is maintained outside this repository. The API must allow requests from the frontend's origin.

The UI reads `checks` and `events` arrays. Checks include service names and groups, URLs, status, HTTP results, and `checked_at` timestamps. Events include the changed endpoint, status, and `occurred_at` timestamp. See [`app.js`](app.js) for the rendering contract.

## Files

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Dashboard structure |
| [`styles.css`](styles.css) | Responsive presentation |
| [`app.js`](app.js) | API polling and status rendering |
| [`config.js`](config.js) | Monitoring API address |

## Scope

Website reachability reflects external HTTP checks. Network signals reflect their source data. Neither alone establishes the status of a customer's connection. A backend error or stale result is shown as unavailable or unknown.
