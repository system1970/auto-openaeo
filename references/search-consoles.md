# Search consoles

`ork` / `browse` MCP playbooks for Google Search Console and Bing Webmaster Tools. Run these in the user's already-authenticated browser session as Tier 2b. Inspect **already-live** production URLs only; newly authored Tier 1 URLs that still live on the unpushed review branch go into the **Post-deploy indexing queue** in `aeo/morning-brief.md` instead of requesting indexing on 404s. Keep credentials, ownership-verification secrets, and CAPTCHA solutions out of all files.

- **Inputs:** already-live production URLs + newly authored Tier 1 branch paths (queued for post-deploy), production domain + sitemap URL, `aeo/run-state.json`.
- **Outputs:** run-state items `gsc/sitemap`, `bwt/sitemap`, `gsc/inspect:<path>`, `bwt/inspect:<path>` each set to `done` (with a `note` carrying the console's verdict) or terminally `blocked` (`block: auth|captcha`) / `failed` (`reason`) per the schema in `overnight-loop.md`; coverage notes in `aeo/fixes/gsc-coverage-notes.md` and `aeo/fixes/bwt-issues-notes.md`; tier `consoles` set to `done` when finished.
- **Done when:** every live console item is `done`, `blocked`, or `failed`, newly created branch URLs are listed in the morning brief's post-deploy indexing queue, and exact click-paths exist to resume each blocked item.

## Shared rules (both consoles)

- One console at a time, one URL inspection at a time. Consoles rate-limit aggressively; pace inspections at least 30 seconds apart.
- Never hardcode emails, passwords, tokens, or verification codes in any file, script, or draft. If a login wall, ownership challenge, or 2FA prompt appears, stop that console immediately, set the item to `status: blocked`, `block: auth`, and write exact resume steps for the morning brief.
- On any CAPTCHA, "unusual traffic" interstitial, or bot check: stop that console immediately, set `status: blocked`, `block: captcha`, and continue with the other console. No solving, no workarounds.
- Driver basics are the same as collection (see `browser-collectors.md`): `ork` manages tabs with its tab tools and prefers typed tools where the site exposes them; `browse` navigates, snapshots before acting, and acts on snapshot refs with a re-snapshot after every page change.
- Create one run-state item per sitemap submission and per inspected URL (`gsc/sitemap`, `bwt/sitemap`, `gsc/inspect:<path>`, `bwt/inspect:<path>`). Checkpoint after every item.

## Google Search Console (search.google.com/search-console)

Entry: `https://search.google.com/search-console`.

1. **Property status.** Open the console, select the property matching the audited domain (Domain property preferred, else the exact URL-prefix property). Confirm the property loads without an ownership-verification banner. If it demands verification, set the item to `status: blocked`, `block: auth` with the property string in the `note` and stop — do not attempt verification flows.
2. **Sitemaps.** Go to Indexing > Sitemaps. Check the currently submitted sitemap URL and its Last read / Status columns. If the sitemap is missing, erroring, or its Last read predates the Tier 1 changes, remove the stale entry only if the UI offers a safe remove-and-resubmit, then submit the canonical production sitemap URL (not a local file path). Record submitted URL, reported status, and discovered-URL count in the item's `note`.
3. **Coverage / Page indexing errors.** Open Indexing > Pages. Note any error or "couldn't fetch" rows affecting the new `vs` / `/pricing` paths or their parent sections, plus the top 3 errors by count overall. Copy the reason strings verbatim into `aeo/fixes/gsc-coverage-notes.md` (reasons only — no credentials, no exports of user lists).
4. **URL inspection + indexing request (already-live URLs only).** For each **already-live** production URL (such as existing product/docs pages or updated sitemaps), paste the production URL (not localhost or unpushed branch paths) into the top Inspect bar. Wait for the verdict. If verdict is "URL is not on Google", use Request indexing once per URL and record the confirmation (or quota/duplicate message) in the item's `note`. If the console says quota exceeded, mark remaining inspection items `failed` with reason `rate-limit` and retire GSC for the run. Space requests ≥30s apart; never re-request the same URL twice in one night. Queue newly created unpushed branch URLs in `aeo/morning-brief.md` under **Post-deploy indexing queue**.
5. **Handoff notes.** Anything blocked becomes a morning-brief row: property string, exact URL, state (`blocked:auth` / `blocked:captcha` / `failed` with reason), and the daylight resume step ("open GSC > property X > inspect URL Y").

## Bing Webmaster Tools (bing.com/webmasters)

Entry: `https://www.bing.com/webmasters` (also reachable via `https://bing.com/webmasters`).

1. **Site status.** Open the dashboard and select the audited site. Confirm ownership shows verified. If it asks to add or verify the site, set the item to `status: blocked`, `block: auth` with the site string in the `note` and stop — do not start verification (DNS, file upload, or meta-tag flows all touch production).
2. **Sitemaps.** Go to Sitemaps. Confirm the production sitemap is submitted and note its last-crawl state. Submit or resubmit it if missing or stale, then record URL, status, and timestamp in the item's `note`.
3. **URL Inspection / Submit (already-live URLs only).** Use URL Inspection (or URL Submission where the account exposes it) for **already-live** production URLs that changed or need re-crawling. Queue unpushed Tier 1 branch URLs in `aeo/morning-brief.md` under **Post-deploy indexing queue**. Submit at most the documented daily quota and never the same URL twice in one night. Record each submission verdict verbatim in the item's `note`; on quota messages, retire Bing for the run with remaining items `failed`, reason `rate-limit`.
4. **Site Scan / issues glance.** If the left nav exposes Site Scan or SEO issue reports, note the top errors touching the new pages (missing canonical, meta too long/short, structured-data errors) into `aeo/fixes/bwt-issues-notes.md` so Tier 1 fixes can be re-checked. Read-only: change no Bing-side settings.

## What goes where

- `aeo/run-state.json`: one item per sitemap submission and per inspected URL, `done` with the console's verdict in `note`, or terminally `blocked`/`failed`.
- `aeo/fixes/gsc-coverage-notes.md`, `aeo/fixes/bwt-issues-notes.md`: verbatim error reasons affecting the new pages (short, no dumps).
- `aeo/morning-brief.md`: which URLs were submitted for indexing, which consoles are pending human action, and the exact click-path to resume each blocked item.
