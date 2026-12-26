# thisisdrnemo.com

The Dr. NEMO website. Everything is static and hosted on GitHub Pages.

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The whole site (all pages live in this one file) |
| `404.html` | Same site, opens on the VHS "Page not found" screen |
| `stats.json` | Video count, views, subscribers, latest upload, video titles |
| `img/` | Photos, favicon, share image |
| `fonts/` | Self-hosted fonts (no Google Fonts, GDPR-friendly) |
| `thumbs/` | YouTube thumbnails, filled in automatically by the workflow |
| `music.mp3` | The background track for the MUSIC button |
| `scripts/update-stats.mjs` | Fetches the YouTube data |
| `.github/workflows/deploy.yml` | Refreshes the data daily and publishes the site |
