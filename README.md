# Mission Control

A lightweight, single-file dashboard for monitoring personal AI agents:
gateway status, scheduled jobs (cron), system resources (disk, memory,
uptime), active tasks and recent activity — in one static page.

Built by a physician applying AI agents to clinical work and office
management in Brazil. The goal is a reusable, dependency-free starting
point for clinicians and small teams who run their own agents and want a
simple operational view without a heavy monitoring stack.

## How it works

- `index.html` — static dashboard (no build step, no framework). It reads
  `data/dashboard-data.json` and renders status cards, cron jobs and
  activity.
- `update-dashboard.py` — collector script that gathers gateway/cron
  status and system metrics, writes `data/dashboard-data.json` and pushes
  the update, so the page can be hosted on GitHub Pages or any static host.

## Usage

1. Serve the folder with any static server, e.g. `python3 -m http.server`.
2. Adapt `update-dashboard.py` to your agent runtime (the sample collects
   from an OpenClaw-style gateway/cron CLI) and schedule it with cron.
3. The dashboard refreshes from `data/dashboard-data.json`.

## Status

Early-stage personal project, maintained by the author. Issues and
suggestions are welcome.

## License

MIT — see [LICENSE](LICENSE).
