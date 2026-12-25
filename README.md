# Misaal Studio — Live Dashboard (GitHub version)

Static dashboard. No build step, no paid tools.

## Files
- `index.html` — the dashboard page (dark premium gold, auto-refresh every 10 seconds, Pause/Resume, Refresh now)
- `render-status.json` — ALL the data: scheduled videos, pending, parked, channels, warnings, machine health

## Put it live (pick one)

### GitHub Pages (free)
1. Create a GitHub repository, e.g. `misaal-studio-dashboard`.
2. Upload `index.html`, `render-status.json`, `.nojekyll` and this README to the repo root.
3. Repo → Settings → Pages → Source: Deploy from a branch → `main` / root → Save.
4. Your live link will be `https://<your-username>.github.io/misaal-studio-dashboard/`

### Render (free static site, like your current Misaal dashboard)
1. Push the same files to GitHub.
2. Render → New → Static Site → connect the repo.
3. Build command: leave empty. Publish directory: `.`
4. Deploy. Render gives you the live link and redeploys on every push.

## How sync works
- This page reads `render-status.json` from the same repo every 10 seconds.
- To update the live link: edit/commit a new `render-status.json` in GitHub. GitHub Pages/Render redeploys, and the page shows the new data. No HTML change needed.
- The Muse sidebar dashboard is the working copy. When Muse updates it, Muse can export a fresh `render-status.json` for you to commit — or, if you give Muse the repo link and access, Muse can prepare the updated file each time and you approve the push.
- Sync is therefore: Muse dashboard → exported JSON → GitHub commit → live link. It is not automatic two-way sync until the repo is connected.
- Never invent progress, ETA or numbers in the JSON. Unknown = null / "not checked yet".
- Nothing in this repo publishes videos. It only displays status.
