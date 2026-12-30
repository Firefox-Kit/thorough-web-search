# Observation log and dated sources

The rules in SKILL.md rest on the documents and observations below. Observations are single runs at one point in time, not laws: if the current session behaves differently, follow the current behavior and say so in the search-scope block. Where a tool's current description differs from what is written here, the current description wins. Entries marked "maintainer, 2026-12-09" were checked in the original by the skill's maintainer on that date and not re-read in this revision unless also dated 2026-12-10. Case subjects (products, places, services) are described generically; counts, dates and tool behavior are as observed.

Contents: A. Documents · B. Tool observations by date · C. Cases (2026-11-14 and 2026-11-15) · D. Unverified claims kept for reference

## A. Documents

| Read | Source | Relevant content |
|---|---|---|
| 2026-12-10 (also maintainer, 2026-12-09) | Anthropic Trust Center, subprocessors (trust.anthropic.com/subprocessors), read in the browser | Under "Web Search": Brave Search (all products); TurboPuffer and Parallel Web Systems, Inc. (all products except Claude for Government). The list does not say which provider serves which mode or request. The list view shows no dates; addition dates in secondary write-ups (Brave 2025-03-19, TurboPuffer 2026-05-06, Parallel 2026-10-15, as recorded 2026-11-15) are unverified |
| 2026-12-10 (also maintainer, 2026-12-09) | Claude Code tools reference (code.claude.com/docs/en/tools-reference), whole Markdown via WebFetch | For most pages Claude does not see the full text; a separate model call reads the page and returns an answer; replies can leave out what Claude did not ask about. The web-fetch subagent reads pages up to about 48,000 characters in full; WebFetch reads the first 100,000. WebFetch reuses a copy of a page for 15 minutes, asks servers for Markdown, refuses `localhost` and hosts without a dot, and returns a new address instead of content on a cross-host redirect. WebSearch may issue up to eight backend searches per call; `allowed_domains` and `blocked_domains` cannot be combined. The page does not contain the word "lossy". All of this describes Claude Code; whether this app's tools behave the same is unverified |
| maintainer, 2026-12-09 | Zyte blog post | "Lossy by design" is the post's title wording, not Anthropic documentation |
| 2026-12-10 | Claude API web search tool documentation (platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool.md), read in the browser | `max_uses`: "Single-fact queries typically use 1–3 searches; comparative or multientity research can use 10 or more. Failed searches count against the limit." |
| maintainer, 2026-12-09 | arXiv 2601.05503 | Short-answer QA with a Wikipedia retriever by default: raising o4-mini's maximum searches from 0 to 19 flattened accuracy at around 7 searches, while accuracy at abstaining on questions without an answer kept falling. Under real web search, accuracy was highest but abstention low |
| maintainer, 2026-12-09 (abstract only) | arXiv 2608.01913 | Diagnosis of long-horizon search agents: accuracy matches the cumulative recall of evidence better than the number of searches; proposes stopping once sufficient evidence is secured |
| maintainer, 2026-12-09 | arXiv 2609.19244 | Claude's real-world search: 1.80 queries per prompt on average (102 donors) |
| 2026-12-10 | law.go.kr: 추천ㆍ보증 등에 관한 표시ㆍ광고 심사지침, 예규 제499호 (시행 2026-06-01) and 제473호 (시행 2024-12-01) | See disclosure-signals.md |
| 2026-12-10 | caa.go.jp: ステルスマーケティングに関するQ&A (read); 運用基準 PDF (WebFetch, processed) | See disclosure-signals.md |
| 2026-12-10 | ftc.gov: Endorsement Guides FAQ (read); eCFR 16 CFR Part 255 (search excerpt) | See disclosure-signals.md |
| 2026-12-10 | Bevendorff et al., ECIR 2024 (abstract, excerpt) | See disclosure-signals.md |

## B. Tool observations by date

### 2026-11-13 to 2026-11-15 (from web-search-improver; Claude app cloud session; Korean prompts, so "none" stood for "없음")

