# JobHunter Sentinel

**An automated job radar: it scans job boards around the clock, drops what does not fit and sends the right vacancies to Telegram within minutes of posting.**

> The source code is private. This repository is a public overview of the project.

## What it does

- **Five sources at once:** Djinni, DOU, Work.ua, RemoteOK and public Telegram job channels.
- **Strict filters:** salary floor, experience level, remote only, target roles (project management, AI, automation, development). Each vacancy page is read in full, so a "1+ year required" hidden in the description still gets caught.
- **Scam check:** every company gets a trust score from 0 to 100. Signs of pyramid schemes, paid "training", payment-card schemes and unpaid multi-day test tasks lower it.
- **Geo filter:** blocks listings tied to Russia by domain, city, service or payment system.
- **Telegram alert:** a short card with the salary, trust badge, a screenshot of the vacancy and a ready-made reply.
- **No duplicates:** every vacancy is hashed and stored, so you never get the same one twice.

## How it runs

```mermaid
flowchart LR
    S[GitHub Actions<br/>3 runs per hour] --> P[Scrapers:<br/>Djinni, DOU, Work.ua,<br/>RemoteOK, Telegram]
    P --> F[Filters:<br/>salary, experience,<br/>remote, geo]
    F --> T[Trust score<br/>0-100]
    T --> D[(SQLite<br/>deduplication)]
    D --> N[Telegram bot:<br/>card + screenshot]
```

It runs in the cloud on a GitHub Actions schedule, so no computer has to stay on. It can also run as a background service or in Docker.

## Built with

| Part | Technology |
|---|---|
| Language | Python |
| Scraping | Requests, BeautifulSoup, RSS feeds, Playwright (headless browser) |
| Storage | SQLite with SHA-256 deduplication |
| Delivery | Telegram Bot API |
| Hosting | GitHub Actions on a schedule, Docker |

## Author

**Nazar Kutsenko** · [github.com/4evnq](https://github.com/4evnq)
