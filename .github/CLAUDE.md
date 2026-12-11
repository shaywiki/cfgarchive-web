# cfgarchive-web — Claude Code project context

## What this project is
A permanent public archive of cfgfactory.com, based on a snapshot taken on 13 March 2026. CFGFactory.com is still online as a read-only community archive, so do not describe it as shut down.
Static SPA hosted on Cloudflare Pages. Files and metadata served from Cloudflare R2 via Worker proxy.

- **Live:** https://cfgarchive.net (main branch)
- **Dev preview:** https://dev.cfgarchive-web.pages.dev (dev branch)
- **GitHub:** https://github.com/shaywiki/cfgarchive-web

## Related repo
Admin tooling, architecture notes and the task tracker live in a separate private repository. This repo is public: keep admin, access and security details out of it.

## Branch strategy
- `main` — production (`cfgarchive.net`), never push directly; merge `dev` through a pull request
- `dev` — active development, confirm with user before pushing

## Repo structure
```
index.html   ← markup and JS inline, no build step, no framework
styles.css   ← all styling
sw.js        ← service worker (pre-caches boot JSONs, cache-first for meta.cfgarchive.net)
_headers     ← Cloudflare Pages headers (CSP, HSTS, Permissions-Policy)
robots.txt
sitemap.xml
README.md
.github/
  CLAUDE.md
  ISSUE_TEMPLATE/report.md
```

## Key constants
```js
const R2         = 'https://files.cfgarchive.net';    // public R2 — blobs
const META       = 'https://meta.cfgarchive.net';     // Worker proxy → private cfgmeta bucket
const DLC        = 'https://dl.cfgarchive.net';       // download counter Worker (Workers KV)
const GALLERY_R2 = 'https://gallery.cfgarchive.net';  // gallery screenshots
const DEMOS_R2   = 'https://demos.cfgarchive.net';    // demo files
const GITHUB     = 'https://github.com/shaywiki/cfgarchive-web';
```

`countDl(id)` — fire-and-forget `POST /count/:id` called via `onclick` on the download button. Does not block navigation, and only fires on `cfgarchive.net`. Counter is admin-only display; no count shown on the public site.

## Search metadata
`index.html` sets the title, meta description, canonical URL, Open Graph/Twitter tags and JSON-LD `WebSite` data. `#loading` and `#app` carry `data-nosnippet` so search engines do not build snippets from UI text — keep it when changing those elements.

## Data loading
Fetches 9 files in parallel from `meta.cfgarchive.net` on load:

| File | Purpose |
|---|---|
| `index.json` | All 13,804 entries (~14MB) — base data |
| `categories-v2.json` | Category overrides by entry ID |
| `tags-v2.json` | Tag overrides by entry ID |
| `games-v2.json` | Game code overrides by entry ID |
| `titles-v2.json` | Title overrides by entry ID |
| `authors-v2.json` | Author overrides by entry ID |
| `uploaders-v2.json` | Uploader overrides by entry ID |
| `stats-v2.json` | Re-scraped rating, votes, downloads, unique_downloads for all entries |
| `hidden.json` | Entry IDs hidden from public site — `{ id: true }` |

Lazy-fetched on demand:
- `demos-index.json` — on Demos tab click (COD4, COD2)
- `gallery-index.json` + `hidden-gallery.json` — on Gallery section open (fetched in parallel)

`tag-freq.json` is **not** fetched — tag bar counts are computed live from the current view.

## Service worker
`sw.js` at repo root. Registered before `loadData()`. Cache name `cfgarchive-v2` — bump when `index.json` is rebuilt.
- Installs by pre-caching all 9 boot JSONs from `meta.cfgarchive.net`
- Cache-first for `index.json`; network-first with cache fallback for all other `meta.cfgarchive.net` requests; only successful responses cached
- Old caches deleted on activate; `skipWaiting()` + `clients.claim()` for immediate take-over

Merge pattern: `override[e.id] ?? e.field` — original fields always preserved as `_raw_category`.

## R2 URL construction
Always use `r2_folder` / `r2_file` / `image_count` from index.json — never construct paths from title/author.

```js
const base  = `${R2}/cfgdownloads/${e.r2_folder}`;
const fn    = e.r2_folder.split('/').pop();
const thumb = `${base}/${fn}_image_0.jpg`;            // thumbnail
const imgs  = Array.from({length: e.image_count}, (_, i) => `${base}/${fn}_image_${i}.jpg`);
const dl    = `${base}/${e.r2_file}`;                 // download file
```

**Archive entry image fallback:** `IMG_EXTS = ['.jpg', '.JPG', '.jpeg', '.JPEG', '.png', '.PNG', '.gif', '.GIF']` — tried in order via `onerror`.

**Gallery tile / lightbox fallback:** `galImgErr` / `lbImgErr` — strips extension from src, tries `.jpg` then `.png` regardless of starting extension. Tracks tried extensions in `data-gft` attribute to avoid retrying.

## HTML escaping
All scraped data fields rendered via `innerHTML` must be escaped with `esc()` — defined in the helpers block alongside `safe` and `fmtN`:

```js
const esc = s => (s||'').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#39;');
```

Apply to: `e.title`, `byline(e)`, `e.author`, `e.uploader`, `e.description`, `e.game_code`, `e._raw_category`, `e.file_size`, tag values (`t`) in both text and `onclick` attributes. Numeric/date/ID fields (`e.rating`, `e.votes`, `e.upload_date`, `e.id`) do not need escaping.

