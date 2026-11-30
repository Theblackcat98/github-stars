# ⭐ github-stars

An archive and browser for the repositories I have starred on GitHub, refreshed daily by a GitHub Actions workflow.

- **Browse it:** [theblackcat98.github.io/github-stars](https://theblackcat98.github.io/github-stars/) is a searchable explorer over `data/stars.json`, with category filters.
- **Read it as a list:** [`CATALOG.md`](CATALOG.md) is the full generated catalog, grouped by category.
- **Raw data:** [`data/stars.json`](data/stars.json) holds every starred repo; [`data/categories.json`](data/categories.json) maps `"owner/repo"` to one or more categories.

## How it stays current

[`sync.yml`](.github/workflows/sync.yml) runs `scripts/sync_stars.py` every day (and on demand). The script is Python standard library only. It fetches the stars, updates `data/stars.json` and rewrites the block between the `STARS:START` and `STARS:END` markers in `CATALOG.md`. New stars land in **Uncategorized** until you add them to `data/categories.json`; the next sync picks that up. Repos that are archived upstream are marked 🗄️ in the catalog.

[`pages.yml`](.github/workflows/pages.yml) publishes the explorer (`index.html`) to GitHub Pages.

## Run it locally

```sh
GITHUB_TOKEN=<optional token for a higher rate limit> python3 scripts/sync_stars.py
python3 -m http.server   # then open http://localhost:8000
```
