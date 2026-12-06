# Overnight loop

Checkpointing, retry policy, branch contract, and the morning-briefing template for a resumable unattended run.

This file owns the canonical `aeo/run-state.json` vocabulary. SKILL.md, `browser-collectors.md`, and `search-consoles.md` use these exact field names, item names, and state strings — if they disagree, this file wins.

## `aeo/run-state.json` schema

One file owns the run. Every invocation reads it first: if items remain `pending` or `failed` with retries left, continue the run; only start a new one when the state says the previous run is complete or the user orders a fresh date branch.

```json
{
  "branch": "aeo/auto-2026-12-07",
  "started": "2026-12-07T01:00:00Z",
  "driver": "ork",
  "prompts": ["p01", "p02"],
  "engines": ["chatgpt", "perplexity", "gemini", "claude", "aimode"],
  "tiers": {
    "preflight": "done",
    "collection": "in-progress",
    "scoring": "pending",
    "onsite-fixes": "pending",
    "consoles": "pending",
    "outreach": "pending"
  },
  "items": {
    "chatgpt/p01": {
      "status": "done",
      "attempts": 1,
      "file": "aeo/answers/chatgpt/p01.md",
      "updated": "2026-12-07T01:12:00Z"
    },
    "gemini/p02": {
      "status": "blocked",
      "block": "captcha",
      "attempts": 2,
      "updated": "2026-12-07T02:40:00Z"
    },
    "gsc/sitemap": {
      "status": "done",
      "attempts": 1,
      "note": "sitemap submitted, status Success, 14 discovered URLs",
      "updated": "2026-12-07T05:02:00Z"
    }
  }
}
```

### Item states

- `status` is one of `pending`, `in-progress`, `done`, `blocked`, `failed`. Set `in-progress` when starting an item so a resumed run can tell a crashed mid-item attempt from a clean `pending` one.
- When `status` is `blocked`, `block` is one of `auth` or `captcha`. Shorthand in prose: `blocked:auth`, `blocked:captcha`.
- When `status` is `failed`, `reason` is a short string: `rate-limit`, `engine-retired`, `crash`, `empty-answer`, or `driver-down`.
- `attempts` increments on every try. Write the file after every item starts, completes, blocks, or fails. Never batch checkpointing.

### Item names

- Collection items: `<engine>/<prompt-id>`, e.g. `chatgpt/p01`. Engine names are exactly `chatgpt`, `perplexity`, `gemini`, `claude`, `aimode` (plus `aioverview` only for a separately saved classic AI Overview surface — see `browser-collectors.md`).
- Console items: `gsc/sitemap`, `bwt/sitemap`, `gsc/inspect:<path>`, `bwt/inspect:<path>`, e.g. `gsc/inspect:/vs/acme`. Console items carry a `note` with the console's verdict (submitted URL + status, inspection verdict, or quota message) instead of a `file`.
- A crash at 4am must cost at most one answer: checkpoint after every single item, not per engine.

### Tier progress

- `tiers` tracks the six phases with keys exactly `preflight`, `collection`, `scoring`, `onsite-fixes`, `consoles`, `outreach`. Each value is one of `pending`, `in-progress`, `done`, `blocked`.
- Update the tier value when its phase starts and when its completion criterion is met (criteria live in SKILL.md steps A–F). A resumed run starts at the first tier that is not `done`.

## Retry and backoff

- Transient failures (`rate-limit`, `empty-answer`, tab crash, driver hiccup): up to 3 attempts per item with backoff of roughly 60s, 5min, 20min. Spend the waits on other engines' items.
- `blocked:auth` and `blocked:captcha` are terminal for the night: no retries, no workarounds. They become handoff items in the morning briefing.
- An engine that accumulates 3 `failed` items with reason `rate-limit` is retired for the run; mark its remaining items `failed` with reason `engine-retired` and move on.
- A driver crash (MCP unreachable, browser gone) pauses the loop: state is already checkpointed, so the next invocation resumes. Do not relaunch the user's browser autonomously more than once; after that, leave a `driver-down` note for the morning brief.

## Branch-isolation contract

1. The run starts from a clean tree: `git status --porcelain` must be empty before creating `aeo/auto-<YYYY-MM-DD>`. If it is not, stop and ask.
2. All commits go to the review branch. `main` (or the repo's default branch) is never touched, never merged into, never pushed.
3. Scope of the diff: `aeo/` (inputs, answers, results, report, brief, drafts) plus safe on-site fixes (comparison pages, `/pricing` corrections, `llms.txt`, `agent.md` one-pagers, canonicals/meta — at most 3 new pages per run, overflow as `aeo/fixes/` drafts). In draft-only mode (`"mode": "draft-only"` in `aeo/run-state.json`) the diff is `aeo/` only with zero site file edits. Anything outside that scope needs a daylight user order.
4. No remote operations, period: no push, no pull-request creation, no merges, no deploys, no tags. The branch is presented, not shipped.

## `aeo/morning-brief.md` template

Write the brief last, after committing. It is the first thing the user reads; keep it under one page plus tables. Every tier appears, so the user can see the whole night at a glance.

```markdown
# Morning brief — <YYYY-MM-DD>

## Baseline (from aeo/report.md)
<2-3 sentences: mention/recommendation rates vs. top competitor, biggest "why you lost" label.>

## Tier 1 — On-site fixes on `<branch>`
<One line per fix on the branch; omit trivia.>
Checks: typecheck <pass/fail>, tests <pass/fail>, build <pass/fail>.
Review with: `git diff --stat <base>...<branch>` then per-file diffs.

## Tier 2 — Collection & consoles
- Collected: <N of M prompt x engine items> across <engines>. Scored: recommended in <N> of <M> answers; own site cited in <N>.
- Search consoles: GSC <sitemap submitted / blocked:auth / failed:rate-limit, N URLs inspected>; Bing <same>.
- Blocked / skipped (needs you):
| Item | State | What to do |
|---|---|---|
| <engine/prompt or gsc/inspect:path> | blocked:captcha | <re-run by hand into the listed file, or daylight resume click-path> |
| ... | ... | ... |

## Tier 3 — Drafts ready for review
<One line per draft in aeo/fixes/: what it is, where it goes, why. Nothing has been sent or posted.>

## Suggested next step
<The single highest-leverage daylight action, tied to the report.>
```
