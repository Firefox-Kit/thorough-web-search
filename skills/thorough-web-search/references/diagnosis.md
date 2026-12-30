# Diagnosis toolkit: task types, thin results, WebFetch

Read this when planning a task type you have not handled before, when results are thin, off-target or failing, and before relying on WebFetch. On tier 3 (no browser) it is the main toolkit. Dated observations behind these rules are in observation-log.md; when the current session behaves differently, follow the current behavior and say so in the search-scope block.

Contents: 1. First moves per task type · 2. Tool facts · 3. Why results come back thin · 4. How to diagnose · 5. Symptom → cause → remedy · 6. The ladder · 7. WebFetch rules and prompts

## 1. First moves per task type

Choose the type once, in the plan. It sets the starting mode, the first moves and the stop rule, not a search count. If results show the type was wrong, switch once and say so in the scope block.

| Task type | Start mode | First moves | Stop rule (SKILL.md §1) |
|---|---|---|---|
| One current value or simple fact | standard | If you know the official domain, put it alone in `allowed_domains`; read the value and its date on that page | Single answer |
| Local or non-English information | standard | A local-language query with the place name, then the local official domain (with a path if needed) | Single answer, or list |
| Prices and stock | extended (session instructions seen 2026-11-15 and 2026-12-10; untested) | Seller and maker pages; read the price with its as-of date | Single answer per item, with date read and route |
| Finding sellers or stockists, candidates, tools, cases | extended for core queries | Ask for the country or language first when neither is named and the list differs by it (SKILL.md §2); product-name queries in several languages and both modes; identifier queries on other indexes; Google pages 1 to 3 in the browser, and one more look on a shop whose page opens without the product (SKILL.md §3) | List; for each seller, say whether the identifier was checked on its page |
| Recent events and announcements | extended | The announcing body's own text | Single answer; date read in the body |
| Niche specifications | extended | The maker's manual and spec pages | Single answer, or "the maker does not publish it" |
| Product reviews and recommendations | standard | Maker, test-lab and specialist-outlet domains, one per search; ranking pieces only for candidate names | List of candidates; per candidate, specs from the maker and judgments from an independent source |
| Multi-item comparisons, broad research | per sub-question | A query set per sub-question; a notes file | Per sub-question |
| Questions that may have no answer | as the matching type | First check whether the primary source carries the item at all | Not found (SKILL.md §5) |

A question about one current value (the current version, the current fare) is a simple fact check, not a recent event: on 2026-11-15 a current-version question ended after one standard search on the official domain and one fetch.

## 2. Tool facts

- **WebSearch** takes `query`, and in this app `mode` (standard; extended, more thorough and several times the cost), `allowed_domains` and `blocked_domains`. There is no parameter for region, language, date range, result count or next page (tool description, 2026-12-10). One search returned 5 to 25 results, not a fixed 10 (2026-11-14). In Claude Code one call may issue up to eight backend searches and the two domain lists cannot be combined (tools reference, read 2026-12-10).
- **WebFetch** takes `url` and `prompt` and returns a model's answer about the page, not the page. It is for addresses already in the conversation; an address recalled from memory or made by editing a seen one may need the user's approval or be rejected. Redirects to another host come back as the new address, not the page. The tool description says replies are cached for 15 minutes per address (2026-12-10), yet a reply on 2026-12-10 carried "retrieved_at: 2026-12-09 13:37 UTC (stored copy)". Addresses behind a sign-in fail. Claude Code's documentation (read 2026-12-10): one call reads the first 100,000 characters; the call asks servers for Markdown; `localhost` and hosts without a dot are refused.
- **Built-in browser** (`get_page_text`, `read_page`, `javascript_tool`, `request_access`): needs the desktop app open and online; `get_page_text` returns the visible text, without collapsed tabs or text inside images (2026-11-14), and returned nothing for a PDF (2026-12-10).

## 3. Why results come back thin or poor

Eight causes, often several at once.

1. **Index and engine.** WebSearch's index and ranking differ from Google's or Bing's, and Anthropic does not say which of its three web-search subprocessors serves which request or mode (subprocessor list, read 2026-12-10). Press reports in 2025-03 inferred a Brave index; one vendor's measurement in 2026-10 (one account, one day, 50 prompts) found standard and extended returning different sources (both as recorded 2026-11-15, not rechecked). A page another engine shows but WebSearch does not may still exist. A 2026-09 paper reported reddit.com and youtube.com absent from Claude's search results (as recorded 2026-11-15; not rechecked).
2. **Queries.** Long sentence-style queries, a wrong year, operators that do not behave as expected (`site:`, quotes), and re-searches that only reword.
3. **Region and language.** No region or language parameter; the query's language largely sets the results' language. Whether the engine defaults to US/English is unconfirmed.
4. **Mode and tool features.** Standard where extended fits; domain filters unused or misused; tool errors mistaken for thin results.
5. **Page access.** A fetch reply is a model's answer to your prompt, long pages are cut, and some fetches end in errors.
6. **Content quality.** Affiliate and SEO pieces, vendor-written comparisons, stale articles and copies of one article fill the top results (disclosure-signals.md).
7. **Search volume and behavior.** Too few searches, repeated searching on a question that has no answer, or stopping at the first answer-shaped article. Claude issued 1.80 queries per prompt on average in real use (arXiv 2609.19244, 102 donors; checked in the original by the user, 2026-12-09).
8. **Search decisions and source choice.** Answering from memory when a search is needed, searching the web for what is not on it, login walls, and the pull of popular domains.

