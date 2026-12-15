# The software scraper ("EarthLight Scout"): build outline

Compiled by Claude on 15 Dec 2026 from three research reports written overnight:
`01_law_terms_conduct.md` (the law, site terms, licences, a code of conduct), `02_sources_and_pipeline.md` (sources,
the nightly pipeline, costs, security) and `03_prior_art_and_ideas.md` (existing tools, coding agents, risks seen in the
wild, watch lists, ideas). Every fact below has its source there. Research only, not legal advice. Nothing was built.

> **Revised 15 Dec 2026:** the site's own spending is capped at US$10 a month, and members' scouts run on their own
> Anthropic keys. See `04_budget_plan.md`, which replaces the cost (section 4) and the order (section 6) below.

## 1. What it is, in one paragraph

A nightly job reads public news about software: GitHub activity, Hacker News, arXiv, release feeds, and security
advisories for the software EarthLight runs. It scores what it finds with plain arithmetic, asks Claude to summarise
the best items, and has Claude draft up to 3 scripts in EarthLight's check / apply / undo pattern. By about 7 AM
Vancouver time it leaves Michael a morning digest. **Nothing it fetches is ever run, and no draft runs anywhere until
Michael has reviewed it and it has passed in a sandbox away from the live server.**

## 2. The rules it would follow (short form of the proposed code of conduct)
- **Identity:** it always says who it is (`EarthLightScout/1.0 (+https://earthlight.ca/bot)` with a role contact
  address); it uses one GitHub machine account or GitHub App with a read-only token; and it uses the Claude API, never
  the claude.ai chat app.
- **Access:** official APIs and feeds first, never GitHub's web pages. robots.txt and "no AI" signals are obeyed. It
  never logs in, never gets around a block, and stops for the night after repeated errors.
- **Rate:** once a night, at a small fraction of each limit. GitHub allows 5,000 requests an hour and 30 searches a
  minute; the job would use under 1,000 requests a night and one search every 6 seconds. arXiv gets one request every
  3 seconds.
- **No personal data:** project names, descriptions, release notes and licences only. No emails, no profiles, and it
  never contacts anyone.
- **Ideas, not copies:**
  - Claude describes what a tool does; a separate Claude call writes fresh code from that description alone and never
    sees the source.
  - Each draft lists its sources and the licence seen on each.
  - A similarity check flags copied runs of about 150 characters.
  - Repositories with no licence, or GPL/AGPL code, are "describe only".
  - Drafts are marked as AI-assisted.
- **Skip for now:** Reddit, Stack Exchange, Product Hunt and X (their terms need paid or written agreements).
- **Public page:** earthlight.ca/bot says what it reads and how to opt out; opt-outs are honoured within 7 days.

**Red lines:** never scrape GitHub web pages; never evade limits or use fake accounts; never collect personal data;
never copy unlicensed or GPL code; never run fetched code; never deploy a draft without human review; never automate
claude.ai.

## 3. The night, step by step (proposed)

| Time (Vancouver) | Step | AI? |
|---|---|---|
| 03:10 | **Fetch** politely, using cached copies when nothing has changed: GH Archive (every public GitHub event, hourly files, about 100 MB a day, which gives our own "trending" without scraping), HN, Lobsters, arXiv, Hugging Face papers, PyPI / Python / Django / Node / Anthropic release feeds, OSV advisories for our own software | No |
| 03:30 | **Remove duplicates** and **score**: new stars, releases, mentions, fit with EarthLight's topics, MINUS warning signs (new repo with a sudden star burst, new owner account, "paste this in your terminal" instructions, hidden text) | No |
| 03:40 | **Clean the text:** strip hidden HTML, invisible and direction-changing characters; hidden text is itself a warning sign | No |
| 03:45 | **Reader:** Haiku 5.5 triages every item and screens for planted instructions; Sonnet 5.5 summarises the top 10%. Batch API (half price), fixed answer shape, **no tools at all** | Yes |
| ~05:00 | **Writer:** Opus 5.5 drafts at most 3 scripts. It sees only the reader's summaries and EarthLight's templates, never raw text. A second Claude call reviews each draft | Yes |
| 06:00 | **Automatic checks:** code style (ruff), allowed imports only (the standard library plus what we already use, to block made-up packages), secret scan (gitleaks), then in a sandbox with no keys and no network: tests, `--check`, apply and undo on a throwaway copy | No |
| 06:45 | **Morning digest** (an Owner Console page, plus email if wanted): cost of the night, top 10 items with risk badges, security news for our versions, release notes, 0 to 3 drafts with test results; buttons for useful, not useful, build this and never show again | Small |
| Morning | **Michael decides.** An approved draft enters the normal path: a script with check / apply / undo, run by Michael, and the Manual updated | |

## 4. Cost (Anthropic's prices read 15 Dec 2026, batch discount, the agent's arithmetic)