WebSearch (28 searches on 2026-11-14 unless dated otherwise):
- One search returned 5 to 25 results, not a fixed 10.
- In at least 11 of the 23 searches that returned results, the same article appeared twice or more under different URLs.
- `allowed_domains` returned only the listed domains in all 4 accepted calls, subdomains included, and accepted a domain with a path (`example.org/kr` form). On 2026-11-15 a domain alone mixed in the same organization's other services, and adding the path put the wanted page first (one run).
- A call with both filters was rejected (again on 2026-11-15).
- `allowed_domains` with reddit.com or naver.com failed with PROXY_REJECTED (HTTP 400) in all 4 calls, and again once each on 2026-11-15.
- Despite "US-only" in the tool description, Korean and Japanese queries returned normal results.
- `site:` did not restrict the domain (1 of 9 results), and quotes did not force an exact match: a quoted phrase that exists nowhere still returned 9 loose matches.
- "Page age" appeared only on extended results and on domain-filtered standard results, and only on some. A page with page age 1,969 days held the current value; an article titled "2026" had page age 1,047 days.
- For the same query, standard and extended shared 0 to 1 URLs; 3 of 10 in one product search on 2026-11-15.
- On 2026-11-15 a search on a maker part number alone and one on a barcode number alone returned only unrelated results (19 and 10), though both identifiers were visible in snippets of the product-name search.
- Long query with every condition raised the result count, and no result covered all the conditions. Korean queries returned only Korean results in all 6 searches; the same question in English returned 0 Korean domains in 25 results. Extended raised results covering a recent announcement from 3 of 10 to 10 of 10, but on a common recommendation query it added unrelated and affiliate results.

WebFetch (10 fetches on 2026-11-14 unless dated otherwise):
- One call handled 100,000 characters. Longer pages carried a note such as "covers characters 0 to 100000 of this page's 304275 characters. Next offset: 100000.", and passing that `offset` read the next span, which returned the 17 rows of a table the first call could not reach.
- Asked for a table outside the processed span, it answered "none" and did not invent one.
- "Copy it verbatim" was honored in 3 of the 7 calls that returned results; 3 were refused and summarized, restructured or translated, each saying so in the answer; 1 was "none".
- A 14-page PDF was read. A raw-text URL (.rst.txt) also came back as an answer, not as the raw text.
- One fetch of a top-ranked search result ended in INVALID_URL; the message did not say whether the page was blocked, removed or redirected.
- One summary named a different address from the one fetched as the page's location.
- On 2026-11-15 one fetch ended in a usage-limit error (a 5-hour limit message); the next search worked.
- A summary prompt returned prices for 6 of 16 products; an extraction prompt returned list price, sale price and discount for all 16.

Built-in browser (2026-11-14 to 15):
- `get_page_text` was the only route that showed page text directly; content inside collapsed tabs, and text inside images, was not in it. `read_page` and `request_access` were not called then.
- On 2026-11-15 another engine's results page, searched by part number, showed 4 sellers that 5 WebSearch searches had not returned, one listing the product under another name. The page showed shortened addresses and its links were the engine's redirect URLs, so the full page URL was not obtained then (see 2026-12-10 for a working way).

### 2026-11 (thorough-web-search tests)

- One seller's product page was missing from WebSearch, first on Google for its part number, and on SearXNG found only by the DuckDuckGo engine, in the seller's other-language edition.
- SearXNG's Google engine returned results different from google.com.
- At 3-second spacing, Brave dropped out of SearXNG from the fifth query; engines can stay out for an hour or more after quick repeats.
- Extended returned 4 sellers that standard had not, for the same query.
- WebFetch refused verbatim requests or returned only short quotes.
- `site:` inside a query was sometimes not enforced; reddit.com was refused in `allowed_domains`.

### 2026-12-03 (lowest-price seller search for one product, from a conversation summary)

- About 35 queries; sellers missing from WebSearch were found through Google in the browser and through SearXNG; ASIN identifier queries worked on Google.
- SearXNG: Brave results with no host in their addresses; the DuckDuckGo engine hit a CAPTCHA.