## 4. How to diagnose

1. Remove duplicates: one article under different URL spellings, subdomains, mobile versions, reprints or translations counts once.
2. Count four things: results that address the question directly; primary or official sources; results with affiliate or mass-production signals; the most recent date written in a page body. Discard results that do not fit the question.
3. If the counts fall short, find the symptom below, apply one remedy, and count again. Change one thing per call, so you can tell what worked.
4. Two different adjustments in a row with no new source or fact count like two empty batches (SKILL.md §5).

## 5. Symptom → cause → remedy

| Symptom | Likely cause | Remedy |
|---|---|---|
| Results miss the topic, or none meets the conditions | Long or sentence-style query | Cut to a few keywords; apply the conditions while reading |
| One article or one site fills the results | Duplicate URLs; one domain dominating | Dedupe and recount. Put another source's domain in `allowed_domains`. Use `blocked_domains` only to remove that domain; do not expect better sources to fill the gap |
| No official or primary source | Index and ranking differences; popular-domain bias | Search again with the one official domain in `allowed_domains` (add a path if it mixes in other services) |
| A local question returns English or foreign results | Query language; no region parameter | A local-language query with the place name; the local official domain |
| "Near me" returns the wrong area | No location | Put the place in the query; ask the user if it is unknown |
| Old articles and values mixed in, or dates unclear | Stale articles, caches, wrong date labels | Extended for recent matters; take dates from the page body, not page age or a year in the title |
| Only rankings and buy links | Affiliate and SEO pieces on top | Search maker, test-lab and specialist domains one at a time; use ranking pieces only for candidate names |
| No user experience or community views | Platforms behind a login, or not reached by search | Take SKILL.md §3's page 2 and the search without the sites already seen (tiers 1–2); if they bring nothing, say so; use public forums and outlets that run their own tests; if the user is signed in to the platform in a browser, read that screen only with their consent |
| One site never appears | It may block search bots | Do not assert the cause; take the steps past page 1 in SKILL.md §3, or, when the user named the site, search it with `site:` on Google or SearXNG (tiers 1–2); otherwise use press releases or secondary sources; state the limit |
| A search call ends in an error | Both filters together, a refused domain, query length | Read the message and fix that cause; do not resend the call unchanged |
| `site:` or quotes return unrelated results in WebSearch | Operators not applied | Restrict with `allowed_domains`; use quotes on Google or SearXNG instead; open the page to check the phrase |
| Repeated searches return the same results | Rewording only | Build the next query from new terms, proper nouns or model names in the latest results; change the language or the mode |
| Answer-like values differ between sources | Another model's or item's value, guesses, old values | Check what each value refers to and its date, then look in the primary source; if it is not there, report "no confirmed value" |
| A niche spec does not turn up | Weak coverage of rare queries, or an unpublished value | Extended to find the maker's manual and spec page; if the maker's documents omit the item, report it as unpublished |
| An identifier-only search in WebSearch returns unrelated results | WebSearch did not match product identifiers (2026-11-15) | Search by name in WebSearch; run the identifier on Google, DuckDuckGo or SearXNG; confirm sameness by the identifier on the page |
| A page or seller that another engine shows is missing from WebSearch | Index differences; shops naming the product differently | Change the mode, then the query language; on tiers 1–2 open the other engine's results and navigate to the result to get its address; a WebSearch with that domain in `allowed_domains` (untested) |
| Fetched content lacks figures or conditions | The fetch reply is a summary | Open the page in the browser (tiers 1–2); otherwise fetch again with an extraction prompt naming the items |
| Later sections or tables are missing | A long page was cut | Continue from the offset in the coverage note; for `get_page_text`, raise `max_chars` or cut the page with `javascript_tool` |
| Prices, stock or tables are empty or partial | JavaScript rendering or collapsed tabs | Read with `get_page_text` in the browser (tiers 1–2), opening the tab if needed; otherwise find a static source for the same information |
| A fetch errors, or returns only a login screen | Often not knowable from the message | Record the message verbatim; move to another source; do not work around it. If it names a temporary or shared limit, open the page once more before answering (SKILL.md §5) |
| The user's own orders or internal documents are missing | Not on the public web | Connected connectors; otherwise name the connection needed |
| SearXNG lists an engine as unresponsive | CAPTCHA, rate limit, access denied (DuckDuckGo and Wikidata, 2026-12-03 to 12-10) | Record it; that index was not seen; open the engine's own site in the browser later (same limits) or leave the branch unexplored |
| SearXNG results with no host (`http:///go/v1/…`) | Brave-engine results arrive without a host (2026-12-03, 12-09, 12-10); no other field holds the address | Treat as leads; search a distinctive phrase from the snippet in quotes on Google and match the title (found the page once; the truncated title did not, 2026-12-10); several sites can share a phrase; never rebuild the address |
| Google result links are opaque (`google.com/goto?url=…`) | Google's results-page format (2026-12-10) | Navigate the tab to the link and read the address it lands on (a scripted click did not navigate) |
| A WebFetch reply notes "stored copy" with an earlier date | A cached copy (2026-12-10: retrieved the day before) | Treat the content as of that date; read changing values live in the browser |
| A PDF shows no text in the browser | The browser's text tools do not read the PDF viewer (2026-12-10) | Shell if the host is reachable; WebFetch extraction marked [processed]; ask the user to attach a decisive PDF |

