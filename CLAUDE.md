# miikkis Homepage

Static site (no build step, no dependencies) — plain `index.html` + `styles.css`.
Deployed via GitHub Pages to miikkis.fi (see `CNAME`).

## Design system: Yulebloom
The look follows the owner's **Yulebloom** design system — "Bloom at Christmas" (a claude.ai Design
System artifact: https://claude.ai/artifact/AwFJNYBoyzanSPKBbx1VW2 — its `project/README.md` is the
brand book). It replaced **Bloom** (https://claude.ai/artifact/C9obqZcj8QQWZXothq26EN) on
2026-11-27, which had replaced Etch (https://claude.ai/artifact/16p7erD6h3dQ3uGAmwy7GF) earlier the
same day. Yulebloom's README says it is for December and Bloom for the rest of the year, and not
to mix Yulebloom, Bloom or Etch on one page. About two thirds of it is Bloom unchanged (paper, pink,
blue, type, spacing, corners, components); the Christmas third is: `yb-gold` in place of Bloom's
yellow, `yb-spruce` in place of teal, a spruce plate (`--yb-plate`) instead of the blue one, snow
(`--yb-snow`) over the poster's Print, the `poinsettia` and `spruce` motifs, and a gift-tag
Sticker (`yb-sticker--tag`). To switch back to Bloom later, start from the parent of the commit
"Switch the theme from Bloom to Yulebloom" (the Bloom `styles.css`/`index.html`).
Yulebloom ships React components; this site does not use them. Instead `styles.css` re-implements
them in plain CSS on Yulebloom's token values (`--yb-*` on `:root`, copied from its `tokens.json`)
and keeps the bundle's class names (`yb-poster`, `yb-sheet`, `yb-button`, `yb-figure`,
`yb-choice`, `yb-field`, `yb-print`, `yb-sticker`, type classes like `yb-title`/`yb-label`).
`index.html` carries a vanilla-JS port of its Print drawer (`Print`, fills every `[data-print]` box:
`blob`, `arch`, `halftone`, `burst`, `wave`, `dots`, `poinsettia`, `spruce`; optional
`data-inks="pink blue"` (inks: pink, gold, spruce, blue; Bloom's yellow/teal are aliases),
`data-seed`, and `data-snow` to lay snow over it last). Snow goes in one area per view: the poster.
- **Themes:** Light (ink on warm paper) by default; Dark (black stock — a December night — inks
  screen instead of multiply via `--yb-blend`, snow in warm white ink) under
  `@media (prefers-color-scheme: dark)` — follows the visitor's system, no toggle. Both
  `theme-color` metas match `--yb-paper`.
Rules that matter when adding things:
- Layout is a poster: one `.yb-poster` hero on the spruce tint (clock, link buttons; a snowy
  pink-and-gold `poinsettia` Print bleeding off the edge — Yulebloom's default poster), then
  columns (`.col`) of `.yb-sheet`s on paper — no borders, no rules, no cards in cards; a change of
  stock (`yb-ground--sheet|pink|gold|spruce|blue`) is the boundary.
  `.yb-sheet--art` + a `[data-print]` is pure decoration (never text on a Print); `.col-art`
  at the foot of the price column (a `spruce` stand of trees) stretches to meet the playlists column.
- Round everything (`--yb-radius-*`), sentence case always (no uppercase labels), words in
  `--yb-ink`; `--yb-blue` is the only ink used as text (links). Pink in a control means "on"
  and gets an ink rim. Depth is a slipped spruce plate (`--yb-plate`, offset `--yb-slip`), never
  a shadow. Hover is a highlighter pass in `--yb-gold-tint`. Gold is flat (no shine/gradient), and
  there is no red ink: Christmas red is pink over gold where they overprint.
  One printed (pink) button per view — it's the Spotify link.
  **Owner-approved exception:** the Videot section's `.channel-group` labels use YouTube red (not a
  Yulebloom token), as `--youtube-red-text` (a darker / lighter red per theme so the small text holds
  4.5:1). Its heading has no logo (removed 2026-11-27 at the owner's request).
- The Spotify embeds no longer pass `theme=0` (the black player), so each takes its cover art's
  colour, like a printed picture on its own sheet. The Apple Music embeds pass `?theme=auto`, so
  they follow the visitor's light/dark setting (without it they're always white).
- **No visible page title** (owner's choice, 2026-11-27): the poster opens with the clock. The
  `<h1>miikkis.fi</h1>` stays in the poster as `.visually-hidden`, so screen readers still get a
  page heading. The Headline component (`yb-headline-*`) is unused.
- Labels are `.yb-label` (Figtree 15px bold). Big type is Fraunces (`yb-display`,
  `yb-title`, `yb-heading`) with its SOFT/WONK axes.
- Fonts: `fonts/Fraunces-Variable.woff2` and `fonts/Figtree-Variable.woff2` (self-hosted, OFL;
  licence texts next to them), copied from the Bloom artifact — byte-identical to Yulebloom's.

**Workflow:** commit and push changes straight to `main` — no feature branches or PRs
(owner's preference). Every push to `main` deploys live, so test locally first.

## Local testing
Must use a real HTTP server, not `file://` — the Updates feed fetches a Google
Sheets CSV via `fetch()`, and Google's CORS headers omit `access-control-allow-origin`
for `Origin: null` (i.e. directly opened files), so the fetch silently fails.
Run: `python3 -m http.server 8000` and test at `http://localhost:8000`.

## Updates feed
**Currently disabled** (2026-10-25): the `.col-updates` section carries `hidden`, which hides it,
switches `.columns` to a two-column price | playlists grid (via `:has()` in `styles.css`) and
skips the CSV fetch. Remove `hidden` to bring it back — nothing else needs changing.

`#tweet-feed` (in `.col-updates`) renders a live post feed, not static content; each post is a
compact `.yb-sheet` (`.tweet-card`), headed by its date (no author line — the poster names the page). Source is a published
Google Sheet (CSV), URL hardcoded in `index.html` as `UPDATES_CSV_URL`. Columns:
`date`, `text`, `image` (optional) — header row is optional (parser auto-detects it;
without one, columns are assumed to be in that order), dates accept either
`YYYY-MM-DD` or `D.M.YYYY`. Sorted newest-first, capped at 8 posts, fetched once per
page load (no polling). To add a post: just add a row to the sheet, no deploy needed
— but Google's own publish-to-web cache can lag a few minutes.

`text` supports two conventions: a leading `>` renders the post as a blockquote
(muted text under a "Lainaus" label), and literal newlines in the cell (Cmd/Option/Ctrl+Return
in Sheets) render as line breaks (`white-space: pre-wrap` on both `.tweet-text` and
`.tweet-quote`).

`image` must be a direct image URL (e.g. Imgur, GitHub-hosted, or a Drive link
reformatted as `https://drive.google.com/uc?export=view&id=<FILE_ID>`) — a normal
Drive "share" link won't render as an `<img>` src. Rendered below the post text,
capped at 320px height, cropped via `object-fit: cover`.

**Clicking a photo opens it large** in a lightbox (one shared native `<dialog id="lightbox">`;
click anywhere / the × / Esc closes; the photo card is a `<button>`, so Enter/Space works).
Only photos do this — YouTube video cards stay plain links to YouTube. For
`*.googleusercontent.com/pw/…` links the lightbox swaps in the same photo at `=w1600`
(`largeImageUrl()`), since the copied link often carries a small size. Observed: a bare
Google Photos link (no `=…` suffix) can return a downsized ~512px copy, not the original,
so a photo can look soft when enlarged unless the link was copied at a decent size.

The `image` cell can also hold a **YouTube link** (`youtube.com/watch?v=`, `youtu.be/`,
`/shorts/`, `/embed/`, `/live/`): it renders as a 16:9 video card — the thumbnail
(`i.ytimg.com/vi/<id>/hqdefault.jpg`, black bars cropped) with a play button, opening
the video on YouTube in a new tab. No embedded player, so nothing but the thumbnail
request goes to YouTube before a click. A post may have an `image` and no `text` (the
card then shows just the header and media). Any other `image` value that fails to load
(e.g. a normal page URL) is removed instead of leaving a broken-image box.

## Post images
`post_image/` is a local, gitignored staging folder for photos going into the
Updates feed's `image` column — never committed, never deployed. Workflow:
1. Drop source images into `post_image/`
2. Run `post_image/optimize.sh` (macOS `sips`, no deps) — caps long edge at
   1200px (never upscales), recompresses only if it actually shrinks the file;
   output goes to `post_image/optimized/`
3. Upload the optimized file to Google Photos, open it, right-click →
   "Copy image address" for a direct `googleusercontent.com` URL, paste into
   the sheet's `image` column
   (or, without a browser: `curl -sL -A "Mozilla/5.0" <share-link> | grep -o
   'https://lh3.googleusercontent.com/pw/[^"]*'` — ignore any
   `.../ogw/default-user=...` match, that's the account's profile pic, not
   the photo)
Card image box renders near-square (~320px, `object-fit: cover`), so source
images closest to 1:1 or 4:3 crop least. The Google Photos direct-link trick
is unofficial/undocumented — if a card image ever breaks, just re-copy the link.

## Live clock & location
**Location currently disabled** (2026-10-28): the `.hero-location` figure carries `hidden`, which hides
it and skips the CSV fetch. Remove `hidden` to bring it back — nothing else needs changing.

The poster (`.yb-poster`, top of the page) shows three live readouts: the week sticker at its
top, then the clock and location (`.yb-figure`s in `.hero-readouts`) above the link buttons:
- **Clock** (`#clock-time` + `#clock-date`): ticks every second via `Intl.DateTimeFormat` with
  `timeZone: 'Europe/Helsinki'` — always Helsinki time regardless of visitor's
  own timezone. Gotcha: this Fraunces build has no tabular figures (no `tnum`; "1" is ~30%
  narrower than "0"), so `tabular-nums` does nothing and the clock's width changes almost
  every second. Don't put anything after it on the same row — it would shift with every tick
  (why the week moved to its own sticker).
- **Week** (`.hero-week`, a tilted gift-tag Sticker (`yb-sticker--neutral yb-sticker--tag yb-sticker--tilt`; neutral
  because a good Sticker would vanish on the spruce poster) at the poster's top-left: "Viikko 48 · 23.–29.11.";
  `#week-number` + `#week-range`): the ISO 8601 week
  (Monday start; week 1 holds the year's first Thursday — the Finnish convention) of today's
  Helsinki date, with that week's Monday–Sunday as the caption ("23.–29.11.", "30.11.–6.12.").
  `isoWeek()` does the maths on a UTC date built from Helsinki's Y/M/D, so DST can't shift it;
  date and week are only rewritten when the Helsinki day changes. Checked against year edges
  (2026 and 2020 have a week 53) and DST days.
- **Location** (`#location`): fetched once per load from `LOCATION_CSV_URL` in
  `index.html` — a separate published CSV of a "Location" sheet tab (own
  `gid`, distinct from Updates' `gid=0`) in the same spreadsheet. Row 1 is
  `place,date` (date as `D.M.YYYY`); the page shows the place and "Saapunut D.M.", and the
  figure takes no room at all if the date is missing or older than `LOCATION_MAX_AGE_MS`
  (7 days).

The Location tab is written externally: an iPhone Shortcuts personal
automation ("Arrive at <place>") POSTs a shared secret + place name to a
Google Apps Script Web App (`doPost`), which writes it via `SpreadsheetApp`.
The secret lives only in the Apps Script source and the Shortcuts action body
— never in this repo.

Apps Script gotchas:
- After editing the script, `/exec` keeps serving the *old* code until
  Deploy → Manage deployments → edit → Version: "New version" → Deploy. The
  URL doesn't change, only the served code does.
- Testing with `curl`: POSTing to `/exec` returns a `302` to a
  `script.googleusercontent.com/macros/echo?...` URL that only accepts
  `GET`/`HEAD`. Don't force `-X POST` (or `--post302`) across that redirect —
  let curl's default POST→GET downgrade happen, or `curl` the location
  header manually with a plain GET. Real clients (browsers, Shortcuts' "Get
  Contents of URL") already do this correctly — it only bites `curl -X POST
  -L` combos.
- If `doPost` returns "Unauthorized" (or any expected field is `undefined`)
  even though the secret/key names look right, log `e.postData.contents`
  (the raw body) before assuming a value mismatch. iOS Shortcuts' "Request
  Body: JSON" editor can silently nest all fields one level deep under an
  empty-string key — `{"":{"secret":...,"location":...}}` — if a field was
  added as a nested Dictionary instead of as separate top-level fields. Fix
  in the Shortcut, not the script: delete the nested field, add `secret`/
  `location` as two flat top-level fields in the request body.
- The Executions dashboard's row-expand-for-logs UI is finicky (chevron
  often not clickable). Faster to temporarily write debug values into spare
  sheet cells (e.g. `sheet.getRange('F1').setValue(e.postData.contents)`)
  and read them straight from the spreadsheet instead.

## Electricity price card
Left column (`.col-price`, heading "Pörssisähkö"): a stepped line/area
chart of Finnish spot prices for today + tomorrow, in c/kWh incl. VAT. Source is
`https://api.spot-hinta.fi/TodayAndDayForward?region=FI&priceResolution=15`
(`SPOT_PRICE_URL` in `index.html`) — free, no key, sends `Access-Control-Allow-Origin: *`.
Fields used: `DateTime` (has a `+02:00`/`+03:00` offset) and `PriceWithTax` (€/kWh, ×100 for c/kWh).
Tomorrow's prices appear once published (usually early afternoon), so the chart is
48h or 24h wide depending on the time of day.
- Fetched once per load; every 30 s the page only checks whether the 15-min slot
  changed and, if so, redraws the "now" marker/headline from the cached data.
- Chart is hand-built inline SVG (no library), drawn at its box's own width in px (so axis
  labels stay 13px) and redrawn when that width changes. Blue stepped line over a pink ink
  wash; "now" is a pink dot with an ink rim. Hover/touch shows a crosshair +
  tooltip; the SVG is focusable and Left/Right arrows step through slots. A
  "Table view" `<details>` lists every slot, so nothing depends on hover.
- The Pörssi / Kokonaishinta switch is a Yulebloom Choice built on native radios
  (`.yb-choice__option:has(input:checked)` prints it pink); the company picker is a native
  `<select>` in a Yulebloom Field box.
- All times are formatted in `Europe/Helsinki`, like the clock.
- Other Finnish price APIs (porssisahko.net, sahkohinta-api.fi) have no CORS headers, so
  they can't be called from the browser; spot-hinta.fi has no history endpoint.
- **UI language:** all text in the card is Finnish (`lang="fi"` on `.price-section`), with
  decimal commas and Finnish weekday names via the `fi-FI` formatter.
- **Pörssi / Kokonaishinta (Spot / All-in) switch** (default Pörssi; choice + company persist in `localStorage`,
  wrapped in try/catch). All-in = spot + the chosen network company's general-transfer
  (yleissiirto) c/kWh + electricity tax, all incl. 25.5 % VAT. Data lives in the `GRID_FEES`
  constant in `index.html`: per company `rate` (c/kWh incl. VAT), `basicFee` (€/month,
  shown only as a note, never in the c/kWh chart), `fuse`, `from` (price list effective
  date) and `source` (the company's own price list). Parts are rounded to 2 decimals
  *before* summing so tooltip/table parts always add up to the total.
- **Electricity tax** (`GRID_FEES.tax`): class 1, 2.325 c/kWh excl. VAT × 1.255 = 2.917875.
  It already includes the security-of-supply (huoltovarmuus) fee — don't add that again.
  Valid from 1.4.2026; update if the state changes it.
- **Maintaining the fee list:** companies change prices once or twice a year (Helen's
  changed 1.10.2026). Re-read each `source`, update `rate`/`basicFee`/`from`, bump
  `checked`. Only figures from a company's own price list go in — comparison sites
  disagreed with each other. Only the general product is covered (no night/seasonal).
  Included: Caruna, Caruna Espoo, Elenia, Helen, Kuopio, Oulu, Tampere, Turku.
  Vantaan Energia Sähköverkot is *not* included: its price list PDF is bot-blocked
  (403) and its pages don't state the prices. Add it if you can read the list.
  The Energy Authority's all-company table is behind a Cloudflare challenge too.
  Caruna's and Turku's lists are dated 1.9.2024 on their own pages (still the
  published ones when checked 2026-10-10).
- Planned, not built: a "vs. 30-day median" comparison. It needs history, so the
  plan is a scheduled deploy-workflow step that computes the median server-side from
  sahkohinta-api.fi (hourly, ≤60 calls/h, ENTSO-E data) into a same-origin
  `baseline.json` — which would then have to be added to the deploy allowlist.

## Icons
Service logos (Spotify/Suno links in `index.html`) are sourced from
the Simple Icons project (`cdn.jsdelivr.net/npm/simple-icons/icons/<name>.svg`) for
accurate paths — don't hand-draw new ones if adding more services. The W Social link's "W" is hand-drawn (Simple Icons has
no W Social logo) after the shape of wsocial.eu's own icon. They're drawn in `currentColor`
(ink on the buttons), not their brand colours. UI icons (arrows, check, chevron, close, info, flower) are Yulebloom's (= Bloom's) own glyphs,
as `<symbol>`s (`#i-…`) at the top of `<body>`.

## Disabled hero links
Suno and Notes are **currently disabled** (2026-10-25): their `<a class="yb-button …">` carry
`hidden`. Remove `hidden` to restore them — no CSS change needed: `.hero-links` is a wrapping row
of pill buttons in the poster (on phones each grows to fill its row). Spotify is the one printed
(pink) button; the rest are `yb-button--default`.

## Notes link
The last link cell ("Notes") points to the Finnish-language notes site at `https://i.miikkis.fi` —
a separate repo, `miikkis-gh/notes` (MkDocs Material, deployed by its own Pages workflow).
Nothing from it lives in this repo. Its icon is the handbook's own logo
(MkDocs Material's default `material/library`), so the two match.

## Playlists
"Soittolistat" (top of `.col-lists`): a Spotify / Apple Music switch (a Yulebloom Choice on native
radios, `name="playlist-service"`, like the price card's) above two `.playlist-set`s, one per service
(`data-service="spotify|apple"`); only the chosen set is shown. Default Spotify; the choice persists in
`localStorage` (`playlistService`, via the shared `loadPref`/`savePref`). The switch carries
`hidden` in the HTML and the script reveals it, so without JS only the Spotify set shows.
- Spotify embeds are 152px tall; Apple Music's are 450px (the height Apple's embed generator gives),
  so the column gets taller when Apple Music is picked.
- Apple Music iframes carry `data-src` instead of `src`; the script copies it over the first time
  that set is shown, so nothing loads from Apple unless a visitor picks it.
- To add a playlist, add an `.embed` to **both** sets (same order). CSP `frame-src` allows
  `open.spotify.com` and `embed.music.apple.com`.

## YouTube channels
Below Playlists, headed "Videot" ("Videos"; was "Katson" with a YouTube logo until 2026-11-27):
a hardcoded list of links on one blue-tint sheet
(`.channel-sheet`). To add one, copy an `<li><a class="channel-link">` in `index.html`
and change the `@handle` URL and name, in the `.channel-list` under the right `.channel-group`
category label (Uutiset ja politiikka / Tutkiva journalismi / Tiede ja koulutus).

## Deploy allowlist
`.github/workflows/deploy.yml` copies an explicit file list into `_site/` and
deploys only that — README, CLAUDE.md, `Derbyshire Bold.otf`, etc. are not published
(the `fonts/` folder is). **Adding
a new public file (image, font, page) means adding it to the `cp` line there**,
or it'll 404 on the live site while working fine locally.

## Deploy caching
`styles.css`/`index.html` on the live site have a 10-min `Cache-Control` via GitHub
Pages' CDN. After pushing, changes can take a few minutes to appear — hard-refresh
(⌘-Option-R in Safari) before assuming a change didn't work.

## Security posture (verified 2026-08-30)
- HTTPS enforced, custom domain verified with GitHub (prevents dangling-CNAME takeover
  if the repo were ever deleted), DNS uses correct apex A-records to GitHub's Pages IPs.
- `index.html` has a CSP meta tag (`default-src 'self'`, `font-src 'self'` since fonts are
  self-hosted, with explicit allowances for the Sheets CSV fetches, `api.spot-hinta.fi` (price card), the Spotify and Apple Music embeds, and https/data images).
  Note the CSV fetch 307-redirects to a `*.googleusercontent.com` host, so `connect-src`
  must allow that origin too, not just `docs.google.com` — a stricter policy will
  silently break the Updates feed and location line.
- HSTS is sent by GitHub Pages (`max-age=31556952`) but without `includeSubDomains`/
  `preload`, and that's not addable from this repo — GitHub Pages controls the header
  for custom domains with no repo-level override (would need GitHub Support or moving
  off Pages).
- Secret scanning + push protection enabled (GitHub default for public repos); no repo
  secrets configured — deploy workflow uses OIDC, not a stored token.
- `main` has no branch protection — low risk for a solo repo, but nothing stops a
  force-push/history rewrite. Ask before enabling if that changes.
- The `UPDATES_CSV_URL` sheet is intentionally public (it's just the post content shown
  on the page) — don't treat its exposure in `index.html` source as a leak. Only concern
  is if that same Google Sheet *file* ever gets other private tabs added and is published
  as "entire document" instead of a single sheet.
- `LOCATION_CSV_URL` (see Live clock & location above) is a known, accepted risk: it's a
  fully public, unauthenticated endpoint, and once the Location tab has data, anyone with
  that URL (visible in page source) can poll it for near-real-time whereabouts — no
  auth/rate-limit available at the Google Sheets publish-to-web layer. Considered and
  declined a delayed-write mitigation (publishing arrivals a couple hours late in the
  Apps Script) — don't re-raise this unless asked.
- Dependabot is disabled but irrelevant — no `package.json`/dependency manifest exists.
