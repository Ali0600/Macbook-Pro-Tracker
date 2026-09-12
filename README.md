[![Track listings](https://github.com/Ali0600/macbook-pro-tracker/actions/workflows/track.yml/badge.svg)](https://github.com/Ali0600/macbook-pro-tracker/actions/workflows/track.yml)
[![Live dashboard](https://img.shields.io/badge/GitHub%20Pages-live-2ea44f?logo=github)](https://ali0600.github.io/macbook-pro-tracker/)
[![Python](https://img.shields.io/badge/python-3.11-3776ab?logo=python&logoColor=white)](https://www.python.org/)

Update: I found a Macbook Pro M1 16GB RAM 512GB storage, so I no longer need this program.

The search is finished and the scheduled job is switched off: the GitHub Actions workflow is disabled, and its last run was in May 2026.

Live dashboard: https://ali0600.github.io/macbook-pro-tracker/

Problem: I wanted to stop searching for Macbook Pro deals by hand. This script checks Kleinanzeigen against my criteria. When it finds a deal, it opens the listing in a Chrome tab.

## Experience Gained

- Built a Python web scraper (`requests` + `BeautifulSoup`) that reads Kleinanzeigen listing pages and pulls out the ad id, title and price across 2 search pages.
- Wrote a small rules engine that filters listings by chip generation (M1/M2/M3) against a price ceiling per chip (M1 < 500 €, M2 < 600 €, M3 < 700 €), using word-boundary regex so a chip name never matches inside another word.
- Kept a `seen.json` file of listings already handled, so each listing triggers exactly 1 alert and re-runs are safe.
- Set up a GitHub Actions cron workflow (`*/30 * * * *`, every 30 minutes) that runs the scraper unattended and commits the updated results back to the repo.
- Wrote a static dashboard (HTML/CSS/JS) that reads the committed `matches.js` and shows the latest finds (capped at 100) with relative timestamps, chip badges and XSS-escaped output.
- Handled opening the browser on 3 paths: WSL → Windows via `cmd.exe /c start`, a fallback to Python's `webbrowser` module, and a no-op when running in CI.
- Added a proper CLI with `argparse` and 4 modes — one-shot, long-running loop, custom interval, and dry-run — plus a timestamped log file.
