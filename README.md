# auto-openaeo

Overnight, autonomous audits of how AI answers recommend your product. It runs while you sleep, then hands you a reviewable branch and a one-page morning briefing.

## Terms (read this first)

- **AEO (answer-engine optimization)** — the practice of making sure AI assistants mention, cite, and recommend your product correctly when buyers ask questions.
- **Jam's `openaeo`** — a free, MIT-licensed, one-time AEO audit skill by Jam ([wespreadjam/openaeo](https://github.com/wespreadjam/openaeo)). It builds the questions your buyers ask AI, collects answers engine by engine, scores mentions vs. citations vs. recommendations, and ranks the fixes. `auto-openaeo` is the unattended overnight runner on top of it. It never changes `openaeo`'s contract: same `aeo/` folder layout (`brand.json`, `prompts.md`, `answers/<engine>/<id>.md`, `results.json`, `site-check.json`, `report.md`, `fixes/`), same scripts, same report order.
- **`ork` / `browse` MCPs** — browser connectors that let your coding agent drive *your own already-signed-in browser session*. `ork` is preferred; `browse` is the fallback. Collection and search-console checks run through whichever one is available — never through a separate login, scraper, or API key.
- **The `aeo/` folder** — lives in the audited site's repo. It holds every input, answer, score, and draft in one place, so anything built for `openaeo` works here unchanged.

## The problem

A proper audit means pasting the same 25–30 buyer questions into five AI engines one by one, saving every verbatim answer, scoring who got recommended and why, checking Search Console coverage, fixing the site, and writing outreach — hours of copy-paste across browser tabs. And the resulting fix list usually sits in a doc nobody ships. `auto-openaeo` works the three tiers below unattended overnight, so the morning is a 5-minute review: read the brief, check the branch diff, fill any blocked gaps by hand.

## How it works: 3 tiers

| Tier | Where it runs | What it does |
|---|---|---|
| **Tier 1 — Ships to your branch** | `aeo/auto-<YYYY-MM-DD>` | Auto-implements low-risk, high-impact on-site wins: missing `vs` / comparison pages, `/pricing` (even when free, to kill hallucinated paid tiers), `## Direct answers` in `llms.txt`, uniform `agent.md` one-pagers, plus technical gaps (canonicals, meta/OG, JSON-LD, sitemap `lastmod`, AI-referral tracking). Verified with the repo's typecheck, tests, and production build. |
| **Tier 2 — Runs in your browser** | Your signed-in session via `ork` or `browse` MCP | Collects verbatim answers across ChatGPT (Temporary Chat), Perplexity, Gemini, Claude, and Google AI Mode; then runs Google Search Console + Bing Webmaster Tools checks (property status, sitemap submission, coverage errors, URL inspection / indexing requests for the new pages). Auth walls and CAPTCHAs become `blocked:auth` / `blocked:captcha` handoffs, never bypasses. |
| **Tier 3 — Drafts for your morning** | `aeo/fixes/` + `aeo/morning-brief.md` | Ready-to-paste Reddit replies and threads, X threads, Show HN / Dev.to drafts, roundup outreach emails tied to exact listicle URLs, and directory/profile blurbs (G2, Product Hunt, GitHub). Nothing is posted, sent, pushed, merged, or deployed — you review a 5-minute checklist over coffee. |

## Install

```bash
npx skills add system1970/auto-openaeo
```

Then install Jam's `openaeo` skill by following its repo instructions: <https://github.com/wespreadjam/openaeo>. Both skills must be loadable by your agent before a run.

## Kick it off overnight

`auto-openaeo` is built for **`/goal`** worker-evaluator loops (native in **Claude Code** and **Antigravity**, and available in **OpenCode** via `opencode-goal-plugin` or `opencode --auto`). Both resume cleanly from `aeo/run-state.json` if the night gets interrupted.

1. **Claude Code (`/goal`, primary):** start with your browser signed in, keep the machine awake, and run in auto-approve mode so 3am permission prompts don't stall the loop:

   ```bash
   # macOS (keep machine awake) — Linux: systemd-inhibit --what=idle:sleep claude
   caffeinate -i claude
   ```

   Then paste:

   ```text
   /goal Run an overnight AEO audit of yourdomain.com with auto-openaeo. Preflight the prompt list for my approval first, then work the three tiers unattended. Done when: aeo/run-state.json has all 6 tiers done (or explicitly marked blocked), aeo/report.md and aeo/morning-brief.md exist, and typecheck + tests + build exit 0 on branch aeo/auto-<YYYY-MM-DD>.
   ```

2. **OpenCode (`opencode --auto` / `/goal`):** run `opencode --auto` (with `opencode-goal-plugin` if using `/goal`), then paste the same `/goal` contract above (replace `yourdomain.com` with the domain you are auditing).
3. **Antigravity (`/goal`):** paste the exact same `/goal` contract in chat.

The prompt-list approval is the one daylight step that matters — a wrong prompt set wastes the night. In the morning, read `aeo/morning-brief.md`, review the `aeo/auto-<date>` branch diff, and fill any `blocked` gaps by hand.

## Prerequisites

Check all three before starting; the agent's preflight step verifies them again and stops if any fail:

- The `openaeo` skill installed and loadable (it owns the audit contract and scoring scripts). Install from <https://github.com/wespreadjam/openaeo>.
- One browser MCP connected: `ork` (preferred) or `browse`, with you already signed in to the engines you want measured. Search-console checks need signed-in Google Search Console / Bing Webmaster Tools access; without it those items are cleanly marked blocked, not skipped silently.
- A git working tree for the site being audited, with a clean tree (`git status --porcelain` prints nothing). The run creates the review branch from your current HEAD.

## Safety model

- **Branch-only.** All code lands in `aeo/` or on `aeo/auto-<YYYY-MM-DD>`. `main` is never touched.
- **No auto-publish.** No push, merge, deploy, public post, or sent email. Tier 3 output is drafts until a human acts.
- **No CAPTCHA bypass, no credential storage.** Challenge pages and bot gates pause that engine or console (`blocked:captcha`) for human handoff. Logins are never entered and secrets never written to files.
- **No invented numbers.** Every figure in the report traces to an answer file or a check that ran; every competitor claim carries a source URL and a checked date.
- **Scope deny-list.** No `/privacy`, `/security`, `/terms`, `/legal` pages; no invented emails or contact endpoints; no tracking/analytics claims without verifying the actual site config. Full rules live in `references/content-and-fixes.md`.
- **Page budget.** Tier 1 ships at most 3 new pages per run; extra ideas ship as drafts in `aeo/fixes/`.

## Draft-only mode

For unfamiliar repos or strict change control, order a draft-only run: all output lands under `aeo/` (`aeo/fixes/` proposals, zero site file edits; Tier 1 becomes drafts). State it up front in the `/goal` prompt ("run in draft-only mode"). The full mode contract lives in `SKILL.md` Guardrails.

## Bounded runs

Every `/goal` run needs a finite stop bound — a step count or wall-clock time (e.g. "stop by 06:00 UTC and write the brief from current state"). Unbounded overnight loops are banned: without a stop condition the agent retries blocked engines forever and creeps past its page budget.

## References

- `references/browser-collectors.md` — per-engine collection playbooks (inputs, pacing, handoff rules).
- `references/search-consoles.md` — Search Console / Webmaster Tools playbooks (item names, resume steps).
- `references/content-and-fixes.md` — on-site templates and off-site draft checklists.
- `references/overnight-loop.md` — the canonical `aeo/run-state.json` schema (item states, console items, tier progress), retry policy, and morning-brief template.

## License

MIT — see [LICENSE](LICENSE).
