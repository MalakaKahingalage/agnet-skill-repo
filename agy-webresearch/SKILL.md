---
name: agy-webresearch
description: "Research any topic on the internet with Google Antigravity CLI (agy). Uses agy's native Google Search grounding first, then reads the best pages directly. WHEN: research a topic, look up news, prices, documentation, or technical references via agy. Fast model: Gemini 4 Hydrogen, medium effort."
version: 1.0.0
tags: [agy, antigravity, webresearch, google-search, research, delegation]
---

# agy-webresearch

How to hand web search and research work to Antigravity CLI (`agy`) —
Google's agent-first CLI, signed in with a Google AI Pro / Ultra
account — so the calling agent does coordination and verification,
not the searching itself.

Based on the `webresearch` skill in this repo (Brave / DuckDuckGo /
Mojeek fetching via `scripts/fetch.sh`), adapted for `agy`.
Verified against `agy` 1.5.25, Dec 2026.

## Core principle: hand over RESPONSIBILITY, not the task

Give `agy` the outcome, the definition of done, the constraints
and the context — not a step-by-step script. `agy` owns the
searching and its own verification; the calling agent owns
checking the outcome against live sources before reporting it.
Always hand it: outcome, done criteria, hard rules, context,
and what evidence to report back.

## Setup

- Binary: `~/.local/bin/agy`, installed with
  `curl -fsSL https://antigravity.google/cli/install.sh | bash`
- Login: Google AI Pro / Ultra subscription — not an API key.
  Sign in once interactively; the token lives at
  `~/.gemini/antigravity-cli/antigravity-oauth-token`.
  Default model is Gemini 4 Neon (High).
- **Research model: Gemini 4 Hydrogen, medium effort — fast.**
  Invoke with `--model gemini-4-hydrogen-medium --effort medium`.
  Hydrogen is the fast tier; medium effort keeps answers grounded
  without slow high-effort reasoning. Use Neon (High) only when
  a question needs deep reasoning, and say so.
- **Headless invocation:**
  ```
  cd <research-workspace>
  agy --model gemini-4-hydrogen-medium --effort medium -p "<brief>" < /dev/null
  ```
  `< /dev/null` matters: without it, print mode fails fast with
  "no controlling terminal". With it, it prints an OAuth URL and
  waits — but only when unauthenticated; once signed in it runs.
- **Permissions — the trap:** headless `agy -p` cannot prompt,
  so any tool needing permission is auto-denied and the run
  produces nothing. `~/.gemini/antigravity-cli/settings.json`
  needs:
  ```json
  {
    "permissions": {
      "allow": ["read_url(*)", "command(*)", "write_file(*)", "read_file(*)"]
    },
    "trustedWorkspaces": ["<your workspace path>"]
  }
  ```
  `command(*)` is broad but deliberate: `agy`'s web fetching
  goes through its command tool, and narrow rules (`curl`,
  `grep`…) did NOT cover it. `write_file(*)` was also required
  — despite docs saying writes inside the workspace are
  auto-allowed, a Hydrogen run was auto-denied on `write_file`
  until it was added. This is still safer than
  `--dangerously-skip-permissions`, which also auto-approves
  file edits, MCP and everything else. Only use that flag in a
  throwaway folder, never as the default.
- **No subagents in print mode:** if `agy` delegates to a
  background subagent, print mode exits with
  "root agent idle; waiting for 1 background task(s) to finish"
  and the output file is never written — the subagent dies with
  the run. Every research brief MUST say: "Do the work yourself
  in this turn. Do NOT spawn subagents or background tasks.
  Write the output file before finishing."
- **Sign-in quirk:** `agy -p` has a hard-coded 60s OAuth wait —
  too short to hand a link to a human. Sign in via interactive
  `agy` inside tmux (`tmux new-session -d -s agy-login`), which
  has no time limit; paste the authorisation code back into the
  waiting session with `tmux send-keys`.
- **Workspace:** a folder inside a trusted workspace, e.g.
  `~/workspace/agy-research/`. One output `.md` file per brief,
  named for the topic. Native-search runs take ~40s; runs that
  fall back to shell fetching take ~2 minutes.
