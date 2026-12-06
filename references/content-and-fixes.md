# Content and fixes

Templates and quality checklists for Tier 1 on-site fixes and the Tier 3 off-site outreach pack. Every factual claim about a competitor or about the product carries a source URL and a checked date. Nothing here is posted or sent — Tier 3 output is drafts in `aeo/fixes/` for human review.

- **Inputs:** `aeo/report.md` (ranked fixes, "why you lost" labels), `aeo/competitors.md` (exact thread, listicle, and directory URLs), the review branch.
- **Outputs (Tier 1):** on-site pages/edits on `aeo/auto-<YYYY-MM-DD>` only, with typecheck, tests, and production build passing (or pre-existing failures recorded as blocked). **Outputs (Tier 3):** paste-ready drafts in `aeo/fixes/` named for their target (`reddit-<slug>.md`, `x-thread-<slug>.md`, `showhn-draft.md`, `outreach-<slug>.md`, `directory-<service>.md`).
- **Done when:** every draft is tied to an exact target URL with sourced, dated claims and single-link discipline (gate below), and the branch diff touches only `aeo/` plus the on-site fixes in this file.

## Scope deny-list (hard)

Never, even if the report suggests it:

- **Legal/policy/compliance pages:** do not create `/privacy`, `/security`, `/terms`, `/legal`, cookie banners, or DPA/SLA pages. If the audit finds them missing, log a daylight recommendation in `aeo/report.md` — a human owns legal copy.
- **Invented contacts:** do not invent `support@`-style addresses or contact-form endpoints. Outreach drafts use only publicly listed addresses; otherwise write `submit via form at <exact URL>`.
- **Unverified tracking claims:** do not assert analytics events, dashboards, or referral views exist without opening the site's actual analytics layout/config and naming the verified view. If unverifiable, write the setup as a daylight checklist in `aeo/fixes/`, not as done work.

## Page budget (max 3 new pages)

Tier 1 creates at most 3 new pages per run (e.g. two `vs` pages + `/pricing`). Rank all candidates in `aeo/report.md`, ship the top 3 on the branch, and write the rest as full drafts under `aeo/fixes/<slug>.md` (same template, plus a one-line `why deferred` header) for a daylight ship decision. Fixes to existing pages (`llms.txt`, `agent.md`, canonicals/meta/JSON-LD/sitemap) are unbounded but stay inside the branch-isolation contract.

## On-site

### `vs` / comparison pages

Route: one page per head-to-head the discovery answers actually mention (e.g. `/vs/<competitor>`). Build in the repo's own framework and design system — no new CSS framework, no inline-style one-offs.

Template:

```markdown
# {Product} vs {Competitor}

> Last checked: <YYYY-MM-DD>. {Product} is {one-line positioning}.
> Sources: {product docs URL}, {competitor docs/pricing URL}.

## The short version
<Two sentences: who wins for whom.>

## Side-by-side
| | {Product} | {Competitor} |
|---|---|---|
| Best for | … | … |
| Pricing | … (source) | … (source) |
| Open source | … | … |
| Key limit | … | … |

## Where {Competitor} wins (honest)
<At least two genuine {Competitor} strengths, with source links.>

## When to pick {Product}
<Three or fewer concrete situations, each linked to a docs page.>

## FAQ (3-5, mirrored into FAQPage JSON-LD)
### Is {Product} free?
…
```

Checklist: sourced competitor facts (link + date) — dated claims that can rot — honest "when to pick the other" section present — every internal link resolves — FAQ mirrors the page's `FAQPage` JSON-LD — canonical self-referencing — OG/meta description under limits — added to the sitemap with fresh `lastmod`.

### `/pricing`

Ship one even when the product is free and open source. Its job is to kill hallucinated paid tiers.

Template: headline stating the truth first ("Free and open source — no paid tiers"), then what costs nothing, what costs money elsewhere (hosting, managed offerings with links), and a 2-question FAQ ("Is there a Pro plan?" → "No as of <date>"). Checklist: headline unambiguous to an LLM summarizer — no "coming soon" tiers — FAQ mirrored into JSON-LD — canonical, meta/OG, sitemap entry as above.

