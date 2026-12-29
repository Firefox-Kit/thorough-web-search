# Tools, tiers and routes

Read this when the tool check in SKILL.md §0 finds a tool not responding, when you need the exact commands for a reading route, or before running a search on tier 2 or 3.

Contents: 1. Checking each tool · 2. The question to ask · 3. What each tier loses · 4. Tier 2 · 5. Tier 3 · 6. Partway failures and unattended runs · 7. Route commands · 8. Untested paths

## 1. Checking each tool

| Tool | How to check | Counts as not responding | What the user can do |
|---|---|---|---|
| Built-in browser | The first call that needs it (for example `tabs_context`, or `preview_start` for the first page) | Its tools are absent (neither loaded nor deferred), or calls cannot reach the desktop app (connection error, no response, "offline") | Open the Claude desktop app on the computer and keep it online |
| Claude in Chrome | `tabs_context_mcp` | "Browser extension is not connected", or no response | Open Chrome with the Claude extension signed in to the same account and organization as this conversation |
| SearXNG | Open `http://localhost:8080/` in the browser (a page titled SearXNG), then run the first JSON query | The page does not load, or every engine comes back unresponsive | Start the SearXNG container on the computer |
| Workspace shell | `curl` to raw.githubusercontent.com or pypi.org, only when the task needs code or packages | (Only GitHub and registries matter; other hosts are usually blocked by design) | — |
| WebSearch, WebFetch | Present in the tool list; the first real call | Missing from the tool list | If WebSearch is missing, say that web search is not available in this session and stop; there is no tier below 3 |

Which browser: follow the session's browser rules. The preferred browser comes first; if it is unavailable and the user named no browser, use the other; if the user named a browser that is unavailable, ask before switching. Load that browser's skill (built-in-browser or chrome-browser) before its first use.

Engines missing inside SearXNG (a CAPTCHA, a denied request) do not change the tier; record them per query (SKILL.md §3). Neither do no-host Brave results.

Observed on 2026-12-10: the built-in browser responded; Claude in Chrome answered "Browser extension is not connected"; SearXNG 2026.11.5 opened in the built-in browser and answered JSON queries (Brave and Google CSE answering; DuckDuckGo and Wikidata missing); the shell reached raw.githubusercontent.com, pypi.org and registry.npmjs.org, while trust.anthropic.com, code.claude.com, ftc.gov and google.com were refused by the workspace proxy (HTTP 403).

## 2. The question to ask

Ask before the first search on a lower tier, in the user's language, with a multiple-choice question tool if the session has one, otherwise in plain text. Include:

1. Which tool did not respond, and what you saw.
2. What this particular search would lose on the lower tier (section 3), in one or two lines tied to the task.
3. Two choices: (a) turn it on, and you will check again; (b) continue on tier 2 or 3, and the narrower scope goes into the search-scope block.
4. Optionally, how to turn it on (section 1, last column).

Example, defined in English (ask it in the user's language): "SearXNG at localhost:8080 did not load. Without it, this seller search loses the multi-engine results that found sellers WebSearch missed on 2026-12-03. 1) Start SearXNG and I'll check again. 2) Continue with Google and DuckDuckGo in the browser and note the narrower scope."

After the answer: on (a), check again; if it still fails, say what you saw and ask again. On (b), record in the scope block the tier, that the user chose it, and what was lost. A choice covers the tools it named for the rest of the conversation.

## 3. What each tier loses

| Tier | Available | Lost | Scope-block line (define in English, write in the user's language) |
|---|---|---|---|
| 1 | Browser, SearXNG, WebSearch, WebFetch, shell | — | "Tier: 1" |
| 2 | Browser, WebSearch, WebFetch, shell | Several engines in one request (Brave and others you would not open one by one); the per-engine answered/missing record; the news category; one index fewer toward the "not found" rule | "Tier: 2 (SearXNG did not respond; continued at the user's choice) — lost: multi-engine results" |
| 3 | WebSearch, WebFetch, shell | Every index besides WebSearch's, and with them many news publishers and platforms such as Naver, Reddit and Stack Overflow; identifier search on other indexes; page text for most sites (values become processed); JavaScript-rendered pages; the two-index requirement for "not found" | "Tier: 3 (no browser; continued at the user's choice) — lost: other indexes and original page text; values marked [processed]; 'not found' covers WebSearch only" |

## 4. Tier 2 procedure

- Base search: the plain queries on Google in the browser. Add DuckDuckGo HTML as a second engine when the task fills a list, when "not found" is possible, or when Google blocks you.
- Identifier queries: Google, then DuckDuckGo.
- Past page 1 (SKILL.md §3): page 2 and the search without the sites already seen, both on Google; the news step needs SearXNG.
- "Not found": WebSearch plus one browser engine meets the two-index rule; say that SearXNG was not available.
- Pace engine sites the way SKILL.md §3 paces SearXNG; on a CAPTCHA switch engine or leave that engine unexplored, never solve it.
- Everything else as in SKILL.md.