## 6. The ladder

If no remedy is obvious, go down one step at a time, cheapest first.

1. Dedupe and judge on unique articles only.
2. Shorten the query to keywords, or build it from terms in the latest results.
3. If you used a filter or an operator, drop it and search again.
4. Change the query language or add a place name; the home language of the brand or institution is a candidate.
5. Search official and specialist domains one at a time in `allowed_domains`.
6. Switch mode once, standard to extended or the reverse (they barely overlap, 2026-11-14).
7. Send 2–3 queries with different angles at once.
8. Other indexes: Google or DuckDuckGo in the browser, SearXNG (tiers 1–2; already part of the base search there, so aim them at the specific gap and go past page 1 as in SKILL.md §3). Skip on tier 3.
9. If still short, stop and report what was and was not found.

## 7. WebFetch rules and prompts

- Fetch addresses exactly as they appeared in search results or the user's message. Do not retry a rejected guessed or edited address. If the reply reports a redirect to another host, call again with that address.
- Ask for extraction, not a summary: name the sections, tables or items, ask for them verbatim with their section, and add "if it is not there, write 'none'". On 2026-11-14 a summary prompt returned prices for 6 of 16 products; a prompt to copy every table and figure verbatim, writing "none" if absent, returned all 16. Asked for a table outside the processed span, the tool answered "none" rather than inventing one (2026-11-14).
- Treat the reply as processed. "Copy it verbatim" was honored in 3 of 7 calls; 3 were refused and came back summarized, restructured or translated, each saying so; 1 was "none" (2026-11-14). Check the start of the reply for such a statement, never put its wording in quotation marks as the original, and cite the address you called (one reply named a different address, 2026-11-14).
- A partial-coverage note ("covers characters 0 to 100000 of this page's 304275 characters. Next offset: 100000.", 2026-11-14) means you read part of the page. Continue with that `offset` if what you need is missing; "none" under such a note means absent from that span only. If you did not read to the end, say so.
- When a number or date must be confirmed from the page and a browser responds, read the visible text with `get_page_text` instead. If WebFetch and the browser disagree, give both values with the date and route (5 of 16 prices differed minutes apart, 2026-11-14). Without a browser, keep the value [processed] and check once more that it appears in another source.
- If a fetch ends in an error, record the message verbatim and move to another source; if it gives no cause (INVALID_URL on a top-ranked result, 2026-11-14), do not write that the site blocked it. If the tool itself is unavailable (a five-hour usage-limit message, 2026-11-15), do not repeat the call; keep the values you could not confirm at excerpt level and say why in the scope block.
- A raw-text address can still come back as an answer rather than the raw text (a `.rst.txt` file, 2026-11-14); only a reply that is plainly the page's whole Markdown counts as read (SKILL.md §6).

Prompt templates (write the prompt in the page's language or in English):

- Values: "Copy verbatim the sentences or table rows that give <item>, with the heading of the section each is under. If it is not on the page, write 'none'."
- Tables: "Copy every table about <topic> verbatim, row by row, with its heading. If there is none, write 'none'."
- Reviews and rankings: "Copy verbatim any advertising, sponsorship, affiliate or commission disclosure, and say where it appears (top, bottom, next to links). Give the publication date, the update date and the 'as of' date of any prices. Write 'none' for each that is absent."
- Long pages: the same prompt with `offset` set to the value in the coverage note.