- **Verification (calling agent, not agy):** verify every price,
  date and claim before reporting it — `agy` is a researcher,
  the caller is the checker. In testing, `agy`'s price check
  was exact and it flagged its own unverified items.

## Research method — native Google Search FIRST

Fetching pages one by one (`read_url_content` / curl via
`fetch.sh`) means each new domain is a permission prompt in
interactive use, and a deny in headless use unless allowed.

Fix: use `agy`'s **native Google Search grounding first**.
`agy` has built-in `search_web` and `read_url_content` tools.
Grounding is prompt-driven, NOT a flag: include "Use Google
Search" / "Use web search" in the prompt and the model uses it;
read-only web tools auto-run in `-p` mode without
`--dangerously-skip-permissions`. Verified Dec 2026: native
search took **39s** (vs ~122s via fetch.sh), facts correct, no
per-site approvals, no shell commands needed.

- **Step 1 — search_web:** "Use Google Search" to discover
  facts and sources. Fast, no approvals. Downside: citations
  come back as Google grounding redirect URLs
  (`vertexaisearch.cloud.google.com/grounding-api-redirect/…`),
  not clean direct URLs — `agy` itself flags this.
- **Step 2 — read_url_content on the 2–3 best pages only:**
  fetch full text and get clean direct URLs. Covered headless
  by `read_url(*)` in settings.json, so no prompts in headless
  runs. In interactive use (App/CLI TUI), the same rule applies
  if set — otherwise each new domain asks. For interactive use,
  set the Permission Preset to **Auto** (safe commands
  auto-proceed, risky ones still ask) instead of approving
  sites one by one.
- **Step 3 — fetch.sh fallback only:** use `scripts/fetch.sh`
  (Brave → DuckDuckGo → Mojeek, staggered 1–2s) only if native
  search is blocked, returns redirect-only links for a claim
  that needs a clean URL, or a page needs full-text extraction
  with bot detection. It goes through the `command` tool, so it
  needs `command(*)` allowed.
- **No `/websearch` or `/research` slash command exists**
  (checked official catalog Dec 2026). The closest slash
  command is **`/browser`** — sandboxed browser subagent for web
  research — but that is a subagent, and subagents die early in
  headless `-p` mode, so do NOT use `/browser` in headless
  briefs. It is fine for interactive use.
- **Autonomous:** start searching immediately. Do not ask for
  permission, which URLs to visit, or clarification unless the
  topic is completely ambiguous. If there is enough info to form
  a search query, just do it.
- **Fetching (fallback only):** `scripts/fetch.sh` — Chrome-UA
  curl + `extract.py` smart extraction, proxy optional via
  `RESEARCH_PROXY` env var. Unset = direct access.
  ```
  bash <skill-dir>/scripts/fetch.sh "https://example.com"
  ```
  Bot/CAPTCHA blocks are detected and reported by `extract.py`.
  Brave primary (max 2 per burst), DuckDuckGo fallback,
  Mojeek secondary fallback. Avoid Google via curl (CAPTCHA)
  and Bing via proxy (wrong language). Stagger 1–2s apart.

## Brief template (copy into the `-p` prompt)

```
Do web research and write the findings to <name>.md in this folder.
Do the work yourself in this turn. Do NOT spawn subagents or
background tasks. Write the output file before finishing.
Topic: <question, with dates / tickers / places spelled out>
Use Google Search (your built-in search_web tool) first — do NOT
run shell commands or curl for searching. Then use read_url_content
on the 2-3 best pages to get full text and clean direct URLs.
Only if that fails, use bash <skill-dir>/scripts/fetch.sh
(Brave search first, then DuckDuckGo, then Mojeek).
Use at least 2 independent sources. Give every fact with its
source URL and date. Say clearly what you could not verify.
Do not buy, trade, contact anyone, or change anything outside
this folder. Keep it under <N> words.
```

## When to use agy vs the calling agent directly

- `agy`: multi-source research, news roundups, price + news
  briefs, documentation lookups, anything needing several pages
  read and synthesised into a file.
- Calling agent directly: single quick lookup, live price/status
  check, anything where its own search + verification is faster
  than an `agy` run (native search ~40s, fetch.sh method ~2 min).
