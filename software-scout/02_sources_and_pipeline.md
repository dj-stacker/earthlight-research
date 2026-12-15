# Software Scraper, slice 02: Sources and the Technical Pipeline

Research written overnight, 15 Dec 2026 (Vancouver). Research only: nothing was built, installed or scheduled.
Author: Claude (research agent), for Michael.

How to read this file: every fact has its source link next to it. Where I could not confirm a fact from a primary source, it is marked **[unverified]** or **[secondary source]**. Prices are in US dollars unless stated, taken from Anthropic's pricing page on 15 Dec 2026.

---

## 1. Summary

**What the "software scraper" is, in one line:** a night job that reads public sources about new code (GitHub, Hacker News, arXiv, package registries, release notes, security feeds), throws away duplicates and noise, asks Claude to distill what matters for EarthLight, drafts a few scripts in EarthLight's own pattern, tests them in a locked box, and leaves Michael a short morning digest to approve or reject. Nothing is ever applied without Michael.

**Main findings**

1. **Use GH Archive, not the GitHub API, for "what is trending".** GitHub has no Trending API ([community answer, 4 Jun 2025](https://github.com/orgs/community/discussions/161519)). GH Archive publishes every public GitHub event as one gzip file per hour ([gharchive.org](https://www.gharchive.org/)). I measured two hourly files from 10 Dec 2026: 4.3 MB and 4.0 MB compressed, so about 100 MB per day. Counting `WatchEvent` (stars) per repository over 24 hours gives our own "star velocity" with zero GitHub API calls and no scraping of github.com pages.
2. **OSS Insight closed on 4 Dec 2026** and is now a read-only archive ([ossinsight.io](https://ossinsight.io/)). Papers with Code was shut by Meta on 24 to 25 July 2025; Hugging Face "Trending Papers" took over part of its role ([Codesota shutdown record](https://www.codesota.com/papers-with-code/shutdown), [HF forum](https://discuss.huggingface.co/t/missing-dataset-after-paperswithcode-migration/167174)). Do not build on either.
3. **The GitHub API is still needed for details** (README, releases, licence) on a short list. A personal token gives 5,000 requests per hour, search gives 30 per minute, and a 304 "not modified" answer with an ETag does not count against the limit ([rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [search](https://docs.github.com/en/rest/search/search), [best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)).
4. **Cost is small if we use the Message Batches API and a cheap reader model.** Batches cost 50% less and most finish within an hour, with a 24 hour limit ([batch docs](https://platform.claude.com/docs/en/build-with-claude/batch-processing)). With Haiku 5.5 triage, Sonnet 5.5 for the short list and Opus 5.5 only for three script drafts, my estimate is about **US$0.64 a night at 100 items, US$1.22 at 500, and US$3.41 at 2,000** (section 5). The same work done naively on Opus 5.5 without batches would be roughly 8 to 30 times more.
5. **The biggest risk is prompt injection in READMEs and issues, not cost.** Published research reports hidden README instructions succeeding against coding agents about 84% of the time ([CSA research note, 17 Mar 2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-readme-instruction-injection-ai-coding-age/)), and Trail of Bits showed instructions hidden in an HTML `<picture>` tag that a human never sees ([Trail of Bits, 6 Aug 2025](https://blog.trailofbits.com/2025/08/06/prompt-injection-engineering-for-attackers-exploiting-github-copilot/)). The design in section 6 keeps the model that reads untrusted text away from all tools, keys and the script writer.
6. **Malicious repositories are common and they fake popularity.** A CMU study found about 6.0 million suspected fake stars across 18,617 repositories (2019 to 2024), mostly tied to malware ([arXiv 2412.13459](https://arxiv.org/html/2412.13459v2), [CMU news](https://www.cs.cmu.edu/news/2025/fake-github-stars)). So "stars" alone must never be the score, and the scraper must never clone or run anything it finds.
7. **Run the fetch and distill on the OVH server, run any generated script only in a sandbox that is not the live server**, and keep the Anthropic key in a separate workspace with its own spend limit (section 8).

---

## 2. Table of sources

"Value" is my judgement of how useful the source is for EarthLight's purpose (Django, Python, small server, Claude API, security). High / Medium / Low.

| Source | How to read it | Auth | Limits (with source) | Terms link | Value |
|---|---|---|---|---|---|
| **GH Archive** (all public GitHub events) | Hourly files `https://data.gharchive.org/YYYY-MM-DD-H.json.gz`, from 2011 ([gharchive.org](https://www.gharchive.org/)) | None | None stated; about 4 MB per hour compressed (my measurement, 10 Dec 2026) | [gharchive.org](https://www.gharchive.org/) | **High**: star velocity, new repos, releases, all without API calls |
| GH Archive on **BigQuery** | Public dataset `githubarchive` (day, month, year tables) ([gharchive.org](https://www.gharchive.org/)) | Google Cloud account | 1 TB of queries free per month ([gharchive.org](https://www.gharchive.org/)); beyond that about US$6.25 per TiB **[unverified: the pricing page did not render for me]** ([BigQuery pricing](https://cloud.google.com/bigquery/pricing)) | Google Cloud terms | Low for us: the hourly files are free and enough |
| **GitHub REST API** | `api.github.com` repos, readme, releases, license | Fine-grained personal token | 60/h unauthenticated, 5,000/h with token; secondary: 100 concurrent, 900 points/min ([rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)) | [GitHub terms / AUP](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies) | **High** for detail on the short list |
| GitHub **Search** API | `GET /search/repositories?q=created:>=DATE stars:>N topic:X&sort=stars` | Token | 30/min with auth, 10/min without; max 1,000 results per query, 100 per page; may return `incomplete_results` ([search docs](https://docs.github.com/en/rest/search/search)) | same | Medium: good for "new repos in topic X" |
| GitHub **GraphQL** | One query can fetch many repos with README text and stargazers | Token | 5,000 points/h per user; 2,000 points/min; 10 s timeout; 500,000 nodes; `first` 1 to 100 ([GraphQL limits](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api)) | same | Medium: saves calls when the list is long |
| GitHub **Events** API | `/events`, `/repos/{o}/{r}/events` | Token | Latency 30 s to 6 h; only 300 events, 30 days; obey `X-Poll-Interval` ([events docs](https://docs.github.com/en/rest/activity/events)) | same | Low: GH Archive is better |
| GitHub **Releases** feeds | `https://github.com/{owner}/{repo}/releases.atom` (checked live for django/django, 15 Dec 2026) | None | Not documented; use ETag | GitHub terms | **High** for a watch list of key projects |
| GitHub **Trending** page | No API. Third-party scrapers exist (Apify etc.) | n/a | `robots.txt` does not block `/trending` but asks crawlers to contact GitHub ([robots.txt](https://github.com/robots.txt)); AUP allows scraping for research and archiving only, never spam ([AUP](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies)) | AUP | Low: replace with our own GH Archive star velocity |
| OSS Insight | API at `api.ossinsight.io/v1` was 600/h per IP | none | **Closed 4 Dec 2026** ([ossinsight.io](https://ossinsight.io/), [API docs](https://ossinsight.io/docs/api)) | n/a | None now |
| **Hacker News** (Firebase) | `hacker-news.firebaseio.com/v0/topstories.json`, `item/{id}.json` | None | "There is currently no rate limit" ([HN API](https://github.com/HackerNews/API)) | MIT licence on the API repo | **High**: real developer attention |
| HN **Algolia** search | `hn.algolia.com/api/v1/search_by_date?tags=story&numericFilters=created_at_i>X,points>50` (tested live 15 Dec 2026) | None | About 10,000 requests/hour per IP **[secondary source]** ([dev.to guide](https://dev.to/agenthustler/scraping-hacker-news-in-2026-complete-guide-algolia-api-date-filters-3iep)); official page [hn.algolia.com/api](https://hn.algolia.com/api) | Algolia / HN | **High**: one call per night gives the day's stories with points |
| **Lobsters** | RSS per tag (`/t/python.rss`, `/t/programming,security.rss`) and JSON (`/hottest.json`, tested live) ([about](https://lobste.rs/about)) | None | None published; be gentle | [lobste.rs/about](https://lobste.rs/about) | Medium: small, high-quality |
| **arXiv** API | `export.arxiv.org/api/query?search_query=cat:cs.SE&sortBy=submittedDate` | None | One request every 3 seconds, one connection ([terms](https://info.arxiv.org/help/api/tou.html)); up to 2,000 per call, 30,000 total ([manual](https://info.arxiv.org/help/api/user-manual.html)) | [API terms](https://info.arxiv.org/help/api/tou.html); metadata is CC0 | Medium |
| arXiv **RSS** | `rss.arxiv.org/rss/cs.SE+cs.AI+cs.LG`; daily at midnight US Eastern ([RSS help](https://info.arxiv.org/help/rss.html)) | None | Same 3 s rule | same | Medium: easiest arXiv path |
| Papers with Code | n/a | n/a | **Shut down July 2025** ([Codesota](https://www.codesota.com/papers-with-code/shutdown)) | n/a | None |
| **Hugging Face** | `huggingface.co/api/models?sort=trendingScore`, `/api/daily_papers` (both tested live); full spec at [openapi.md](https://huggingface.co/.well-known/openapi.md) ([Hub API](https://huggingface.co/docs/hub/api)) | Optional token | Per 5 minutes: anonymous 500 API calls, free user 1,000 (Sept 2025 figures, "subject to change") ([HF rate limits](https://huggingface.co/docs/hub/rate-limits)) | HF terms | Medium: new models, trending papers |
| **PyPI** RSS | `pypi.org/rss/updates.xml`, `/rss/packages.xml`, `/rss/project/{name}/releases.xml` ([PyPI feeds](https://docs.pypi.org/api/feeds/)); returns an ETag (checked live) | None | Not stated | PyPI terms | **High** for release watch of our own dependencies; Low for the firehose |
| PyPI on **BigQuery** | `bigquery-public-data.pypi.file_downloads` and `distribution_metadata` ([PyPI BigQuery](https://docs.pypi.org/api/bigquery/)) | Google Cloud | BigQuery quota | CC licence | Low: costly table, not needed nightly |
| **npm** changes feed | `replicate.npmjs.com/registry/_changes?since=SEQ&limit=N` (tested live) | None | Since 29 May 2025: `limit` default 1,000, max 10,000; `include_docs` removed ([GitHub changelog](https://github.blog/changelog/2025-02-27-changes-and-deprecation-notice-for-npm-replication-apis/), [migration discussion](https://github.com/orgs/community/discussions/152515)) | npm terms | Low: huge and noisy; EarthLight is a Python site |
| **crates.io** | `crates.io/api/v1/summary` (new crates; tested live), plus database dumps | None, but a User-Agent with contact is expected | 1 request per second for crawlers **[unverified: page is JavaScript-rendered; recalled from [crates.io/policies](https://crates.io/policies)]** | [policies](https://crates.io/policies) | Low |
| **Python** releases | RSS `python.org/downloads/feed.rss` (valid; newest 8 Dec 2026: 3.14.11, 3.15.3) | None | n/a | PSF | **High** |
| **Django** | Blog RSS `djangoproject.com/rss/weblog/`; tags `github.com/django/django/releases.atom` (newest 6.1.4, 2 Dec 2026) | None | n/a | DSF | **High** (we run Django 6) |
| **Node.js** | RSS `nodejs.org/en/feed/releases.xml` (newest 9 Dec 2026) | None | n/a | OpenJS | Low to Medium |
| **OSV.dev** | `POST api.osv.dev/v1/query`, `querybatch`, `GET /v1/vulns/{id}` (tested live with Django 5.2.0) | None | "Currently there are no limits on the API" ([OSV API](https://google.github.io/osv.dev/api/)) | OSV | **High**: security news for our exact versions |
| **deps.dev** | Package versions, licences, advisories, Scorecard ([deps.dev API v3](https://docs.deps.dev/api/v3/)); tested live | None stated | Not stated; caching expressly allowed | Google | **High**: typosquat and age checks |
| **OpenSSF Scorecard** | `api.securityscorecards.dev/projects/github.com/{o}/{r}` (tested live: django 6.8) | None | 1.3 million repos scanned weekly ([scorecard](https://github.com/ossf/scorecard)) | Apache 2.0 | **High** as a trust signal |
| **Anthropic** release notes | Web page, no RSS found ([release notes](https://platform.claude.com/docs/en/release-notes/overview)); Claude Code `CHANGELOG.md` on GitHub | None | Use ETag on the page | Anthropic | **High** (we use the Claude API) |
| Pricing and models pages | [pricing](https://platform.claude.com/docs/en/about-claude/pricing), [models](https://platform.claude.com/docs/en/about-claude/models/overview) | None | n/a | Anthropic | High: re-read monthly so cost maths stays true |
| Newsletters and blogs with feeds | e.g. Simon Willison `simonwillison.net/atom/everything/` (valid, daily) | None | n/a | per site | Medium: a curated human filter |

**Practical "night budget" for GitHub:** at 5,000 calls an hour, a short list of 200 repos times 3 calls (repo, README, latest release) is 600 calls. Most will be 304 replies on later nights, which cost nothing. No problem.

---

## 3. The pipeline (text diagram)

```
 03:10 Vancouver, systemd timer on the OVH server  (user: scraper, no sudo, no site access)
 |
 | 1. FETCH (polite, cached)
 |    GH Archive last 24 hourly files -> stream, count WatchEvent/CreateEvent/ReleaseEvent per repo
 |    HN Algolia (1-3 calls), Lobsters JSON, arXiv RSS, HF trending, PyPI/Python/Django/Node feeds,
 |    Anthropic release notes, OSV for our requirements.txt, chosen blogs
 |    -> every HTTP call: User-Agent with contact, If-None-Match/If-Modified-Since, 1 request at a time
 |    -> raw responses kept 14 days in ~/scraper/raw/ (gzip), then deleted
 v
 | 2. NORMALISE + DEDUPE
 |    canonical URL (strip utm, lower-case host, github.com/o/r form) -> exact dedupe
 |    MinHash LSH on title+summary (datasketch) -> near-duplicate clusters
 |    optional: 384-dim CPU embeddings (FastEmbed, bge-small) for "same idea, different words"
 v
 | 3. SCORE (no AI, plain arithmetic, cheap)
 |    star velocity (24h stars / log(total stars+10)), new release, HN points, cross-source mentions,
 |    topic match to EarthLight (django, python, security, sqlite, ocr, video...), recency
 |    MINUS risk flags: repo < 14 days old with star burst, owner account < 30 days, binary-only releases,
 |    "download this zip / paste this in terminal" READMEs, hidden-text found, Scorecard < 3
 |    -> keep top N (configurable: 100 / 500 / 2000 candidates)
 v
 | 4. SANITISE (before any model sees text)
 |    strip HTML comments, <picture>/<details> hidden blocks, zero-width + bidi + Unicode Tag chars,
 |    cut README to first ~6,000 characters, JSON-encode it, record "hidden text was present" as a risk flag
 v
 | 5. READER model (untrusted text, NO tools, strict JSON output) - Message Batches API
 |    5a. Haiku 5.5 triage of all N: relevance 0-10, category, one-line "what it is", injection_suspected
 |    5b. Sonnet 5.5 on the top ~10%: what it does, why it matters to EarthLight, licence, risks, idea list
 v
 | 6. STORE  SQLite (scraper.db, WAL mode) on the server
 |    items, sources, fetch_cache(etag,last_modified), scores, summaries, ideas, runs(cost, tokens)
 v
 | 7. WRITER model (never sees raw README text, only reader JSON + EarthLight templates)
 |    Opus 5.5 drafts at most 3 scripts per night in the --check / apply / --undo pattern, with tests
 |    A second, separate model call reviews each draft (security + "does it do only what it says")
 v
 | 8. EVALUATE in a sandbox that is NOT the live server and holds no keys
 |    ruff check, ruff format --check, pytest, then "script --check" against a throwaway copy
 |    no network (or allow-list), read-only root, CPU/memory/time caps, gitleaks on the output
 v
 | 9. MORNING DIGEST  (ready by ~07:00 Vancouver)
 |    page in Owner Console + short email: top 10 items, 3 ideas, 0-3 draft scripts with test results,
 |    cost of the night, risk flags. Buttons: useful / not useful / build this / never show again
 v
 10. HUMAN REVIEW: Michael approves. Only then does a script enter the normal EarthLight change path
     (check -> apply -> undo ready -> Manual updated).
```

### Notes on each step

**Fetch politely.**
- GitHub: send the saved ETag in `If-None-Match`; a 304 answer made with a valid token does not use the primary limit ([best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)). Make requests one after another, not in parallel, to avoid secondary limits (same page). Honour `retry-after` and `x-ratelimit-reset`.
- I confirmed live on 15 Dec 2026 that `api.github.com` and `pypi.org/rss/updates.xml` both return `etag` headers.
- RSS: `feedparser.parse(url, etag=..., modified=...)` returns `status == 304` and an empty feed when nothing changed ([feedparser docs](https://feedparser.readthedocs.io/en/stable/http-etag.html)).
- For a general HTTP cache, `hishel` adds RFC 9111 caching to `httpx` and `requests` with a SQLite or file store ([hishel](https://hishel.com/)).
- arXiv: one request every 3 seconds, single connection ([arXiv terms](https://info.arxiv.org/help/api/tou.html)). Hugging Face: pass a token to get the higher limit ([HF rate limits](https://huggingface.co/docs/hub/rate-limits)).

**Dedupe.**
- Exact: canonical URL plus a hash.
- Near duplicates: MinHash LSH gives "probably similar" pairs above a Jaccard threshold, with some false positives, so confirm candidates ([datasketch LSH](https://ekzhu.com/datasketch/lsh.html)).
- Meaning-level: FastEmbed runs on CPU with ONNX Runtime and no PyTorch; its default model `BAAI/bge-small-en-v1.5` makes 384-number vectors ([FastEmbed](https://github.com/qdrant/fastembed)). Store vectors in SQLite with `sqlite-vec` (brute-force nearest neighbours, MIT/Apache, but "pre-v1, expect breaking changes") ([sqlite-vec](https://github.com/asg017/sqlite-vec)). At 2,000 items a night, brute force is fine on 4 cores **[my estimate, not benchmarked]**.

**Score.** Fake stars are a real problem: StarScout found fake-star campaigns for 15.84% of repositories with 50 or more stars in July 2024, and fake stars only help a repo for less than two months ([arXiv 2412.13459 v2](https://arxiv.org/html/2412.13459v2)). So the score must use several signals, and a sudden burst on a new repo is a warning sign, not a reward.

**Reader model.** All requests go through the Message Batches API: up to 100,000 requests or 256 MB per batch, most done within 1 hour, expiry at 24 hours, results kept 29 days, and `custom_id` ties each answer to our item ([batch docs](https://platform.claude.com/docs/en/build-with-claude/batch-processing)). Use the 1-hour cache for the shared system prompt, since batches can take longer than 5 minutes (same page).

**Structured outputs.** Set `output_config.format` with a JSON schema so every answer parses. Supported: enums, `anyOf`, string formats; not supported: recursive schemas, `oneOf`, `not`; `additionalProperties` must be `false` ([structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)). Batches reject only a few parameters (`stream`, fast mode `speed`, `fallbacks`, `max_tokens: 0`, async tools) ([batch docs](https://platform.claude.com/docs/en/build-with-claude/batch-processing)), so structured outputs should work in batches **[inferred: not stated in so many words]**.

**Tool use.** The reader gets **no tools at all**. Only the writer stage may use a client-side tool, and only one that returns data from our own files (for example "read EarthLight's script template"). Never give any stage a shell, web fetch or file-write tool.

**Store.** One SQLite file. Size estimate **[my arithmetic]**: about 2 KB of metadata and summary per item, plus up to 6 KB of README text kept for 30 days, plus 1.5 KB per float32 embedding (384 x 4 bytes). At 2,000 items a night that is about 19 MB a night, or about 1.5 GB a year if README text is pruned after 30 days and embeddings are stored as int8. At 100 items a night it is under 100 MB a year. GH Archive files are streamed and not kept.

---

## 4. Model choice and token budgets

Current models and prices (Anthropic [pricing](https://platform.claude.com/docs/en/about-claude/pricing) and [models overview](https://platform.claude.com/docs/en/about-claude/models/overview), read 15 Dec 2026):

| Model | Input / Output per million tokens | Batch input / output | Cache hit | Role here |
|---|---|---|---|---|
| Claude Haiku 5.5 (prompts up to 100k tokens) | $0.10 / $0.50 | $0.05 / $0.25 | $0.01 | Reader: triage of every item, injection screen |
| Claude Sonnet 5.5 | $2 / $10 | $1 / $5 | $0.10 | Reader: deep summary of the short list; digest writer; reviewer |
| Claude Opus 5.5 | $4 / $20 | $2 / $10 | $0.20 | Writer: script drafts (max 3 a night) |
| Claude Fable 5.2 | $8 / $40 | $4 / $20 | $0.20 | Not needed |

Other facts that matter:
- Cache writes cost 1.25x (5 min) or 2x (1 hour) of base input; multipliers stack with the batch discount ([pricing](https://platform.claude.com/docs/en/about-claude/pricing)).
- Minimum cacheable prompt is 512 tokens on Haiku 5.5, Sonnet 5.5 and Opus 5.5; up to 4 explicit cache breakpoints; cache order is tools, then system, then messages ([prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)).
- Claude 4.7 and later models use a tokenizer that makes about 30% more tokens for the same text ([pricing](https://platform.claude.com/docs/en/about-claude/pricing)). My token numbers below already assume the new tokenizer.
- Start tier spend cap is US$500 a month; Batches queue limit at Start tier is 200,000 requests ([rate limits](https://platform.claude.com/docs/en/api/rate-limits)). Batches are not subject to ramp limits (same page).
- Haiku 5.5 doubles in price above 100,000-token prompts, so keep each triage request small ([pricing](https://platform.claude.com/docs/en/about-claude/pricing)).

**Token budget per request (my assumptions):**

| Stage | Cached system prompt | Fresh input per item | Output per item | `max_tokens` cap |
|---|---|---|---|---|
| Haiku triage | 2,000 | 1,500 (metadata + 1,000-token README excerpt) | 200 (JSON) | 400 |
| Sonnet deep read | 3,000 | 8,000 (README, release notes, HN comments) | 1,000 | 1,500 |
| Opus script draft | 6,000 (template, rules, examples) | 25,000 incl. reader JSON + target file context | 8,000 | 12,000 |
| Sonnet review of draft | 3,000 | 12,000 | 1,500 | 2,000 |
| Sonnet morning digest | 2,000 | 30,000 | 3,000 | 4,000 |

---

## 5. Cost table

All runs through the Message Batches API. Short list for Sonnet = 10% of items. Opus drafts = 3 a night (Michael can only review a few). Cache reads included. Prices from [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), 15 Dec 2026. Arithmetic is mine.

| Items per night | Haiku triage (all) | Sonnet deep read (10%) | Opus drafts (3) + Sonnet review | Digest | **Per night** | **Per 30 days** |
|---|---|---|---|---|---|---|
| 100 | $0.014 | $0.13 (10 items) | $0.39 + $0.06 | $0.045 | **$0.64** | **about $19** |
| 500 | $0.07 | $0.66 (50 items) | $0.39 + $0.06 | $0.045 | **$1.22** | **about $37** |
| 2,000 | $0.27 | $2.64 (200 items) | $0.39 + $0.06 | $0.045 | **$3.41** | **about $102** |
| 2,000, Sonnet capped at 50 | $0.27 | $0.66 | $0.39 + $0.06 | $0.045 | **$1.43** | **about $43** |

How each cell was worked out:
- Haiku triage per item: 1,500 x $0.05/M + 200 x $0.25/M + 2,000 cached x $0.005/M = about $0.000135.
- Sonnet deep read per item: 8,000 x $1/M + 1,000 x $5/M + cache = about $0.0132.
- Opus draft: 25,000 x $2/M + 8,000 x $10/M = $0.13 each.
- Review: 12,000 x $1/M + 1,500 x $5/M = about $0.02 each.

**For comparison, the naive way** (every item to Opus 5.5, normal API, no cache, 8,000 in / 1,000 out each): $0.052 per item, so $5.20 a night at 100, $26 at 500, $104 at 2,000.

**Recommendation:** start at 500 items with Sonnet capped at 50, about US$1.20 a night, US$35 to 40 a month. Set a workspace spend limit (for example US$60 a month) so a bug cannot run up a bill ([rate limits: setting your own spend limit](https://platform.claude.com/docs/en/api/rate-limits)). In Canadian dollars this is roughly CA$50 to 55 a month **[unverified exchange rate, about 1.4]**.

Other costs: GH Archive, HN, arXiv, PyPI, OSV, deps.dev, Scorecard are free. GitHub token is free. No new server needed for fetch and distill. A separate sandbox box (section 6) would add cost if chosen.

---

## 6. Security design

### 6.1 Threats, with evidence

| Threat | Evidence | Where it bites |
|---|---|---|
| Prompt injection in READMEs, issues, release notes | Hidden README instructions worked about 84% of the time, 91% when two links deep; 93% of human reviewers missed them ([CSA, 17 Mar 2026](https://labs.cloudsecurityalliance.org/research/csa-research-note-readme-instruction-injection-ai-coding-age/)). Instructions hidden in a `<picture>` tag are invisible on GitHub but read by the model ([Trail of Bits, 6 Aug 2025](https://blog.trailofbits.com/2025/08/06/prompt-injection-engineering-for-attackers-exploiting-github-copilot/)). OWASP ranks prompt injection first in its 2025 LLM Top 10 (as cited by the CSA note). | Reader and writer models |
| Repos whose "setup" is the attack | Mozilla 0DIN: a clean-looking repo makes a package fail and tells the user (or agent) to run an init command that pulls a payload from a DNS TXT record ([Help Net Security, 29 Jun 2026](https://www.helpnetsecurity.com/2026/06/29/mozilla-warns-of-indirect-prompt-injection-risk-in-ai-coding-agents/)) | Any step that runs code |
| Malicious repos with fake popularity | 6.0 million suspected fake stars, 18,617 repos ([arXiv 2412.13459](https://arxiv.org/html/2412.13459v2)); earlier count 3.1 million on 15,835 repos, malware in pirated software, cheats, crypto bots ([Computing, 2025](https://computing.co.uk/news/2025/security/fake-github-stars-inflating-malicious-repositories)). Reports of a November 2026 wave of 215 fake app repos from 214 new accounts **[secondary source: search summary of a BleepingComputer article that refused my fetch]** | Scoring; any link in the digest |
| Slopsquatting (made-up package names) | 19.7% of packages suggested by 16 LLMs did not exist; 43% of made-up names repeated in all 10 reruns (USENIX Security 2025, as reported by [Socket](https://socket.dev/blog/slopsquatting-targets-across-frontier-llms) and [CSO Online](https://www.csoonline.com/article/3961304/ai-hallucinations-lead-to-new-cyber-threat-slopsquatting.html)) **[secondary sources]** | Generated scripts' imports |
| Secrets leaking | Agents have access to env vars and keys ([Help Net Security](https://www.helpnetsecurity.com/2026/06/29/mozilla-warns-of-indirect-prompt-injection-risk-in-ai-coding-agents/)) | Server, Mac |
| Licence problems | Copying code from a GPL or unlicensed repo into EarthLight | Writer stage |

### 6.2 Rules (the design)

1. **Never execute, install or clone anything fetched.** The scraper reads metadata and text through APIs only. No `git clone`, no `pip install` of found packages, no downloads of release assets.
2. **Untrusted text is data.** Following Anthropic's guidance: put third-party text inside `tool_result` blocks or JSON-encoded strings, say where it came from, and state in the system prompt that instructions inside it are to be reported, not followed ([Anthropic: mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)).
3. **Sanitise first, and treat hidden text as a red flag.** Before any model call, strip HTML comments, `<picture>`, `<details>`, `<img alt>` text, zero-width characters, bidirectional overrides and Unicode Tag characters (the CSA note recommends rejecting files with Tag-block code points). If any were present, mark the item "hidden text found" and drop its score.
4. **Separate reader from writer (Dual LLM plus context minimisation).** The reader sees untrusted text but has no tools and can only return a fixed JSON schema with length-capped fields and enums. The writer never sees raw text, only the reader's JSON plus EarthLight's own templates. This follows the "Dual LLM", "map-reduce" and "context-minimisation" patterns: once a model has read untrusted input, it must not be able to trigger consequential actions ([Simon Willison on the six design patterns paper, 13 Jun 2025](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/)).
5. **Injection screen.** A Haiku 5.5 call with a boolean `injection_suspected` field, as Anthropic suggests; treat a `stop_reason: "refusal"` as "suspected" ([Anthropic guidance](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)). It costs about $0.0001 per item.
6. **Trust signals before an item can reach the writer:**
   - OpenSSF Scorecard score from `api.securityscorecards.dev` (23 checks such as Maintained, Dangerous-Workflow, Binary-Artifacts) ([Scorecard](https://github.com/ossf/scorecard))
   - repo and owner age
   - licence present
   - no binary-only releases
   - star history that is not a single burst
   - for packages: deps.dev first-publish date, licence and advisories ([deps.dev](https://docs.deps.dev/api/v3/))
   - OSV for known vulnerabilities ([OSV API](https://google.github.io/osv.dev/api/))
7. **Dependency allow-list for generated scripts.** A draft may only import the Python standard library and packages already in EarthLight's `requirements.txt`. Any new package goes on a "needs Michael" list, with deps.dev age, download count and OSV result shown. This removes the slopsquatting risk.
8. **Ideas, not code.** The writer distills ideas and writes fresh code. If a snippet is ever copied, it must come from a repo with an MIT, BSD or Apache licence (GitHub's `/repos/{o}/{r}/license` gives an `spdx_id`, [docs](https://docs.github.com/en/rest/licenses/licenses)), with attribution in the script header. Licence detection tools:
   - **licensee**, the Ruby tool GitHub uses, scores similarity to known licences ([licensee](https://github.com/licensee/licensee))
   - **ScanCode Toolkit**, full-text matching, outputs SPDX and CycloneDX ([ScanCode](https://github.com/aboutcode-org/scancode-toolkit))
   - **go-license-detector**, about 400 SPDX licences, claims 99% detection ([go-license-detector](https://github.com/go-enry/go-license-detector); maintenance status unclear)
9. **Secret scanning** of every draft and of the scraper's own folder:
   - **gitleaks** (`gitleaks dir`, MIT licence, SARIF/JSON output) ([gitleaks](https://github.com/gitleaks/gitleaks))
   - **TruffleHog** if we want to check whether a found secret is live (AGPL-3.0) ([TruffleHog](https://github.com/trufflesecurity/trufflehog))
10. **SBOM.** For each approved script, keep a small SBOM made with **syft** (SPDX or CycloneDX JSON, Apache 2.0) ([syft](https://github.com/anchore/syft)), and check it against OSV.
11. **Sandbox for test runs, only after the automatic checks, and never on the live server.** Options:
    - **Docker rootless**: daemon and containers run as a normal user ([Docker rootless](https://docs.docker.com/engine/security/rootless/)). Run with no network, a read-only root, all capabilities dropped, and memory, PID and time limits.
    - **gVisor (`runsc`)**: a user-space kernel used as a Docker runtime. Stronger isolation, but more cost per system call ([gVisor](https://gvisor.dev/docs/)).
    - **bubblewrap**: unprivileged, uses user namespaces. "Not a complete, ready-made sandbox", so the policy is ours to write ([bubblewrap](https://github.com/containers/bubblewrap)).
    - **nsjail**: namespaces, cgroups, rlimits and seccomp-bpf in one tool ([nsjail](https://github.com/google/nsjail)).
    - **firejail: avoid.** It is setuid root and has a long CVE record; critics call it a privilege-escalation risk ([firejail discussion](https://github.com/netblue30/firejail/discussions/4601), [Alpine issue](https://gitlab.alpinelinux.org/alpine/aports/-/issues/12635)).
    - My suggestion: rootless Docker with gVisor on a small separate machine, or a Linux VM on the Mac. Whether Ubuntu's AppArmor rules on unprivileged user namespaces affect bubblewrap or rootless Docker on the server is **[unverified]**.
12. **Least privilege on the server**, using systemd options ([systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)):
    - a dedicated `scraper` user
    - `ProtectSystem=strict` with `ReadWritePaths=` only for the scraper folder
    - `ProtectHome=`, `PrivateTmp=`, `NoNewPrivileges=yes`, `RestrictAddressFamilies=AF_INET AF_INET6`
    - `SystemCallFilter=@system-service`
    - no read access to the Django project, database or `.env`
13. **Keys.**
    - Load the Anthropic key with `LoadCredentialEncrypted=`. Credentials are readable only by the service, are not inherited by child processes, sit in non-swappable memory and are released when the service stops ([systemd credentials](https://systemd.io/CREDENTIALS/)).
    - Use a **separate Anthropic workspace** with its own key and spend limit, so the scraper cannot spend the site's budget ([rate limits: workspaces](https://platform.claude.com/docs/en/api/rate-limits)).
    - The GitHub token is fine-grained with public read only, and expires in 90 days.
14. **Digest links are safe links.** The morning page shows repo names as plain text plus a "risk" badge, never auto-embedded images or scripts from the source, and marks any item with a risk flag in red.

---

## 7. From distilled ideas to scripts, and the morning digest

**What the writer is given:**
- EarthLight's script skeleton: argparse with `--check` (default, read-only, prints what would change), `--apply`, `--undo` (restores from a backup made by `--apply`), a report written to `reports/`, and a `tests/test_<name>.py` file
- the house style (no em dashes in text, plain English, keys never printed)
- the reader's JSON for one idea
- the dependency allow-list

**What the writer must return** (structured output):
- `script_name`, `purpose`, `risk_level`
- `files` (path and content)
- `tests`
- `what_check_shows`, `what_undo_restores`
- `new_dependencies` (expected to be empty)
- `manual_section_to_update` (this follows the standing rule that the Manual is updated after every site change)

**Automatic evaluation, in order.** Any failure stops the draft and the reason goes into the digest.
1. Schema valid.
2. `ruff check` and `ruff format --check`. Ruff has over 900 rules and replaces Flake8, Black and isort ([ruff docs](https://docs.astral.sh/ruff/)).
3. Import allow-list check (an AST scan, no execution).
4. gitleaks on the draft.
5. A second model call (Sonnet 5.5, fresh context) answers fixed questions: does it touch only what `purpose` says? Does `--check` write anything? Does `--undo` really restore? Any network calls?
6. In the sandbox: `pytest`, then `--check`, then `--apply` and `--undo` against a throwaway copy of fake data, then a diff showing that undo restored the copy byte for byte.

**Morning digest** (Owner Console page plus a short email):
- the night's cost and item counts
- top 10 items, each with a one-line "why it matters to EarthLight" and a risk badge
- security news from OSV for our pinned versions (Django, Python, key packages)
- release notes from the watch list (Python, Django, Anthropic)
- 0 to 3 draft scripts, with test results and a link to the diff
- buttons: useful / not useful / build this / never show this source again. These feed back into the score weights.

**How others do it:** existing open-source digests use the same two-stage shape:
- **AI Digest**: a cheap model scores 0 to 10, then a stronger model summarises the top N, and the result goes out as an HTML email ([AI Digest](https://github.com/Pappet/ai_digest)).
- **Horizon**: fetches from HN, Reddit, RSS and GitHub, merges duplicates across platforms, scores with an LLM, enriches the top items and runs as a daily GitHub Actions job ([Horizon](https://github.com/Po1nt9/Horizon)).
- Neither drafts code. The idea-to-script step with a sandbox and human gate is the new part here.

---

## 8. Scheduling: server or Mac, and resource limits

| Point | OVH server (systemd timer) | Mac (launchd) |
|---|---|---|
| Always on? | Yes | No. If asleep, launchd runs the job on wake and merges missed runs into one ([launchd.plist](https://keith.github.io/xcode-man-pages/launchd.plist.5.html)). Behaviour when powered off is not documented there. |
| Catch-up of missed runs | `Persistent=true` runs a missed job when the timer comes back ([systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)) | Coalesced on wake |
| Spread load | `RandomizedDelaySec=` ([systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)) | n/a |
| Resource caps | `CPUQuota=100%` (one of 4 cores), `MemoryMax=1500M`, `MemoryHigh=1200M`, `IOWeight=50`, `TasksMax=64` ([resource control](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)), plus `Nice=10` | `Nice`, `LowPriorityIO`, `ProcessType=Background` ([launchd.plist](https://keith.github.io/xcode-man-pages/launchd.plist.5.html)) |
| Keys | `LoadCredentialEncrypted=` ([systemd credentials](https://systemd.io/CREDENTIALS/)) | macOS Keychain (fits the Secret Memories idea: Apple holds the secret) |
| Risk to the live site | Must be capped and isolated as above | None |

**Recommendation:**
- **Server:** fetch, dedupe, score, the Claude batches and the digest. The site already calls the Claude API from there, and it is always on. Schedule at about 03:10 Vancouver time. systemd calendar specs accept a time zone name, for example `OnCalendar=*-*-* 03:10:00 America/Vancouver` **[confirm the server's systemd version supports it]**.
- **Sandbox runs:** not on the live server. Either a Linux VM or container on the Mac that has no keys and no network, started by launchd at about 06:00, or a small separate VPS.
- **Mac launchd job:** a 5-minute copy of `scraper.db` to the Mac, matching how the Ledger Journal copy works.

**Night timeline** (Vancouver; batches usually finish in under 1 hour, but can take up to 24):
- 03:10 fetch (about 15 to 30 minutes, mostly the GH Archive download)
- 03:45 submit the Haiku batch
- poll every 5 minutes
- submit the Sonnet batch
- submit the Opus batch
- 06:00 sandbox tests
- 06:45 digest

If a batch is late, the digest goes out anyway with "still processing" and updates later.

---

## 9. Phased build outline

Each phase ends with a `--check`, an `--undo`, a report, a Manual update and Michael's OK before the next phase.

| Phase | What | AI cost | Done when |
|---|---|---|---|
| 0. Decide | Answer the open questions; create a separate Anthropic workspace with a spend limit; make a fine-grained GitHub token; pick a sandbox host | 0 | Keys stored as credentials, nothing running |
| 1. Fetch and store only | systemd timer, `scraper` user and hardening; fetchers for GH Archive, HN Algolia, Lobsters, arXiv RSS, HF, PyPI, Python, Django, Node feeds, Anthropic release notes, OSV for our versions; ETag cache; SQLite; plain-arithmetic score; a plain morning page with no AI | 0 | One week of clean runs, under 30 minutes, under 1.5 GB RAM |
| 2. Dedupe and trust signals | URL canonicalisation, MinHash, optional FastEmbed; Scorecard, deps.dev, repo and owner age; sanitiser with hidden-text flag | 0 | Duplicates under 5% on a hand-checked sample |
| 3. Reader models | Haiku triage and injection screen, Sonnet short-list summaries, all via Batches with structured outputs and cached prompts; cost logged per run | about $0.50 to $1.50 a night | Michael finds the digest useful on most days for 2 weeks |
| 4. Writer and sandbox | Opus drafts (max 3), second-model review, ruff, AST import check, gitleaks, sandbox pytest and check/apply/undo test; review queue in the Owner Console | plus about $0.45 a night | A draft passes all gates and Michael approves one |
| 5. Feedback and tuning | Useful / not-useful buttons change weights; monthly re-read of the pricing page; quarterly red-team with planted injection READMEs | small | Steady cost, fewer "not useful" marks |

---

## 10. Open questions for Michael

1. **How many items a night?** 100, 500 or 2,000 (about US$19, $37 or $102 a month as costed; $43 for 2,000 with a cap). I suggest 500 with a cap of 50 deep reads.
2. **Monthly spend limit** for the scraper's own Anthropic workspace? I suggest US$60.
3. **Where do sandbox runs happen?** A VM or container on the Mac (free, but the Mac must be awake), or a small separate VPS (always on, adds a monthly cost)?
4. **Topics to favour.** Django and Python, security, SQLite, OCR, video (Reel-Cut), quantum (Quantum Blackboard), AI tools? Anything to exclude?
5. **Digest delivery.** Owner Console page only, or also email? What time?
6. **How many draft scripts a night** can you review? I assumed 3.
7. **New dependencies.** Is the rule "only packages we already use, anything new needs your yes" right?
8. **GitHub token.** OK to create a fine-grained, public-read-only token with a 90-day expiry, kept as an encrypted systemd credential on the server?
9. **Keep a copy on the Mac** of the scraper database (as with the Ledger Journal)?
10. **Should the scraper also watch EarthLight's own dependencies** (OSV plus release feeds) and put "update available / security fix" at the top of the digest? This is cheap and high value.

---

## Uncertain items, collected

- BigQuery on-demand price (about US$6.25 per TiB) was not readable from the pricing page; only the "1 TB free per month" from GH Archive is confirmed.
- HN Algolia limit (about 10,000 per hour per IP) is from a secondary guide.
- crates.io "1 request per second" crawler rule is from memory; the page did not render.
- The November 2026 fake-app wave on GitHub comes from a search summary; the article itself refused my fetch.
- Slopsquatting figures are from secondary reports of a USENIX Security 2025 paper.
- Structured outputs inside batches is inferred (not on the list of unsupported batch parameters).
- Storage and CPU estimates are my arithmetic, not benchmarks.
- Exchange rate to CAD not checked.

## Live checks I made (15 Dec 2026)

- **GH Archive:** hourly files for 10 Dec 2026 are 4.3 MB and 4.0 MB.
- **APIs that answered:** `api.github.com` (with ETag and rate-limit headers), HN Algolia `search_by_date`, Lobsters `hottest.json`, HN Firebase `topstories`, Hugging Face `daily_papers` and `models?sort=trendingScore`, arXiv `export.arxiv.org` query, npm `replicate.npmjs.com/registry/_changes`, crates.io `/api/v1/summary`, OSV `/v1/query`, deps.dev v3, OpenSSF Scorecard.
- **ETags:** PyPI `updates.xml` returns one.
