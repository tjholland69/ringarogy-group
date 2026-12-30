# ringarogy-group architecture

How the system fits together. This file is the source of truth; the Obsidian project note links here.

## System Overview

Next.js 16 static export · Tailwind 4 · no database, no env vars

A one-page marketing site. `next build` renders it to static files in `out/`. A Cloudflare Worker serves those files as static assets on `ringarogy.com` and `www.ringarogy.com`; there is no server code and nothing runs per request. The project list comes from the owner's local Obsidian vault and is baked in at build time.

## Components

| Component | Path | Responsibility |
|:--|:--|:--|
| app | `app/` | The page, layout and metadata, styles; `projects.json` is the generated project list |
| public | `public/` | Favicon and link-preview image |
| scripts | `scripts/` | `sync-projects.mjs`: reads the vault, writes `app/projects.json` |
| Worker config | `wrangler.jsonc` | Serves `out/`, attaches the custom domains |
| Deploy workflow | `.github/workflows/deploy.yml` | Builds and deploys on every push to `main` |

## Data Model

No database. The only data is `app/projects.json`: an ordered list of `{ name, href, status? }`. Its source is the frontmatter of `type: project` notes under `Projects/` in the Obsidian vault (`domain`, `site_name`, `site_order`, `site_status`, `site`).

## External Services

| Service | Used for | Secrets |
|:--|:--|:--|
| Cloudflare Workers | Hosting the static files | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` (GitHub Actions secrets) |
| Cloudflare DNS | `ringarogy.com` records and HTTPS certificate | none in the repo |
| GitHub Actions | Build and deploy on push to `main` | uses the two secrets above |

## Data Flow

Publishing a project change:

1. The owner edits a project note in Obsidian.
2. `npm run sync` (or `/sync-obsidian`) rewrites `app/projects.json`.
3. The change goes through a pull request.
4. Merging to `main` triggers the deploy workflow: `npm ci`, `npm run build`, `wrangler deploy`.
5. Cloudflare serves the new files on ringarogy.com.

## Key Constraints

- Static only: `output: "export"` must keep working, so no server features.
- The vault exists only on the owner's Mac, so the sync can't run in CI; `app/projects.json` must be committed.
- Bot Fight Mode stays off so the health check and link previews get a 200.
- The `workers.dev` address is off; the site is served only on its custom domains.