| Items a night | Per night | Per month |
|---|---|---|
| 100 | US$0.64 | about US$19 |
| 500 (Sonnet capped at 50) | about US$1.20 | about US$35 to 40 |
| 2,000 | US$3.41 | about US$102 |

The same work done naively on Opus without batching would cost 8 to 30 times more. Proposal: a separate Anthropic
workspace for the scraper with its own key and a spend limit (for example US$60 a month), so it can never spend the
site's budget. All the data sources listed are free.

## 5. Security (the risks are real and documented)
- **Hidden instructions in READMEs:** they worked about 84% of the time against AI coding tools (CSA, March 2026), and
  93% of human reviewers missed them. Design response: the model that reads stranger text has no tools and can only
  answer in a fixed shape. The model that writes never sees stranger text.
- **Repositories whose setup is the attack, and fake stars:** about 16% of repositories with 50+ stars had fake-star
  campaigns. Design response: never clone, install or run anything fetched; distrust sudden star bursts; use OpenSSF
  Scorecard and deps.dev trust signals.
- **Made-up package names ("slopsquatting"):** about 20% of packages suggested by AI models don't exist. Design
  response: an import allow-list; any new package needs Michael's yes.
- **`claude -p` without `--bare`:** run inside a cloned repository, it runs that repository's own hooks and tool
  servers with no trust prompt. Design response: the scraper doesn't use Claude Code on fetched repositories at all.
- **On the server:** its own `scraper` user, systemd hardening (no access to the site, its database or its keys),
  CPU and memory caps, and the key held as an encrypted systemd credential.
- **Sandbox:** never the live server. Either a Linux VM on the Mac (no keys, no network) or a small separate VPS.
  Avoid firejail.

## 6. Recommended order (the three reports agree)
1. **First, a watcher for EarthLight's own software.** Nightly `pip-audit` and OSV checks on the site's packages,
   release feeds for Django, Python, coturn, Tesseract and FFmpeg, and the Debian security tracker. A page and an email
   only when something changes. Almost no AI cost. This is the highest value and lowest risk. Tonight's research
   already turned up an item for it (section 8).
2. **Then the morning digest** (fetch, score, Haiku and Sonnet), with no script drafting, for 2 weeks to see whether
   it's useful.
3. **Then a weekly "What's new in free software" article** for the magazine: Claude drafts 8 to 12 items with links,
   licences and credit; Michael edits and publishes. Published selection rules, no paid placements.
4. **Last, script drafting** with the sandbox and review gates. Coding agents do well only on small, clearly
   specified tasks (METR; Devin's own review), and the main SWE-bench scores are now considered unreliable, so drafts
   stay small and every one is reviewed.
- **Spin-offs:** a members' page of curated tools; health checks for the earthlight-free-tools repository (Dependabot
  and OSV); weekly paper picks for Quantum Blackboard and Visible Sky.

**Existing parts to reuse:** Miniflux (feed reader engine), GitHub `releases.atom` feeds, the Hugging Face daily papers
API, OSV and pip-audit, licensee or ScanCode for licences, gitleaks and syft. OSS Insight closed on 4 Dec 2026 and
Papers with Code in July 2025; the plan uses neither.

## 7. Questions for Michael (merged from all three reports)
1. **What is it for first?**
   - (a) keeping EarthLight's own software safe;
   - (b) a magazine article;
   - (c) scripts written for you.

   The reports suggest a, then b, then c.
2. **Who reads the digest?** If it's private, or free to read, the risk is very low. GitHub's research rule asks that
   work built from public GitHub data be published openly, so a members-only paid digest may not fit.
3. **Will generated scripts be published or used on the live site?** That changes the licence duties.
4. **Sources for version 1:** GitHub (API and GH Archive), HN, arXiv, PyPI, npm, release feeds, OSV, and skip Reddit,
   Stack Exchange, Product Hunt and X?
5. **Size and budget:** 500 items a night with a cap of 50 deep reads, in a separate Anthropic workspace with a US$60
   monthly limit?
6. **Sandbox location:** a Linux VM on the Mac, or a small separate VPS? Fetching on the live server (capped and
   fenced off) or off it?
7. **GitHub identity:** a machine account or a GitHub App, with a public-read-only token that expires in 90 days?
8. **How many drafts a night** can you review (3 assumed)? And the rule "no new packages without your yes"?
9. **Publish earthlight.ca/bot** with a role email for opt-outs? Keep raw fetched text 14 to 30 days?
10. **Digest:** Owner Console only, or email too? At what time?
11. **Licence** for any scripts added to earthlight-free-tools (MIT, like the rest)?
12. A Canadian IP and privacy lawyer's review before anything is sold or distributed?

## 9. Still to check (the search allowance ran out)
Reddit's Developer Terms, Stack Overflow's current rules and the exact text of the Copyright Act's s.29 (fair dealing)
could not be read directly and rely on second-hand reports. Also: the BigQuery price for GH Archive, crates.io's crawl
rule, several feed addresses and the accessibility, privacy, audio and Bitcoin watch-list items.
