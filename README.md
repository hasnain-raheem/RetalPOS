# Karyana POS

A static, installable point-of-sale and stock-management app for a neighbourhood grocery shop. It runs in the browser and can be installed as a PWA.

## Deploy

This repository deploys to GitHub Pages using the workflow in `.github/workflows/pages.yml` whenever changes are pushed to `main` (or when the workflow is run manually). The application is served from the repository root.

## Data and backups

The app has no server-side database or account sync. Sales, products, customers, and settings are stored in the current browser on the current device. The first launch starts with sample/demo data. Use **Settings → Backup** to copy a backup somewhere safe; clearing browser storage or changing devices can otherwise lose records. Do not treat this as a synchronized or centrally backed-up point-of-sale system.

The app source is in a public repository and will be publicly accessible. No store records are included in the repository.
