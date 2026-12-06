# Browser collectors

Playbooks for collecting verbatim buyer-visible answers through the user's own signed-in browser session. Two drivers are supported: `ork` MCP (preferred) and `browse` MCP. Pick whichever is available at preflight and use it for the whole run so pacing and session state stay consistent.

- **Inputs:** `aeo/prompts.md` (prompt IDs and exact text), `aeo/run-state.json` (which `<engine>/<prompt-id>` items are `pending` or resumable; tier `collection`).
- **Outputs:** `aeo/answers/<engine>/<id>.md` files plus `aeo/run-state.json` items set to `done` (`file` + `attempts` + `updated`), `blocked` (`block: auth|captcha`), or `failed` (`reason`) per the schema in `overnight-loop.md`; tier `collection` set to `done` when finished.
- **Done when:** every planned item is `done` or terminally `blocked`/`failed`, and every `done` item has a matching verbatim file under `aeo/answers/`.

## Driver basics

- `ork`: manage tabs with `ork_tabs`, read and interact with `ork_page`, and prefer `ork_webmcp` typed tools wherever the target site exposes them over raw clicking.
- `browse`: navigate to the engine URL, snapshot before acting, and act on snapshot refs. Re-snapshot after every page-changing action.
- Never open more than one collection tab per engine at a time. Parallel engines are fine; parallel prompts on the same engine are not (sessions bleed across tabs).

## Clean-session hygiene (all engines)

1. Start from the engine's temporary / incognito / no-history mode while logged in:
   - ChatGPT: **Temporary Chat** (model picker menu). Confirm the temporary-chat indicator is visible before pasting.
   - Perplexity, Gemini, Claude: their incognito / no-history / temporary mode where offered; otherwise a fresh chat with history paused if the setting exists.
   - Google AI Mode: a fresh signed-out-profile-equivalent tab is not required, but use a new AI Mode session per prompt and record the mode used.
2. One prompt per fresh chat. Never chain two prompts in one conversation.
3. Paste the prompt text exactly as written in `aeo/prompts.md`. No preamble, no "you are an auditor" framing. Buyer-visible means buyer-phrased.
4. Wait for the answer to finish streaming (no typing indicator, stable DOM), then copy with the app's copy button where available so links survive.
5. Save verbatim to `aeo/answers/<engine>/<id>.md`: the full answer text, then a `Sources:` trailer listing every cited URL in the order cited. If the engine exposes no clickable citations, write `Sources: none exposed`. Strip only non-answer wrapper text about the run's own setup, noting what was removed in the file.
6. Record engine, date, and session mode in a one-line header at the top of the file, e.g. `<!-- engine: chatgpt, date: YYYY-MM-DD, mode: temporary-chat -->`.

## Per-engine notes

- **ChatGPT (Temporary Chat):** temporary chats do not appear in history; verify the indicator each time, as the mode can silently drop between sessions. If a login wall appears instead of the composer, set the item to `status: blocked`, `block: auth`.
- **Perplexity:** answers include inline numbered citations; expand any collapsed source strip before copying so all URLs are captured. Threads must be fresh (new thread per prompt).
- **Gemini:** activity/history settings vary; start each prompt in a new chat and do not reuse "pinned" conversations. Copy keeps links; fall back to reading the cited-cards row if the copy drops them.
- **Claude:** new conversation per prompt. Claude's cited sources appear as cards/pills; transcribe each linked URL into the `Sources:` trailer.
- **Google AI Mode:** use the AI Mode tab on google.com. Save the AI Mode answer to `aeo/answers/aimode/<id>.md`, and if a classic AI Overview also appears above normal results for the same query, save it separately under `aeo/answers/aioverview/<id>.md`. Note which surface each file came from in its header line.

## Pacing

- At least 20-30 seconds between prompts on the same engine; longer (60s+) if responses start slowing or showing interstitials.
- If an engine rate-limits, back off that engine for at least 20 minutes and continue with the others. Three `failed` items with reason `rate-limit` on one engine retires it for the run; mark its remaining items `failed` with reason `engine-retired`.
- Checkpoint `aeo/run-state.json` after every single item, not per engine. A crash at 4am must cost at most one answer.

## CAPTCHA, login, and handoff rules

These are hard guardrails, repeated here because this is where they trigger:

- On any CAPTCHA, challenge page, "unusual traffic" interstitial, or bot check: stop interacting with that engine immediately, set the current item to `status: blocked`, `block: captcha` (shorthand `blocked:captcha`), and continue with the other engines. Never attempt to solve, dismiss via automation tricks, or route around it.
- On a login wall, expired session, or paywall: set `status: blocked`, `block: auth` and continue. Never enter credentials, OTP codes, or payment details, and never write any secret to any file.
- Both blocks surface in `aeo/morning-brief.md` as human-handoff items with the exact prompt IDs, so the user can fill the gaps by hand in daylight.