## Design system
- Dark-first "Tactical Vault" theme: Titillium Web, PT Sans, PT Mono. Colour tokens live in `:root` at the top of `styles.css`
- Per-game accent colours via `body[data-game="X"]` or any element with `data-accent="X"` (CSS custom properties `--game-accent`, `--game-glow`, `--game-border`)
- Light mode is planned but not built; the lightbox and text over screenshots must stay dark in both themes
- No framework, no build step

## Routes
Hash routes, all handled by `handleHash()`; `setRoute()` pushes history and `leaveEntry()` closes an open item.
- `#entry/<id>` — item page (existing shared links must keep working)
- `#demos`, `#screenshots`, `#about`, `#random` — the `ROUTES` table
- Empty hash — browse. Back from an item restores the previous results (`restoreBrowse()`); an item opened from the Random page returns to it (`_fromRandom`)

## Random page and similar entries
- `#random` (`setRandom()`, `renderRandom()`): game, category and tag filters with counts from `DATA` (hidden entries are never in `DATA`), Roll and Clear, a result card with historical CFGFactory stats, Download (`countDl`, production only) and Details, and the last five rolls (session only). Filters start from the current browse filters when opened from a button. It rolls once on first visit
- `randomEntry()` jumps straight to an item from the current results; the `R` key calls it, except on the Random page where it rolls again
- `similarEntries(e)` ranks same-game, same-category entries by shared tags, title words (rarer scores higher) and author, falling back to the category's most downloaded; shown under every item

## Keyboard shortcuts
`shortcut()`: `/` focus search, `R` random, `?` help dialog, Esc closes an item or clears search, arrow keys step through images. Ignored while typing or when the lightbox or help is open; the lightbox has its own handler.

## Page sizes
Tiles and screenshot grids round the page size up so the last row is full (`gridColumns()`, `roundToRows()`, `fitPage()`, re-fitted by a `ResizeObserver` on `#grid-scroll`). List view is exact.

## Scraped text
`decodeFields()` decodes HTML entities (twice, for double-encoded titles) in titles, authors and uploaders for entries, demos and screenshots after the hidden and blank-title filters. Display still goes through `esc()` or `textContent`.

## Gallery section
`gallery-index.json` lazy-fetched from cfgmeta on first Gallery section open. `curMode = 'gallery'` sentinel separates gallery render path from archive path.

- Section is called **Screenshots** in the UI. Responsive 16:9 tile grid, game filter pills (COD4 default), hover overlay (title + author). No view-count sorting (no view data)
- IntersectionObserver lazy loading, pagination 25/50/100 (default 50, rounded up to full rows)
- Lightbox: full image, info bar (game pill + title + author + `★ rating · N votes` + download button), prev/next, ESC/←/→ keyboard nav
- Votes/rating read from gallery entry's own `rating`/`votes` fields (not from archive DATA — gallery IDs are numeric and don't match archive entry IDs)
- Image URL: `${GALLERY_R2}/{local_images[0]}`

## Demos section
`demos-index.json` lazy-fetched on first Demos sidebar click. Demos is a sidebar section under a "Media" heading (alongside Gallery) and a bottom-nav item on phones — **not** a category tab. `curMode = 'demos'` sentinel.

- **Toolbar**: game pills (All/COD4/COD2, default All) + separator + category pills (All/Clips/LAN/Match/PCW/Other) + optional reset button — populated into `#demos-pills-slot` div inside `#grid-toolbar`. Sort chips and page-size chips hidden in demos mode; Tiles/Cards toggle also hidden.
- **Table columns**: Title, Author, Game, Cat, Maps, Weapons, Size, DL — all 8 clickable to sort with ▴/▾ indicator. State: `demoSortCol` / `demoSortDir`. Independent of the global `sortBy`.
- **Row expand**: weapons pills, maps pills, stats (downloads/unique/rating/votes), upload date, download button. "CFGFactory stats" label and snapshot date not shown.
- **State vars**: `demosCurGame`, `demosCat`, `demoSortCol`, `demoSortDir`, `curDemoId`
- Download URL: `${DEMOS_R2}/${e.r2_path}` (exact R2 key stored per entry in `demos-index.json`, added by `cfgarchive-private/scripts/add_demo_r2_path.py`). If `r2_path` is missing, `demoDlUrl()` falls back to rebuilding `cfgfactory/{raw_cat}/{game}.{raw_cat}.{title}.{frags_by}.{ext}` with rename_scraper.py's `safe()` rules

## Context-aware search
`onSearch()` routes by `curMode` — archive Fuse, demo Fuse (`demoFuse`), or gallery Fuse (`galFuse`) depending on active view. `setSearchPlaceholder(mode)` clears the search input and sets the placeholder text ("Search demos…" / "Search screenshots…" / "Search configs…"). Called in `setGallery()`, `setDemos()`, `setGame()`, `setCat()`.

## Tile grid (all games)
All games support a responsive 16:9 tile layout (column count follows the width). A Tiles/Cards toggle chip in the grid toolbar switches between layouts; `cardStyle` state (`'tile'` | `'card'`) is persisted to `localStorage` as `cfgarchive_cardstyle` (default: `'tile'`).

- CSS: `.gal-tile.arc-tile` — image in `.gal-tile-img` (16:9), `.gal-tile-label` below with title/author/downloads/rating/ctag chips
- ctag chips call `openEntry(id)` directly — not `toggleTag()` — so Back button always restores the pre-entry browse state
- `cardStyle === 'tile'` gates the tile render path in `render()`

## Outstanding tasks
Tracked in the private repository.
