# Deployment

The public map is **not live-updating**. The browser only shows whatever snapshot GitHub Pages last built. New estimates appear after the daily pipeline finishes **and** Pages is redeployed.

Live site: https://annweng.github.io/colorado-ice-atlas/

## How an update reaches the map

```
05:20 America/Denver (cron 20 12 UTC, GitHub may delay this)
        │
        ▼
Daily ice pipeline  (.github/workflows/daily.yml)
  Open-Meteo weather → stefan_snow_v0.1 → frontend/public/data/*.json
  Commit "Update ice snapshots YYYY-MM-DD" to main
        │
        ▼
Deploy GitHub Pages  (.github/workflows/deploy.yml)
  npm run build (copies public/data into dist/)
  Publish dist/ to GitHub Pages
        │
        ▼
https://annweng.github.io/colorado-ice-atlas/
```

A refresh does not fetch new ice from Open-Meteo. It only reloads the last published files.

## GitHub Actions (3 workflows)

| Workflow | File | When it runs | What it does |
| --- | --- | --- | --- |
| Daily ice pipeline | `.github/workflows/daily.yml` | Every morning (schedule) or **Actions → Daily ice pipeline → Run workflow** | Builds snapshots and commits them to `main` |
| Deploy GitHub Pages | `.github/workflows/deploy.yml` | After a successful snapshot commit (called by the daily job), on frontend code pushes, or manual **Run workflow** | Rebuilds the site and publishes Pages |
| CI | `.github/workflows/ci.yml` | Pushes and pull requests | Lint, tests, frontend build check, Terraform validate |

The daily job is **two Actions jobs in one workflow**: ingest, then deploy. CI does not publish the website.

GitHub does not start other workflows from a commit made with `GITHUB_TOKEN`. That is why snapshot commits used to update the repo but leave the website on an old date. The daily workflow now calls the Pages deploy directly after it pushes.

## Local

```bash
python scripts/download_inventory.py
python scripts/run_pipeline.py
cd frontend && npm install && npm run dev
# in another shell
PYTHONPATH=. python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8765
```

Or:

```bash
docker compose up --build
```

Frontend: http://127.0.0.1:3847  
API docs: http://127.0.0.1:8765/docs

What the app is built from: `docs/stack.md`.

## Free-tier public hosting

GitHub Pages is the current production host.

- Site: https://annweng.github.io/colorado-ice-atlas/
- Vite `base` is `/colorado-ice-atlas/` only when `GITHUB_PAGES=true`. Local and Cursor hosting still use `/`.

Cloudflare Pages remains an optional later host. To switch, point Pages at `frontend` with build `npm run build` and output `dist`, without `GITHUB_PAGES`.

Terraform apply is **manual**. The Cloudflare module is gated by `enable_cloudflare=false`.

## If the map date is stale

1. Open [Actions](https://github.com/annweng/colorado-ice-atlas/actions). Check that **Daily ice pipeline** succeeded today and that its **deploy** job ran.
2. Confirm `frontend/public/data/meta.json` on `main` has a current `as_of` date.
3. If the repo is current but the site is not, run **Deploy GitHub Pages** manually.
4. Hard-refresh the Pages URL (the Cursor/grok URL is a separate publish and does not follow these commits).

## Teardown

- Local: `docker compose down -v`
- Cloudflare: delete the Pages project and R2 bucket in the dashboard, or `terraform destroy` after enabling the module
- Supabase: delete the project in the dashboard
- No always-on VM is created in v1