### 2026-12-09 (maintainer's checks)

- WebFetch returned the whole Markdown of a code.claude.com page (about 100,000 characters, not cut); a platform.claude.com page came back in answer form.
- One SearXNG test query: 18 of 50 results had no host (`http:///go/v1/…`) and the original URL could not be recovered; every confirmed example came from the Brave engine. Wikidata: access denied.

### 2026-12-10 (this revision)

- Tool check: the built-in browser responded; Claude in Chrome answered "Browser extension is not connected"; SearXNG 2026.11.5+3e95f6cd2 opened in the built-in browser. After the searches had finished, the built-in browser's tools disappeared from the session's tool list (not investigated); a tool can drop out mid-task.
- SearXNG, two queries (Korean, Japanese): 40 results each, 20 with no host each, all from Brave; unresponsive: DuckDuckGo (CAPTCHA) and Wikidata (access denied); answering engines: Brave and Google CSE. A no-host result's other fields (title, content, thumbnail, publishedDate, engines, parsed_url with an empty host) hold no page address.
- Re-finding a no-host result: a Google search of its truncated title did not find it in the top 6; a Google search of a quoted phrase from its snippet found it (title matched), and the same phrase appeared on six sites.
- Google results in the built-in browser: links were `google.com/goto?url=…` redirects and the cite line showed a breadcrumb; navigating the tab to the link reached the page; a scripted click did not navigate.
- WebSearch: a quoted Korean phrase returned only unrelated results; the same quoted query on Google found the exact pages (the 2024 text of the KFTC guideline on law.go.kr).
- WebFetch: code.claude.com's tools reference came back whole (99,571 characters, no coverage note); a platform.claude.com page came back as a concise answer ("Your two instructions conflict … so I've gone with the concise version"); a caa.go.jp PDF came back as an extraction carrying "retrieved_at: 2026-12-09 13:37 UTC (stored copy)".
- Built-in browser: `get_page_text` returned no text for a PDF.
- Workspace shell: raw.githubusercontent.com, pypi.org and registry.npmjs.org reachable; trust.anthropic.com, code.claude.com, ftc.gov and google.com refused by the workspace proxy (HTTP 403).
- Session instructions again said to start prices and availability, recent events, niche facts and multi-step research on extended.

### 2026-12-27 (Claude app cloud session, linked to the desktop app)

- WebSearch results were titles and addresses only, with no text.
- `allowed_domains` refused some sites with an error; tistory returned nothing without one. None of the 82 links from 6 searches was on a refused site, and nothing in the results said so. Refused or empty: yna, chosun, joongang, donga, hani, reuters, apnews, bbc, nytimes, wsj, naver, reddit, stackoverflow, tistory.
- `site:` searches on Google and SearXNG found pages on nine of those sites (2 to 20 each). Of the seven opened in the built-in browser, Reuters and Tistory opened, Yonhap, Chosun and the New York Times needed the user's own request, and Naver blogs and Reddit were blocked.
- SearXNG's Google engine stopped after about eight `site:` queries in a row.

### 2026-12-29 (why sites are missing from WebSearch)

- A different index is not the only reason: at least Reuters, Stack Overflow and Tistory tell Anthropic's search crawler to stay out. Anthropic's help page says that disabling Claude-SearchBot keeps a site from being indexed (support.claude.com, article 8896518, read 2026-12-29).
- robots.txt read the same day: Reuters allows named bots, Googlebot and OAI-SearchBot among them, and refuses all others; Stack Overflow refuses every bot; Tistory (checked on notice.tistory.com) refuses ClaudeBot, Claude-SearchBot and Claude-User by name.
- The Korean newspapers, AP and BBC were not checked: the built-in browser opens them only at the user's request. That they block for the same reason is an inference.
- YouTube is not refused. It appeared in none of 259 searches without a domain filter, but both searches limited to youtube.com returned 10 pages each, so its absence is a matter of ranking.