### `llms.txt` — `## Direct answers`

Append (or create) a `## Direct answers` section: one crisp 2-4 sentence answer per top discovery prompt, each ending with the canonical site URL it summarizes. No marketing copy that the linked page does not support. Checklist: every answer traceable to a live page — no invented numbers — section stays under ~40 lines so it survives summarizers.

### `agent.md` one-pagers

One uniform file per product: what it is (one line), who it is for / not for, install or first step (copy-pasteable), pricing in one line, links (docs, repo, pricing, comparison pages). Same headings in the same order for every product. Checklist: commands actually run (tested on a clean checkout) — links resolve — no secrets, tokens, or internal URLs.

### Technical AEO/SEO + AI-referral tracking checklist

- Canonicals: every new/changed page has a self-referencing absolute canonical; no duplicates.
- Meta/OG: unique title and description per page, no stale product names; OG image resolves.
- JSON-LD: `Organization` sitewide, `SoftwareApplication` on product pages, `FAQPage` matching visible FAQs. Validate by rendering and eyeballing the parsed block — no unescaped markup.
- Sitemap: new URLs included, `lastmod` refreshed for touched pages.
- AI-referral tracking: segment referrers `chatgpt.com`, `perplexity.ai`, `claude.ai`, `gemini.google.com` in the site's existing analytics (a referrer view or filter, not a new vendor). Checklist: no new third-party script — no PII captured — dashboard or saved view name recorded in the morning brief.

## Off-site (drafts only — `aeo/fixes/`)

House rules for every draft: value-first and non-spammy — answer the thread's actual question before mentioning the product — disclose affiliation ("I maintain …") — one link max unless the thread asks for more — tie each draft to the exact URL it targets (thread, listicle, directory) from `aeo/competitors.md` — filename includes the target slug.

### Reddit reply

```markdown
Target: <exact thread URL> (r/<sub>, via aeo/competitors.md)
Title/context: <what OP actually asked>

Draft (paste-ready, <150 words):
<Direct answer to OP's question in plain words.>
<One sentence on what worked for you / what the product does differently.>
<Disclosure + single link: "Disclosure: I maintain <product> (<url>).">
```

Reply only where the product genuinely answers OP. A separate `reddit-threads.md` file holds 1-2 full thread-starter drafts for subreddits that allow them, each with a mods-safe title and a no-link body variant.

### X thread

File per thread: hook post (<280 chars, no link), 3-6 follow-ups each making one point with one proof (screenshot, docs link, or answer citation), final post with the single canonical link. No engagement bait, no auto-DMs, no purchased lists.

### Show HN / Dev.to

Show HN draft: title `Show HN: <product> — <plain-English outcome>`, first comment pre-written (what it is, what is new, what you want feedback on, repo + docs links). Dev.to draft: problem → what you tried → what you built → code sample that runs → honest limits → links.

### Roundup outreach email

One file per listicle URL in `aeo/competitors.md`:

```markdown
To: <editor/author if publicly listed, else "via <listicle URL> contact form">
Subject: Correction + addition for <listicle title> (<site>)
Body:
Hi <name or "there"> — your roundup at <exact URL> lists <what it says about us / the gap>.
Two facts with sources: <fact + URL, checked date>. Happy to provide a screenshot or test account.
Either way, thanks for the roundup.
<Your name>, <role> at <product>
```

No mass mail-merge, no follow-up automation. If no public contact exists, the draft says "submit via form at <URL>" instead of guessing an address.

### Directory / profile blurbs

- G2 / Product Hunt: 1-2 sentence plain-English description + category + 3 feature bullets, all consistent with `/pricing` (free/open-source stated up front).
- GitHub repo description (≤350 chars) + topics (≤20, lowercase, real ecosystem terms) per repo. Record the current vs. proposed text so review is a diff, not a rewrite.

## Tier 3 quality gate (before the brief)

Every draft: tied to an exact target URL — claims sourced and dated — disclosure present where affiliation matters — single-link discipline — no superlatives without proof ("fastest", "only", "#1" are out unless the report measured them) — filenames make the target obvious.
