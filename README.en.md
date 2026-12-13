# WikiMini

A minimal wiki engine that runs on a single Cloudflare Worker with D1. No build step, no framework, ~12 KB first paint.

[中文说明](README.md) · [Demo](https://example.com) · [API docs](https://example.com/api-docs)

---

## Features

| Feature | Detail |
|---|---|
| Single-file backend | One `worker.js` handles routing, SSR and the API |
| No build step | Vanilla JS on the front end, no bundler |
| SSR entry pages | `/entry/{slug}` renders title, summary, body and breadcrumbs server-side, so crawlers get full text |
| Responsive + toggle | `?m=pc` / `?m=mobile` switches between desktop and mobile layouts |
| Externalised images | Inline base64 converted to WebP, served from its own route with a one-year cache |
| Versioned cache key | Bump the build key on deploy, stale pages are never served |
| View counter | Client-side reporting that still works behind CDN caching |
| SEO ready | `sitemap.xml`, favicon, JSON-LD, canonical, Open Graph, crawler allow-list |
| Built-in API docs | `/api-docs` lists every public endpoint |

## Quick start

```bash
npm i -g wrangler

wrangler d1 create wikimini
# copy the returned database_id into wrangler.toml

wrangler d1 execute wikimini --remote --file=schema.sql
wrangler d1 execute wikimini --remote --file=seed.sql

# replace the placeholders in worker.js (see below)
wrangler deploy
```

After deploying, attach a Worker route to your domain, or use the `*.workers.dev` subdomain.

## Placeholders

Every `__XXX__` in `worker.js` must be replaced:

| Placeholder | Meaning |
|---|---|
| `__SITE_URL__` | Site origin, e.g. `https://wiki.example.com` |
| `__SITE_NAME__` | Full site name |
| `__SITE_SHORT__` | Short name shown next to the logo |
| `__SITE_TAGLINE__` | Tagline |
| `__SITE_DESC__` | Meta description |
| `__SITE_DISCLAIMER__` | Footer disclaimer |
| `__CONTACT__` | Footer contact line |
| `__CHANNEL_URL__` / `__CHANNEL_TITLE__` | Target of the logo link |
| `__BRAND_SLUG__` | Slug of the entry that shows brand assets |

Batch replace:

```bash
sed -i 's/__SITE_URL__/https:\/\/wiki.example.com/g; s/__SITE_NAME__/My Wiki/g' worker.js
```

## Data model

```sql
entries(id, slug, title, kind, summary, body, tags, updated_at, views, rank, cover)
covers(slug, data)
```

- `kind`: `anime` / `character` / `staff`, rendered as sidebar categories
- `body`: split into sections by `## Heading`; the table of contents is generated automatically
- `cover`: either `/cover/{slug}` (stored in D1 as base64) or an external URL

## Public API

| Endpoint | Description |
|---|---|
| `GET /api/entries` | List; supports `q`, `kind`, `tag`, `limit`, `offset` |
| `GET /api/entry/{slug}` | Single entry |
| `GET /api/related/{slug}` | Related characters / same-series works |
| `GET /api/stats` | Site-wide statistics |

Full reference at `/api-docs`.

## Layout

```
worker.js      backend + front end (single file)
schema.sql     table definitions
seed.sql       demo data
wrangler.toml  deployment config
```

## License

MIT
