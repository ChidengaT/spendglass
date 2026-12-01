# SpendGlass
Local-first spending tracker (PWA). Runs in any browser and installs on Android.

## Deploy
1. Settings → Pages → Source: **GitHub Actions**.
2. Open `https://<user>.github.io/<repo>/` on your Android phone in Chrome → ⋮ → **Install app**.

Local test: `python3 -m http.server 8000` (use https or localhost for install/offline).
Data lives in the browser's localStorage; use More → Export JSON for backups.