### 2026-12-29 (why SKILL.md §3 looks past page 1 instead of listing sites)

- `allowed_domains` with 40 more sites: 6 refused, all press (ft, mk, kbs, theguardian, economist, asahi). Merged with two public records of the same error (ossama.is/writing/search, 2026-04-29; mdegans/agora-agents pull request 380, 2026-11-18), the list has 72 addresses, 63 of them press. Those found only in the records were not retested, and one of them, forbes.com, did appear in a WebSearch result on 2026-12-27.
- Thirteen plain queries on SearXNG in two rounds, counting refused outlets that page 1 had not shown. Page 2 added some in 11 of 13 (all nine news queries, two of the four on developer errors and user experience), the news category in 5 of 8, the search without the first six hosts in 6 of 8. Each found outlets the others had missed. Page 1 already showed at least one such outlet for most queries.
- The Q&A category added no new site in 2 of 2 developer errors, because page 1 already showed Stack Overflow, so SKILL.md leaves it out.
- Three searches without the first six hosts ran while SearXNG's Google engine was unresponsive: two brought nothing, the third still found the New York Times. One of the two, repeated on Google, showed two Tistory pages that page 1 had lacked.
- Headlines of 10 articles from outlets that WebSearch leaves out, searched in WebSearch: 8 led to another outlet's report of the same event or a credited copy (Reuters text in The Star, AP text at PBS, Yonhap on Daum). The six of these that were opened all loaded. One exclusive had no other report, and one turned up only as a community repost, which does not count. Two more WebSearch links (AOL, ABC News) led to missing pages.

### 2026-12-27 to 12-30 (tests behind version 1.1.0)

Small tests on one model, mostly on made-up pages with known answers: evidence for these wordings, not a measure of the skill's general effect.

- An instruction was followed more often as an output line or a stop condition than as a plain rule: exceptions found but left out were named in 1 of 5 answers with a rule and 5 of 5 with an output line (0 of 5 with neither); putting exceptions and items on one line lost the exceptions again once other edits were added.
- A query for the end or replacement of the thing asked about: 12 of 43 answers noticed the change before, 39 of 39 once the stop rule required it.
- Opening a page once more after a temporary limit: 8 of 18 answers had the current value before, 6 of 6 after. One run of three then also resent a search that had hit a limit, so the rule now covers pages only.
- Unattended runs without a browser: none searched before; all searched after, and the first line marked the answer as provisional.
- Steps past page 1 against the earlier draft's list of 14 sites (2026-12-29). Seven questions written for this change, with the answer on page 2 or 3 or on a page the browser refused: found in 3 of 35 runs with the list, 34 of 35 with the steps, at 10.5 and 11.9 searches per run. Three questions whose answer sat on a listed site: 9 of 9 with both. Three questions that page 1 settles: 5.2 searches with both.
- The place of a rule matters. The headline search for a refused news page, written as a paragraph of its own in SKILL.md §3, cut the runs that opened an archived copy of a changed or deleted page from 18 of 24 to 9 of 24; as one sentence in §6 it kept its effect and left them at 21 of 24.
- Shops that moved a product page (2026-12-30). WebSearch kept the old address of one shop's product after the shop had changed it; the old address opened with a load error and the product was still on sale at a new one. The shop's own search and a Google `site:` search found it, a DuckDuckGo `site:` search did not, and the shop's search box appeared only after a click on the search bar. In a replay with made-up shops, the new page was found for 0 of 50 moved products before the "look once more on that shop" sentence and for 44 of 50 with it, at about the same number of searches (31 and 29 per run) and the same time (65 and 68 seconds). In the other 6 the old address was never opened. No answer called a discontinued product available, and no blocked shop was tried again.
- On the live web the same sentence found moved pages at two shops in 4 of 4 runs, but in the widest searches the agent sometimes noted the error and did not look again: the shop that started the test was found in 1 of 11 runs, before and after the wording together. Of three later runs, the two limited to a country found it and the one without a country did not (next entry).
- Asking for a country or language before a list that differs by it (2026-12-30). With the sentences in SKILL.md §2, the question came in 21 of 21 requests without a country (3 of 21 before) and in 6 of 6 for a list of receipt-scanning apps, which some users may find needless. It came in 0 of 24 list requests that named a place, a language or "any country", 0 of 6 that said "overseas", and 0 of 39 others (open-source tools, papers and libraries, short facts, comparisons, unattended runs).
  - Replay with three products, averages. Answer "the maker's home country": 18 of its 25 sellers named against 11 without the question, in 56 against 84 seconds (18 runs each; on one product between 17 and 57 of 57, depending on how far SearXNG was paged). "Anywhere" or "you decide": 58 of 92 sellers against 40, in 114 seconds (18 runs). "Shops I can order from in Korea": no gain, 17 of 36 against 18 (9 runs). "Shops in English": a loss, 24 of 129 against 45 (3 runs). The time the user takes to answer is not counted.
  - Not asking and searching in at least five languages instead: 67 of 92 sellers and 17 of 25 in the home country, in 128 seconds (18 runs). The user chose the question.
  - Live web, one product, one run each, with an earlier and longer wording: the answer "Spain" led to 46 Spanish shops, against 29 to 38 in four searches without a country. The shop that started the test was found in all three searches limited to a country (one of them limited by the request itself) and in none of the four others.
  - That longer wording, a paragraph in §0, cut the use of archived copies of changed pages to 58 of 96 runs. The shorter one in §2 left it at 91 of 96 (79 without the question).
