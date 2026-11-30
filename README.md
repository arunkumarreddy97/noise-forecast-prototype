# Noise Forecast prototypes

Clickable prototypes for a redesign concept of **Noise Forecast**, an Arcadis app that tells residents living near a wind farm what turbine noise and shadow flicker to expect at their address, and lets them report how it really sounds.

Designed by **Arun Kumar Reddy**, Product Designer, and built as working prototypes with [Claude Code](https://claude.com/claude-code).

## What's here

| Folder | Prototype | Best on |
| --- | --- | --- |
| [`/mobile`](mobile/index.html) | iPhone app: first launch, Today (day and night views), a 48-hour forecast as a tappable list of time blocks, conditions, two-tap noise and shadow flicker reports, Ask the app, updates, alerts, local benefits over time, display settings and a lock-screen alert | Any screen |
| [`/web`](web/index.html) | Resident website: address search, a 48-hour strip with day columns and a selected-time panel, conditions table, report flow, Ask the app side panel, updates, local benefits over time and settings | Desktop or laptop |
| [`index.html`](index.html) | Landing page linking both | Any screen |

Each prototype has a guide panel with shortcuts to every flow and switches for real-world situations: night time, no internet, a server error on send, blocked location and an empty updates list.

## How it's built

Plain HTML, CSS and JavaScript. No framework, no build step, no dependencies apart from the Inter font from Google Fonts.

```
noise-forecast-prototype/
├── index.html          Landing page linking both prototypes
├── assets/             Shared by both apps
│   ├── tokens.css      Design tokens: colour primitives, fonts, type scale, spacing, radius
│   └── icons.js        Shared 24px line icon set (window.NF_ICONS)
├── mobile/
│   ├── index.html      Page structure and guide panel
│   ├── styles.css      App styles; semantic colours map to tokens.css
│   └── app.js          Screens, state and interactions
├── web/
│   ├── index.html
│   ├── styles.css
│   └── app.js
└── vercel.json         Clean URLs on Vercel
```

**Where to change things**

- A brand colour, font or level colour for both apps: `assets/tokens.css`. Each app's `styles.css` maps these primitives to semantic names such as `--o` (accent) or `--ink` (text) inside its `.app` block, including the night palette.
- An icon: `assets/icons.js`. Icons use `currentColor`, so they take the text colour around them.
- Copy, screens or behaviour: the app's `app.js`. Screens are functions that return HTML, driven by a single state object `S`.
- Layout and components: the app's `styles.css`.

## Run it locally

```bash
git clone https://github.com/arunkumarreddy97/noise-forecast-prototype.git
cd noise-forecast-prototype
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `mobile/index.html` or `web/index.html` straight from the folder also works, because all paths are relative.

## Deployment

The site is deployed on Vercel. Every push to `main` deploys automatically.

## Note

This is a portfolio redesign concept. The wind farm name, addresses and all data shown are fictional.
