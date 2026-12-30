# thorough-web-search

A plugin for requests whose answer depends on web search results. It keeps Claude from stopping its searches too early and from drawing conclusions from search snippets or summaries. It contains one skill and four reference files.

## What it does

- It is meant to open before any web search, short facts included, and matters most where search quality decides the answer: research, fact checks, comparisons, the latest information, and finding sources, tools, services or sellers.
- Before searching, it checks which tools respond (browser, SearXNG, WebSearch, WebFetch, shell). If a tool is missing, it asks the user before searching with fewer tools; in a scheduled run with nobody to answer, it searches with the tools that respond and says in the first line that the answer is provisional.
- It sets how widely to search and when to stop according to the type and size of the task, and varies queries by wording, language, scope, opposite direction, time, source, exact match and identifiers.
- It writes queries in the user's language and in the language that carries authority for the topic, so it works with English and Korean requests alike.
- When the first pages do not settle a question about news, a developer error or user experience, it looks past them on Google and SearXNG, because WebSearch leaves out many news sites and some large platforms without saying so.
- When a list would differ by country or language (sellers, services, jobs, events, financial products, grants, medicines, public holidays) and the request names neither, it asks which to cover before searching. In tests it also asked before recommending a product to buy.
- For lists of sellers and the like, it reads Google to page 3, looks for the product once more on a shop whose page opens without it, names the shops it could not open, and offers at the end to go on.
- It checks whether the thing asked about has ended, moved or been replaced before answering.
- It reads the original for claims that decide the conclusion, marks each key claim with one of four verification levels (read, excerpt, processed, unverified), and ends the answer with a search-scope block that also lists exceptions and items it found but left out.

## Contents

| Component | Location | What it holds |
|---|---|---|
| Skill | `skills/thorough-web-search/SKILL.md` | Tool check, sizing up the task, planning, base search, query variation, looping and stopping, reading originals, verification levels, output format |
| Reference files | `skills/thorough-web-search/references/` | Tool tiers (tool-tiers), diagnosis by symptom (diagnosis), advertising and sponsorship disclosure signals (disclosure-signals), dated observation log (observation-log) |

The plugin has no hooks, MCP servers, command files or agents.

## Tools it needs

- **Required**: Claude's web search (WebSearch). Without it, the skill does not carry out the search.
- **Helpful**: a browser (the built-in browser in the Claude desktop app, or Claude in Chrome), a page-reading tool (WebFetch) and a shell.
- **Optional**: SearXNG running on your computer (`http://localhost:8080`), which shows results from several search engines at once.

When a tool is missing, the skill says what coverage is lost and asks whether to continue (except in a scheduled run, see above).

## Installation

Install the plugin from the [Firefox-Kit/claude-plugins](https://github.com/Firefox-Kit/claude-plugins) marketplace (named `firefox-kit`).

- **claude.ai, the desktop app and Cowork**: in **Customize > Plugins**, choose **Add > Add marketplace**, enter `Firefox-Kit/claude-plugins`, then add `thorough-web-search` from the list.
- **Claude Code**: run these two commands in your shell.

```bash
claude plugin marketplace add Firefox-Kit/claude-plugins
claude plugin install thorough-web-search@firefox-kit
```

Inside a session, `/plugin install thorough-web-search --marketplace Firefox-Kit/claude-plugins` does the same in one line (Claude Code 2.1.275 or later).

If you have a plugin of the same name that you uploaded as files earlier, or the web-search-improver skill, remove it. This plugin replaces that skill.

## Using it with source-evidence-assessment

For requests that need sources or evidence judged, [source-evidence-assessment](https://github.com/Firefox-Kit/source-evidence-assessment) handles the judgment rules and the output format, and this skill handles search breadth and reading originals. Both use the same verification levels (read, excerpt, processed, unverified; 원문, 발췌, 가공, 미확인 in Korean).

## Limitations

- The tool behavior behind the rules is recorded in `references/observation-log.md` as dated single observations. Search tools and providers change, so when the current session behaves differently from the record, the skill follows the current behavior.
- Result counts, behavior at different times and which sites are blocked all vary with the session's environment.

## License

Released under the MIT license ([LICENSE](LICENSE)).