- More examples for that question (2026-12-30). Google Trends' search categories (25 fields, 275 different entries one level below them) were reviewed for lists that differ by country, and eight kinds were added to the sentence in SKILL.md §2: financial products, grants, property listings, medicines, films now showing, car models on sale, public holidays, rules. First replies to Korean requests, two runs each: of 50 list requests that name no country, 45 were asked about first in both runs, against 27 with the shorter list of examples. In 43 requests that should not be asked about (a named place or language, single facts, comparisons, open-source tools, papers, unattended runs, lists that do not vary), none was, with either wording (86 runs each).
  - It also asks before recommending a product to buy (robot vacuum, car seat, sunscreen), which the shorter list did not. A version that left product recommendations out asked first in 38 of 50. The user chose the wider one.
  - Still searched at once: national certification exams, types of middle school, vegetables for a balcony, today's news, papers for renewing a driving licence.
  - Earlier questions run again gave the same results: 30 questions once each, and answers past page 1 in 26 of 26 runs. Archived copies of changed pages were used in 87 of 96 runs (91 with the shorter list). For the replay product with the most sellers, the answer "the maker's home country" named 38 of its 57 sellers on average, against 35 with the shorter list (32 runs each). Batch averages (16 runs) for one wording were as far apart as 30 and 47: a run usually either pages SearXNG to page 10 or so and names nearly all of them, or stops at page 2 with about 20 (61 of 64 runs).
