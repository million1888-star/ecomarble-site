# EcoMarble Website (Static) — GitHub Pages Deployment

This repo contains the static EcoMarble site (English + Chinese), aligned to Nusfun visual rhythm.

## What is included
- Multi-page site (EN + /zh)
- /collection pages (auto-generated)
- Optimized images: `/assets_web` + thumbnails: `/thumbs`
- PDFs in `/downloads`

> Note: Original HD images are intentionally excluded from git to keep the repo lightweight.
> Keep the master originals in a separate storage (Drive/Dropbox) if needed.

## Deploy to GitHub Pages (recommended)
1. Create a new GitHub repository, e.g. `ecomarble-site`
2. Upload this repo content (or push via git)
3. In GitHub: **Settings → Pages**
4. Set:
   - Source: **Deploy from a branch**
   - Branch: `main` (or `master`), Folder: `/ (root)`
5. Save, then wait for Pages build to complete.

## Custom domain: ecomarble.com.au
In GitHub Pages settings, add `ecomarble.com.au` as the custom domain.
Then in Cloudflare DNS, add:
- `CNAME` record: `www` → `<your-github-username>.github.io`
- For apex/root `ecomarble.com.au`, use Cloudflare **CNAME flattening** or GitHub's A records (GitHub will show the required records).

Also enable:
- **Enforce HTTPS** in GitHub Pages after DNS propagates.

## Local preview
Open `index.html` directly, or serve locally:
- Python: `python -m http.server 8080`
Then visit `http://localhost:8080`
