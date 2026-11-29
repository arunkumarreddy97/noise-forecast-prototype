# Noise Forecast prototypes

Clickable prototypes for a redesign concept of **Noise Forecast**, an Arcadis app that tells residents living near a wind farm what turbine noise and shadow flicker to expect at their address, and lets them report how it really sounds.

Designed by **Arun Kumar Reddy**, Product Designer, and built as working prototypes with [Claude Code](https://claude.com/claude-code).

## What's here

| Folder | Prototype | Best on |
| --- | --- | --- |
| [`/mobile`](mobile/index.html) | iPhone app: first launch, Today (day and night views), 48-hour forecast, two-tap sound reports, updates, alerts, settings and a lock-screen alert | Any screen |
| [`/web`](web/index.html) | Resident website: address search, interactive hour-by-hour chart, report flow, updates and settings | Desktop or laptop |
| [`index.html`](index.html) | Landing page linking both | Any screen |

Each prototype has a guide panel with shortcuts to every flow and switches for real-world situations: night time, no internet, a server error on send, blocked location and an empty updates list.

## How it's built

Each prototype is a single self-contained HTML file with inline CSS and JavaScript. There is no build step and no dependencies apart from the Inter font from Google Fonts.

## Run it locally

```bash
git clone https://github.com/arunkumarreddy97/noise-forecast-prototype.git
cd noise-forecast-prototype
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `mobile/index.html` or `web/index.html` in a browser.

## Deployment

The site is deployed on Vercel. Every push to `main` deploys automatically.

## Note

This is a portfolio redesign concept. The wind farm name, addresses and all data shown are fictional.
