# Midnight Countdown

Static site: just `index.html` plus an optional `assets/` folder. No build step.

## Publish on GitHub Pages
1. Create a repo and upload everything in this folder (keep `index.html` at the top level).
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.
3. Open `https://<you>.github.io/<repo>/`.

## Auto-loading your files
On load, the site reads `assets/config.json` and uses the files it lists, so nothing needs importing by hand.
Put files in the matching folders and edit the paths. Leave a value as `""` (or delete the line) to skip it.

| Key | What it does |
| --- | --- |
| `sponsorLogo` | PNG shown in the top banner |
| `ballImage` | PNG/JPG used for the ball |
| `yearImage` / `yearFont` | Image or font for the 2027 numerals |
| `font` | Font file (.woff2/.ttf/.otf) for the countdown numbers |
| `ads` | List of ad images shown randomly between timezones |
| `music` | List of MP3s for background music |
| `countdownAudio` | One MP3 per countdown length: `"60"`, `"30"`, `"20"`, `"10"` |
| `settings` | Default settings (same names as the settings menu). Anything a visitor changes is saved in their browser and wins |

Notes
- Browsers only start audio after a click or key press.
- GitHub rejects files over 100 MB; keep MP3s small.
- Only upload fonts, logos and audio you have the rights to use.
- Opening `index.html` by double-clicking blocks the config file in most browsers; use GitHub Pages or a local server (`python3 -m http.server`).