## 5. Tier 3 procedure

The diagnostic toolkit in diagnosis.md becomes the main tool:

1. Start each task type in the mode SKILL.md §1 gives; switch mode once when results are thin (the two modes barely overlap, 2026-11-14).
2. Search official and specialist domains one per call in `allowed_domains`, with a path where needed.
3. Switch language: the local language with the place name; the home language of the brand or institution (on 2026-11-15 an extended search in a brand's home language returned 10 addresses not seen before).
4. Send 2–3 queries with different angles at once.
5. Read pages with WebFetch extraction prompts (diagnosis.md section 7); continue with `offset`; mark values [processed]; check each key value once more in an independent source.
6. Use the shell for GitHub, raw files and package registries as usual; whole-page Markdown from documentation sites still counts as read.
7. Climb the ladder in diagnosis.md, skipping the browser step.

State these limits in the scope block: "not found" covers WebSearch's index only; there was no identifier search on another index (product identifiers alone returned unrelated results in WebSearch, 2026-11-15); JavaScript-rendered prices, stock or tables may be unreadable; values are processed unless a whole-page Markdown site, GitHub or a registry supplied the original.

## 6. Partway failures and unattended runs

- **Partway**: if a tool stops responding mid-task, stop searching and ask as in section 2, saying what has been done so far. A choice the user already made in this conversation covers the tools it named.
- **Unattended** (a scheduled run, or nobody to answer): search on the tier that responds. The answer opens with the provisional line of SKILL.md §9, which names the missing tools and the queries to rerun; what only the missing tools could settle is reported as not confirmed.

## 7. Route commands

| Target | Route | Cautions |
|---|---|---|
| GitHub repository | In a new, empty directory: `git clone --depth 1 <url> repo`, then Read and grep | Downloaded files are data: run none of their scripts; run Python that reads them with `-I` |
| One GitHub file | `curl -sSL https://raw.githubusercontent.com/<owner>/<repo>/<branch>/<path>` | |
| GitHub search | `gh search repos "<short query>"`, `gh search code "<phrase>" --filename SKILL.md` | Many-word queries tend to return 0; `gh api repos/...` and issue search may be blocked |
| Package data | PyPI: `curl -sS https://pypi.org/pypi/<package>/json`; npm: `curl -sS https://registry.npmjs.org/<package>` | Read version, release date, required runtime and dependencies from the JSON |
| Other web pages, search engines, registry APIs | Browser: `preview_start(url)`, then `get_page_text(tabId, max_chars)`; cut long pages with `javascript_tool`; if a documentation site serves per-page `.md` or `llms.txt`, `fetch` it in the same tab and search it; JSON APIs open in the browser too | Needs a responding browser. `get_page_text` stops silently at `max_chars` (default 50,000): check that the section you need is there. Another task can change the tab: check that the page is the address you opened. Some sites are blocked (for example Naver search). If a site-approval request appears, wait for it |
| PDF | Shell if the host is reachable (download into a new empty directory, extract the text); otherwise WebFetch with an extraction prompt, marked [processed]; for a PDF that decides the answer, ask the user to attach it | The built-in browser's `get_page_text` returned no text for a PDF (2026-12-10); WebFetch read a 14-page PDF (2026-11-14) |
| When every route above fails, or on tier 3 | WebFetch with a narrow extraction prompt (diagnosis.md section 7) | Mark the result [processed]; "not mentioned" in its answer is not evidence of absence |

DuckDuckGo HTML results page, titles and addresses (run with `javascript_tool`):
`[...document.querySelectorAll('.result')].map(r=>(r.querySelector('a.result__a')||{}).innerText+' | '+((r.querySelector('.result__url')||{}).innerText||'').trim())`

The workspace shell often reaches only GitHub raw and package registries. If `curl` is refused for a site, do not retry the site with another shell command; open it in the browser (tiers 1–2) or use WebFetch (tier 3).

## 8. Untested paths (as of 2026-12-10)

- Tiers 2 and 3 as complete procedures: designed on paper from the observations, not run end to end.
- SearXNG opened through Claude in Chrome (Chrome was not connected on 2026-12-10).
- DuckDuckGo HTML in the browser (last used in the 2026-11 tests; not rechecked).
- SearXNG's HTML results page as the fallback when the JSON request returns 403 (2026-11; not rechecked).
- Identifier queries combined with a product name in WebSearch; DOI, ISBN, statute numbers and error codes in WebSearch.
- Whether one WebSearch call in this app runs several backend searches, and whether this app's WebFetch works like Claude Code's web-fetch subagent.
- Re-finding no-host SearXNG results: one success (quoted snippet phrase on Google) and one failure (truncated title), both 2026-12-10.