- Google pages 2 and 3 for a seller list: a small gain only (93% of the sellers named without the rule, 94% and 96% with two wordings of it, 9 replay runs each), and page numbers move (5 of 15 sellers on pages 1 to 3 changed within a day). Google asked for a sign-in from page 4, and showed a CAPTCHA after many searches in a short time.
- Side effects need two batches. A sentence at the end of the seller paragraph ("a block page, CAPTCHA, login wall or country block stays closed: do not try this there") seemed to cut the use of archived copies of changed pages from 40 to 33 of 48 runs. Run again side by side, it was 37 and 43 of 48, so 77 and 76 of 96 in all: no effect. The sentence stays out because §6 already says it. With the seller paragraph as committed, 79 of 96. Ending its offer with "or in one country or language" instead gave 21 and 19 of 48 (40 of 96), so that wording was not used.
- Tested without a clear gain, so not added: a search budget per subagent, a line telling Claude to reopen the skill after compaction, a rule to check each citation again, and an archive.org route (the built-in browser opens it only at the user's request).

## C. Cases (2026-11-14 and 2026-11-15)

- 2026-11-14, a Korean city's public-transit adult base fare: 0 operator pages in 4 unfiltered searches, 7 with the operator's domain in `allowed_domains`. The first line of the top snippet was a different fare category. In the English search the operator's official English page showed an old value. Extended included one post with a wrong value.
- 2026-11-14, recommendations in one home-appliance category: 4 affiliate or mass-produced pieces in the standard top 10, 6 with extended. Blocking two domains took them to 0, but the whole result set changed and such pieces were still 6. Four maker and test-lab domains in one call gave one maker 9 of 10. The one independent lab test found by setting lab domains covered models about ten years old.
- 2026-11-14, the same question in English and Japanese: English returned 25 English results and 0 Korean domains; Japanese returned 9 Japanese sites of 9. Adding loc:kr or lang:ja changed region and language, but recommendation and comparison pieces fell from 8 of 10 to 4.
- 2026-11-14, a battery capacity the maker does not publish: neither mode found a confirmed value. The answer-like values belonged to the previous model, a compatible replacement part or a bundled accessory, or were guesses. The maker's manual PDF had no such item.
- 2026-11-14, a recent jobs report (no year in the query): standard's 17 results spanned 2017 to 2026 and the top one was from 2018. All 10 extended results covered that release, including the statistics agency's original.
- 2026-11-14, "2026" added to a query: results rose from 9 to 18, but the most recent result moved earlier, from 2026-10-21 to 2026-08-13.
- 2026-11-14, one Korean ranking article: on-screen update date 2026.08.13, metadata publication date 2026-04-30, price table "as of January 2025". Both disclosures sat at the end of the body and neither was in the snippet.
- 2026-11-14, a price-comparison list of 16 products: WebFetch-extracted and browser values matched for 11 and differed for 5, minutes apart; cause not established.
- 2026-11-14, a travel-fare page for one route: WebFetch returned deals from collapsed tabs and lowest fares by class but dropped the schedule times. The browser showed the open tab's deals, the times and average fares. The fare range in the search snippet was in neither.
- 2026-11-14, snippets: a snippet's first number belonged to a different subject than the one asked about; a snippet's fare range differed from the live page; two snippets of one article showed different update dates. One translated article appeared 4 times across two outlets; two forum posts giving the same value both cited a teardown video of the previous model. Spam wiki pages on a university host ranked in the top 10.
- 2026-11-15, a Japanese city's public-transit adult base fare: the Korean search mixed two different values with 0 operator pages; the Japanese search also had 0. With the operator's domain all 10 were operator pages but the top one was for another of its services; with the fare-guide path the wanted fare table came first. Its page age was 1,542 days though the snippet held a 2024-dated line. The fetch hit the usage limit, so the value stayed at excerpt level.
- 2026-11-15, sellers of one apparel item: the standard product-name search found 10 sellers. Extended added 4. An extended search in the brand's home language returned 10 addresses not seen before (9 new sellers; one was another country's domain of a shop already found). Part-number-only and barcode-only searches returned only unrelated results. Another engine's results page, searched by part number, showed 4 sellers missing from the 5 searches, one listing the product under another name.
- 2026-11-15, the current version of a major mobile operating system: 26 unfiltered standard results mixed values from several years with no current one, and 8 or more were mass-produced pages on other institutions' subdomains. With the official support domain all 10 were official, and one fetch confirmed the value and release date. Snippets of the document's regional editions each showed a different "latest" value.

## D. Unverified claims kept for reference

- Fetch answers that mix in content from older versions of a page or invent content: mentioned in the earlier thorough-web-search as "reported", with no source recorded. Not verified; do not cite as fact.
- Whether the underlying search engine defaults to US/English results: unconfirmed (recorded 2026-11-15).
- Press reports (2025-03) inferring a Brave index, and one vendor's 2026-10 measurement of standard and extended returning different sources: recorded 2026-11-15 from secondary sources; not rechecked.
