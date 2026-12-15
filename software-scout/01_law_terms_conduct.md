# Software Scraper: the law, the terms, and a code of conduct

Research file 01 of the "software scraper" project (nightly job that reads news about new code and tools, mainly GitHub, asks Claude to distill it, and drafts scripts).

- Prepared: 15 Dec 2026, overnight, by Claude for Michael (EarthLight, BC sole proprietorship).
- Status: research only. Nothing has been built.
- **This is research, not legal advice.** It summarises public terms and court decisions as read on the date shown. Terms change often. Before EarthLight runs anything that publishes, sells or charges for results, a Canadian lawyer should look at sections 3 and 5.
- Every source below was read on **15 Dec 2026** unless the row says otherwise. Where a site blocked the fetcher, the row says "secondary source" and the fact should be checked by hand.
- Note on method: the web search budget for this night ran out partway through, so a few topics (Mastodon instance rules beyond the API defaults, slopsquatting research, BC PIPA guidance) rest on official pages fetched directly or on Claude's background knowledge, marked as such.

---

## 1) Summary

1. **The job can be done lawfully**, if it reads through official APIs and feeds, identifies itself, stays well under published rate limits, ignores personal data, and treats everything it reads as *ideas to learn from*, not code to copy.
2. **GitHub is the main source, and the API is the right door.** GitHub's terms allow lawful use of public repositories, but the Acceptable Use Policy limits scraping to research (with open-access publication) and archiving, and bans using any collected data for spam or selling personal data. Its robots.txt says "If you would like to crawl GitHub contact us" and points to the API. A personal access token gives 5,000 REST requests an hour; search is 30 a minute (code search 10 a minute). A nightly digest needs perhaps a few hundred requests, so the limits are not a practical problem.
3. **Copyright is the real risk, not access.** Reading public code is fine. Copying it into EarthLight's scripts is not, unless the license allows it and its conditions are met. A repository with no license is "all rights reserved". GPL or AGPL code copied into a script makes that script GPL or AGPL when distributed. The safe pattern: learn the idea, write fresh code, record sources, run a similarity check, and never paste blocks without a license check.
4. **Canada:** the Copyright Act's fair dealing for "research, private study, education" helps for reading and summarising, but is decided case by case (CCH, 2004 SCC 13, six factors) and does not cover reusing code in a product. Canada has no text-and-data-mining exception. Ottawa consulted on AI and copyright (What We Heard report, Feb 2025), a Commons committee called for consent and licensing (April 2026), and the June 2026 national AI strategy did not mention copyright. So the law is unsettled; caution is the right default.
5. **US cases (context only):** Doe v. GitHub (9th Cir., 16 Sep 2026) rejected the DMCA "stripped attribution" theory against Copilot, but contract (license breach) claims and plain infringement remain possible. Bartz v. Anthropic found training fair use but pirated copies not, and settled for US$1.5 billion. Thomson Reuters v. Ross (3rd Cir., 29 Sep 2026) found copying to build a *competing* tool was not fair use. Lesson: lawful sources, no copying of expression, no competing substitutes.
6. **Anthropic's rules fit this job.** API use under the Commercial Terms is allowed for automation (the Consumer Terms ban bots on claude.ai, so the job must use an API key, never the chat app). EarthLight must have the rights to what it sends in, must not use Claude to infringe IP or write malware, and owns the outputs. The Message Batches API halves the cost and suits a nightly job (most batches done within 1 hour, max 24 hours).
7. **Other sources each have their own rule:** arXiv wants one request every 3 seconds; npm wants 1 per second or less; PyPI wants a User-Agent with contact info and RSS for "what's new"; Stack Exchange now forbids automated gathering for generative AI without written consent; Product Hunt forbids commercial use without asking; X now charges per post read; Reddit needs pre-approval. The simplest lawful set is: GitHub API, Hacker News API, arXiv API, PyPI RSS, npm registry, project release feeds, and blog RSS.
8. **Privacy:** scraped pages contain names and emails. Canadian regulators say public personal data is still covered by privacy law (OPC joint statement, 28 Oct 2024). The bot should not collect, store or use personal data beyond a username in a source link.
9. **Security:** code found online must never run automatically. Claude's drafts must be reviewed by a human, run in a sandbox first, and checked for invented package names. Scraped text can also contain hidden instructions aimed at Claude (prompt injection), so the distilling step must treat source text as data only.

---

## 2) Source table

Legend for "Allowed?": **Yes** = allowed for this job if the limits are followed; **Conditional** = allowed with an extra condition; **Avoid** = skip for now.

### 2a. GitHub

| Source | Allowed? | How | Limits | Key terms (brief quotes) | URL (read 15 Dec 2026) |
|---|---|---|---|---|---|
| GitHub Acceptable Use Policies, s.7 Information Usage | Conditional | Use the API; if scraping, only for research or archiving | n/a | "Scraping refers to extracting information from our Service via a automated process." "Researchers may use public, non-personal information from the Service for research purposes, only if any publications resulting from that research are open access." "Archivists may use public information from the Service for archival purposes." No spam, no "selling personal data" to recruiters and job boards. Use "must comply with the GitHub Privacy Statement." | https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies |
| GitHub AUP s.4 and s.9 (spam, excessive use) | Yes, if light | Stay far below limits | GitHub may "suspend your Account, throttle ... or otherwise limit your activity" | Bans "using our servers for any form of excessive automated bulk activity." | same as above |
| GitHub Terms of Service, s.H (API Terms) | Yes | Token, one account | Per rate limits | "Abuse or excessively frequent requests to GitHub via the API may result in temporary or permanent suspension." No sharing tokens to exceed limits; no downloading user data for spam or selling personal info. | https://docs.github.com/en/site-policy/github-terms/github-terms-of-service |
| GitHub ToS s.D.5 and D.8 (public repos) | Read: yes. Copy: license only | Read code; do not reuse without license | n/a | Public repo grants other users a license to "use, display, perform and reproduce (by forking) Your Content through the Service." D.8: terms "do not restrict lawful access to or use of the contents of public repositories by third parties." | same as above |
| GitHub ToS s.B.3 (machine accounts) | Yes | One free machine account, owned by a human | One free machine account per person | Owner stays responsible for all actions of the machine account. | same as above |
| GitHub ToS s.D.4 (AI) | Context | n/a | n/a | Users grant GitHub rights to parse and copy content "including by training AI Features." (Applies to GitHub, not to EarthLight.) | same as above |
| REST API rate limits | Yes | Personal access token (fine-grained, read-only) or GitHub App | Unauthenticated 60/hour; token 5,000/hour; GitHub App 5,000 to 12,500/hour. Secondary: max 100 concurrent, 900 points/minute, 90 s CPU per 60 s, 80 content-creating requests/minute and 500/hour | "You should not retry your request until after the time specified by the x-ratelimit-reset header." On secondary limits, "wait for at least one minute," then back off exponentially. "Continuing to make requests while you are rate limited may result in the banning of your integration." | https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api |
| GraphQL API limits | Yes | Token | 5,000 points/hour per user; 2,000 points/minute; 100 concurrent; max 500,000 nodes per call; 10 s timeout | `first`/`last` must be 1 to 100. | https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api |
| Search API | Yes | Token | 30 requests/minute (authenticated); 10/minute (unauthenticated); **code search 10/minute**; max 1,000 results per search; query max 256 chars, max 5 AND/OR/NOT | `incomplete_results` true on timeout. | https://docs.github.com/en/rest/search/search |
| github.com/robots.txt | Crawling HTML: Avoid | Use the API instead | Named AI bots allowed with 1 s crawl delay; Bytespider banned | "If you would like to crawl GitHub contact us via https://support.github.com?tags=dotcom-robots". Points to "an extensive API". Disallows `/*/raw/`, `/*/archive/`, `/*/blame/`, zipball, tarball, `/gist/`, and pages with `?q=` (search). | https://github.com/robots.txt |
| GitHub General Privacy Statement (effective 27 Apr 2026) | n/a | Do not harvest personal data | n/a | Current text focuses on GitHub's own handling. Older versions (2017, 2018) said compilers of GitHub data "may only use any public-facing Personal Information you gather for the purpose for which our user has authorized it," e.g. a public email "for the purpose of identification and attribution" must not be used "for commercial advertising." The AUP keeps the obligation. | https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement ; archive: https://webarchive.library.unt.edu/web/20170119075848mp_/https://help.github.com/articles/github-privacy-statement |
| GitHub Copilot / AI terms | Context | n/a | n/a | Copilot is governed by the "GitHub Generative AI Services Terms" or s.J of the ToS. Copilot's "code referencing" checks suggestions against public code (about 150 characters of context) and shows "matching file URLs and any detected licenses"; matches occur in "less than one percent" of suggestions. A model for EarthLight's own similarity check. | https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features ; https://docs.github.com/en/copilot/concepts/completions/code-referencing |
| GitHub Actions security hardening | Neighbouring rule | If the job ever runs in Actions | n/a | "Pin references to actions to a commit SHA." Set `GITHUB_TOKEN` "to read access only." Put untrusted inputs in environment variables to avoid script injection. | https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions |

### 2b. Anthropic (Claude API)

| Source | Allowed? | How | Limits | Key terms | URL (read 15 Dec 2026) |
|---|---|---|---|---|---|
| Usage Policy (effective 8 Dec 2026) | Yes | API | n/a | Do not "infringe, misappropriate, or violate the intellectual property rights of a third party." No malware, exploit tools, or unauthorized access. No collecting private information without permission or compiling personal data from multiple sources. No "automation for spammy behavior." Presenting AI-assisted work without attribution is treated as plagiarism. | https://www.anthropic.com/legal/aup |
| Commercial Terms (effective 17 Jun 2025) | Yes | API key | n/a | "Customer ... owns its Outputs." Customer "represents and warrants that it has all rights and permissions required to submit Inputs." No building a competing model or reselling the Services. "Anthropic may not train models on Customer Content from Services." Anthropic gives an IP indemnity for authorized use (not for modifications or combinations). | https://www.anthropic.com/legal/commercial-terms |
| Consumer Terms (effective 8 Oct 2025) | Do not automate claude.ai | Use API key only | n/a | Bans access "through automated or non-human means, whether through a bot, script, or otherwise," except "when you are accessing our Services via an Anthropic API Key." | https://www.anthropic.com/legal/consumer-terms |
| API rate and spend limits | Yes | Respect 429 and `retry-after` | Per tier (Start tier, e.g. Opus 5.5: 4,000 RPM, 2M input tokens/min); monthly spend caps (Start US$500, Build US$1,000, Scale US$200,000); "ramp limits" on sudden bursts | "When the response has a retry-after header, wait that many seconds before retrying." For bulk jobs: "Start scheduled or bulk jobs at a low rate and spread requests evenly." Spend-cap 429s have no retry-after; retries fail until next month. | https://platform.claude.com/docs/en/api/rate-limits |
| Message Batches API | Yes, recommended | Submit one nightly batch | 100,000 requests or 256 MB per batch; Start tier 1,000 RPM and 200,000 requests in queue; not subject to ramp limits | "reducing costs by 50 percent"; "most batches completing within 1 hour"; "Batches expire if processing does not complete within 24 hours"; results "available for 29 days." Not eligible for zero data retention ("29-day retention"). | https://platform.claude.com/docs/en/build-with-claude/batch-processing |

### 2c. Other sources the job might read

| Source | Allowed? | How | Limits | Key terms | URL (read 15 Dec 2026) |
|---|---|---|---|---|---|
| Hacker News API (Firebase) | Yes | Official API | "There is currently no rate limit." Be polite anyway (cache, a few hundred calls a night) | Repo under MIT license; no separate terms on the page. Comment text is still the commenters' copyright: link, do not republish. | https://github.com/HackerNews/API |
| arXiv API | Yes | Official API, one connection | "no more than one request every three seconds, and limit requests to a single connection at a time" | Metadata is CC0. "e-prints from arXiv are subject to all applicable copyright protections. The redistribution of e-prints requires permission." Must not "represent your project as endorsed or supported by arXiv.org." | https://info.arxiv.org/help/api/tou.html |
| PyPI | Yes | RSS feeds and JSON API | "no rate limiting of PyPI APIs at the edge," but PyPI may ban "irresponsible activity"; avoid "thousands" of requests "in a short amount of time" | "Set your consumer's User-Agent header to uniquely identify your requests. Adding your contact information ... would be helpful." "For periodically checking for new packages ... use our RSS feeds." | https://docs.pypi.org/api/ |
| npm registry | Yes | Registry API or replication | "keep their request velocity to 1 request per second or less" | High-velocity crawling may get your "IP, user-agent or both" banned. Prefers CouchDB replication. | https://docs.npmjs.com/policies/crawlers ; https://docs.npmjs.com/policies/terms |
| Reddit Data API | Avoid for now | OAuth app after approval | 100 queries/minute per OAuth client ID, averaged over 10 minutes (secondary source) | User-Agent must be `<platform>:<app ID>:<version> (by /u/<username>)`. Commercial use needs a separate agreement (reported US$0.24 per 1,000 calls). Since late 2025 the "Responsible Builder Policy" requires approval before production access. Developer Terms (since 2023) bar using content to train models without permission. **Secondary source: Reddit's own pages blocked the fetcher; check by hand.** | https://data365.co/blog/reddit-api-limits ; https://www.redditapis.com/blogs/reddit-data-api-2026 ; official: https://redditinc.com/policies/developer-terms |
| Stack Exchange / Stack Overflow | Avoid automated gathering | Link to questions only; API with key if ever needed | API: 300 requests/day without key, 10,000 with key; over 30 requests/second per IP is treated as abuse; obey the `backoff` field (secondary source) | Content is CC BY-SA (attribution plus share-alike). 2024: data dump moved behind login, licensed non-commercial and no LLM training; the AUP reportedly bars automated gathering for generative AI "unless you have express prior written consent." Stack Overflow blog (30 Sep 2024): "block lists, rate limiting, and gated archive access"; academic research still allowed. | https://stackoverflow.blog/2024/09/30/ongoing-community-data-protection/ ; https://www.devclass.com/development/2024/07/30/stack-exchange-restricts-access-to-dump-of-user-contributed-data-critics-complain-this-contradicts-license/1625192 ; https://apis.io/rate-limits/stackexchange/stackexchange-rate-limits/ |
| Product Hunt API v2 | Avoid (commercial) | Ask first | 6,250 complexity points per 15 min (GraphQL); 450 requests per 15 min (other) | "The Product Hunt API must not be used for commercial purposes. If you would like to use it for your business, please contact us at hello@producthunt.com." | https://www.producthunt.com/v2/docs ; https://www.producthunt.com/v2/docs/rate_limits/headers |
| X (Twitter) API | Avoid (cost) | Pay per use | US$0.005 per post read; no free tier for new developers; Basic plan closed to new sign-ups (Feb 2026 change) | Cost alone rules it out for a nightly digest. | https://docs.x.com/x-api/getting-started/pricing |
| Mastodon | Conditional | Public timelines or hashtag feeds of instances that allow it; check each instance's rules page | Defaults: 300 calls per 5 minutes per account and per IP; instances may change this | Instances set their own rules; many forbid scraping or AI use in their "about" page. Mark the account as a bot if posting. (Instance rules not surveyed tonight.) | https://docs.joinmastodon.org/api/rate-limits/ |
| RSS / Atom feeds (blogs, release notes) | Yes | Conditional GET (`If-Modified-Since`, `ETag`), poll at most a few times a day | Respect `Cache-Control`, `Retry-After` | Feeds are published for machine reading. Use the title, link and a short summary; do not republish full posts. (Background norm, not a formal rule.) | n/a |
| Common Crawl | Conditional | Download from their bucket | n/a (ToU last updated 7 Mar 2024) | Crawled content "may be subject to separate terms of use"; users must "respect the copyrights and other applicable rights of third parties"; users indemnify Common Crawl for AI and ML use. Too large for this job. | https://commoncrawl.org/terms-of-use |

### 2d. Law and norms

| Source | What it means for the job | Key terms | URL (read 15 Dec 2026) |
|---|---|---|---|
| Canada Copyright Act s.29 (fair dealing) | Reading and summarising for research is likely fair dealing; copying code into a product is not covered | "Fair dealing for the purpose of research, private study, education, parody or satire does not infringe copyright." (Official page blocked the fetcher; wording is the well-known text of s.29, check by hand.) Software is protected as a literary work. | https://laws-lois.justice.gc.ca/eng/acts/C-42/section-29.html |
| CCH Canadian v. Law Society of Upper Canada, 2004 SCC 13 | Fairness test | Six factors: "purpose, character, amount, nature, effect, and alternatives to the dealing." Commercial research may be less fair than charitable research. | https://www.ualberta.ca/en/copyright/intro-to-copyright-law/fair-dealing/index.html ; https://en.wikipedia.org/wiki/CCH_Canadian_Ltd_v_Law_Society_of_Upper_Canada |
| ISED consultation, What We Heard (11 Feb 2025) | No TDM exception exists; policy unsettled | Covered TDM for training, authorship of AI output, and liability. About 1,000 responses. Culture groups oppose a broad TDM exception; tech firms want one. | https://publications.gc.ca/site/eng/9.947840/publication.html ; https://ised-isde.canada.ca/site/strategic-policy-sector/en/node/455 |
| Canada AI strategy "AI for All" (4 Jun 2026) and Heritage committee report (Apr 2026) | Still no rule | Strategy does not mention copyright; committee recommended transparency, consent and licensing. | https://www.mccarthy.ca/en/insights/blogs/techlex/ai-for-all-canada-s-ai-strategy-overlooks-copyright-and-generative-ai ; https://www.michaelgeist.ca/2026/04/ai-without-canada-why-the-heritage-committees-ai-report-could-lead-to-less-canadian-content-in-the-training-data/ |
| PIPEDA | Applies to personal info in commercial activity crossing provincial or national borders | "all businesses that operate in Canada and handle personal information that crosses provincial or national borders in the course of commercial activities are subject to PIPEDA." | https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/ |
| BC Personal Information Protection Act (PIPA) and Regulation s.6 | Applies to a BC sole proprietor's business; "public" sources are narrow | Organization includes "a person." Collection without consent only if "available to the public from a source prescribed" (s.12(1)(e)). Prescribed sources: phone directories, professional or business directories, public registries, and "a printed or electronic publication that is available to the public, including a magazine, book or newspaper." A GitHub profile is not clearly on the list. | https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01 ; https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/473_2003 |
| OPC and 15 other regulators, Concluding Joint Statement on data scraping (28 Oct 2024) | Personal data on public pages is still protected | "Publicly accessible personal data is still subject to data protection and privacy laws in most jurisdictions." Those who scrape need a lawful basis and transparency. | https://www.priv.gc.ca/en/opc-news/speeches/2024/js-dc_20241028/ |
| Criminal Code s.342.1 (unauthorized use of computer) | Do not bypass blocks, logins or limits | Offence to obtain "any computer service" "fraudulently and without colour of right"; up to 10 years. Using fake accounts, stolen tokens, or evading bans could fit. | https://laws-lois.justice.gc.ca/eng/acts/C-46/section-342.1.html |
| Competition Act (Canada) | Indirect | Not a scraping law. Relevant only if EarthLight publishes misleading claims (e.g. "tested and safe" scripts that were not tested). (Background, not researched tonight.) | n/a |
| US CFAA: Van Buren (2021) and hiQ v. LinkedIn | Public pages are not "without authorization"; but contract claims bite | 9th Cir.: CFAA "without authorization" does not apply to public websites. But hiQ lost on breach of the user agreement and fake accounts, ending in a US$500,000 consent judgment and permanent injunction (Dec 2022). | https://www.proskauer.com/blog/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case ; https://en.wikipedia.com/wiki/HiQ_Labs_v._LinkedIn |
| Meta v. Bright Data (N.D. Cal., 23 Jan 2024) | Logged-out scraping of public data not bound by ToS; logged-in is | Meta's terms did not bar "logged-off scraping of publicly available data." Lesson: when EarthLight logs in or uses a token, it **is** bound by the terms. | https://blog.ericgoldman.org/archives/2024/01/game-on-bright-data-scores-major-victory-in-web-scraping-dispute-with-meta-guest-blog-post.htm ; https://www.fbm.com/business-litigation/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/ |
| Doe v. GitHub (9th Cir., 16 Sep 2026) | AI output lacking attribution is not a DMCA 1202(b) "removal"; license and infringement claims remain | Section 1202 applies when CMI is "intentionally remov[ed]" from existing works, not to new works. "contract claims against the AI companies are still in play." | https://www.eff.org/deeplinks/2026/09/victory-appeals-court-rejects-expansive-new-copyright-claim ; https://www.ropesgray.com/en/insights/alerts/2026/09/ninth-circuit-rules-generative-ai-outputs-are-not-stripped-copies-under-the-dmca |
| Bartz v. Anthropic (N.D. Cal. 2025; settlement approved 2026) | Lawful sourcing matters | Training on books held fair use; building a library from pirated copies was not; US$1.5 billion settlement, about US$3,000 per book. | https://www.npr.org/2025/09/05/nx-s1-5529404/anthropic-settlement-copyright-ai-authors ; https://www.jurist.org/news/2026/07/judge-approves-record-1-5-billion-settlement-involving-anthropic/ |
| Kadrey v. Meta (N.D. Cal., June 2025) | Narrow win for Meta | Fair use on that record, but the court warned the ruling "does not stand for the proposition that Meta's use ... is lawful." | https://www.copyright.gov/fair-use/summaries/Kadrey-v-Meta-Platforms-Inc-788-F-Supp-3d-1028-ND-Cal-2025.pdf ; https://www.nortonrosefulbright.com/en/knowledge/publications/29109e7a/two-us-decisions-find-that-reproducing-works-to-train |
| Thomson Reuters v. Ross (3rd Cir., 29 Sep 2026) | Copying to build a competing tool is not fair use | Use was commercial and "minimally transformative, at best"; harmed the existing market and a licensing market for AI training data. | https://www.niemanlab.org/2026/09/federal-appeals-court-upholds-thomson-reuters-landmark-ai-copyright-win/ ; https://www.americanbar.org/groups/business_law/resources/business-law-today/2026-september/thomson-reuters-v-ross-one-year-later/ |
| EU DSM Directive 2019/790 art. 3 and 4; AI Act art. 53 | Context: the opt-out model | TDM allowed on lawfully accessible works unless rights are reserved "in an appropriate manner, such as machine-readable means." General-purpose AI providers must respect those reservations. Not binding on EarthLight in Canada but a good standard to copy. | https://www.legislation.gov.uk/eudr/2019/790/article/4 ; https://artificialintelligenceact.eu/article/53/ |
| RFC 9309 Robots Exclusion Protocol | Read robots.txt before any HTML fetch | "These rules are not a form of access authorization." Crawlers identify with a product token in User-Agent. Do not cache robots.txt over 24 hours. 5xx on robots.txt means assume full disallow. | https://www.rfc-editor.org/rfc/rfc9309.html |
| IETF AI Preferences (aipref) vocab draft 08 (Sep 2026, expires 18 Mar 2027) | Honour `Content-Usage` signals | Work in progress. Categories: `train-ai`, `ai-use` ("as input to a generative AI model"), `search`; values `y`/`n`. Carried in robots.txt and an HTTP `Content-Usage` header. **EarthLight's job is `ai-use`**: if a site says `ai-use=n`, do not send its text to Claude. | https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-08.html ; https://ietf.org/blog/ai-pref-progress |
| ai.txt / llms.txt | Honour if present | Informal proposals (e.g. draft-car-ai-txt-wellknown). Not standards; treat an opt-out as binding anyway. | https://datatracker.ietf.org/doc/draft-car-ai-txt-wellknown/00/ |

---

## 3) License rules for turning findings into scripts

### 3.1 The basic law

- **Code is copyright.** In Canada a computer program is a literary work. Copyright protects the *expression* (the actual code, its structure and selection), not the *idea*, algorithm, method, or the fact that a tool exists. The same split exists in US law.
- **Public is not free.** "Unless you include a license that specifies otherwise, nobody else can copy, distribute, or modify your work" (choosealicense.com). GitHub's terms give only view and fork rights "through the Service." Source: https://choosealicense.com/no-permission/ (read 15 Dec 2026).
- **Fair dealing covers the reading, not the reuse.** Reading code to learn, and writing a short summary with a link, fits "research" or "private study." Pasting a function into EarthLight's script is reproduction and needs a license.

### 3.2 What each license asks if code *is* reused

| License family | Can reuse? | What you must do | Source (read 15 Dec 2026) |
|---|---|---|---|
| **No license** | No | Link and learn only. Ask the author if you want to reuse. | https://choosealicense.com/no-permission/ |
| **MIT, BSD, ISC** | Yes | Keep notices: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." | https://opensource.org/license/mit |
| **Apache 2.0** | Yes | s.4: give recipients a copy of the license; mark changed files with "prominent notices"; keep "all copyright, patent, trademark, and attribution notices"; carry the NOTICE file text. Patent license ends if you sue over patents in the work. | https://www.apache.org/licenses/LICENSE-2.0 |
| **GPL (v2/v3)** | Only if the whole script can be GPL | If you copy or adapt GPL code into your program, "you must release your program under a license compatible with the GPL" when you distribute it. Private use is allowed: "You are free to make modifications and use them privately, without ever releasing them." | https://www.gnu.org/licenses/gpl-faq.html (#LinkingWithGPL, #GPLRequireSourcePostedPublic) |
| **AGPL** | Avoid in anything on earthlight.ca | Network use counts: modified versions must "offer all users interacting with it over a computer network an opportunity to receive the source." A site script built from AGPL code could force publishing EarthLight's source. | https://www.gnu.org/licenses/gpl-faq.html (#UnreleasedModsAGPL) |
| **CC BY / CC BY-SA (docs, Stack Exchange answers)** | Text yes, with conditions | Attribution: creator, copyright notice, license notice, link, and say if modified. BY-SA: adaptations must use the same or a compatible license; no added restrictions ("You may not offer or impose any additional or different terms"). CC licenses are not meant for code. | https://creativecommons.org/licenses/by-sa/4.0/legalcode.en |
| **CC0 (e.g. arXiv metadata)** | Yes | No conditions; credit is good manners. | https://info.arxiv.org/help/api/tou.html |

### 3.3 The safe-side method (proposed EarthLight rule)

1. **Learn, then write fresh.** Claude's job is to describe *what a tool does and why it matters* in plain words. The script-drafting step works from that description, not from the source code.
2. **Two separate prompts.** Prompt A (distill) may see source text. Prompt B (draft script) sees only Prompt A's summary and EarthLight's own needs. This "clean room" split lowers the chance of copied expression.
3. **No code blocks in the digest.** The nightly digest links to repos; it does not quote more than a line or two of code (and only for comment or review, with the source named).
4. **Record sources.** Each draft script carries a header: what inspired it, the URLs, the license seen on each source, and the date.
5. **License check before any reuse.** If a human decides to reuse actual code, check the license file (via the GitHub API license endpoint), then follow the table above. Default-allow only MIT, BSD, ISC, Apache 2.0 and CC0. Anything else goes to Michael.
6. **Similarity check.** Before a draft is kept, compare it against the source repos it was inspired by (simple token or line matching). Any run of about 150 characters or more that matches is flagged, following the threshold GitHub uses for Copilot code referencing.
7. **Mark AI-written work.** Anthropic's Usage Policy treats unattributed AI-assisted work as plagiarism. Every draft says "Drafted by Claude for EarthLight, reviewed by ..." and the digest says it was AI-assisted.
8. **Respect "no AI" signals.** If a repo or site states it does not want AI use (aipref `ai-use=n`, robots.txt disallow for the bot, a README note), skip it.

---

## 4) Proposed EarthLight bot code of conduct

Name suggestion: **EarthLight Scout**. These are the rules EarthLight would publish (for example at earthlight.ca/bot) and follow.

**Identity**
1. The bot always identifies itself: `User-Agent: EarthLightScout/1.0 (+https://earthlight.ca/bot; contact: <a role address, not a personal email>)`.
2. It uses one GitHub machine account (or a GitHub App) owned by Michael, with a fine-grained read-only token. No fake accounts, no borrowed tokens, no rotating IPs or accounts to dodge limits.
3. It uses the Claude API with EarthLight's own API key. It never automates claude.ai.

**Access**
4. Official APIs and feeds first. HTML pages only when no API or feed exists, and only after reading robots.txt (RFC 9309) and any `Content-Usage` / ai.txt signal.
5. It never logs in to anything except the APIs it has keys for, never bypasses a login, paywall, CAPTCHA, block or technical measure, and stops at the first sign it is not welcome (403, 429 without retry-after, a ban notice).
6. It runs once a night, in Vancouver night hours, at a fraction of each limit. Targets:
   - GitHub REST: under 1,000 requests a night (limit 5,000/hour); search at most 1 request every 6 seconds (limit 30/minute; code search 10/minute); never concurrent.
   - arXiv: 1 request every 3 seconds or slower, one connection.
   - npm: 1 request per second or slower. PyPI: RSS feeds, not crawling.
   - HN: a few hundred item reads a night, cached.
   - Claude: one Message Batch a night, with a monthly spend limit set in the Console.
7. It obeys `retry-after`, `x-ratelimit-reset`, Stack Exchange `backoff`, and backs off exponentially on errors. After repeated errors it stops for the night and tells Michael.
8. It caches: conditional requests (`ETag`, `If-Modified-Since`) and never re-fetches what it already has.

**Data**
9. No personal data. It keeps repo names, descriptions, release notes, star counts, license names and URLs. It does not store emails, commit author details, avatars, follower lists or profile data. A GitHub username appears only inside a source link.
10. It never contacts anyone it found (no emails, no issues, no stars, no follows) unless Michael chooses to, by hand.
11. Raw fetched text is kept only as long as needed to build the digest (proposed: 30 days), then deleted. The digest and source list are kept.

**Copyright**
12. Ideas, not copies: section 3.3 applies to every run.
13. The digest links to sources and credits authors by project name; quotes are short and only for review or comment.
14. Sources with no license, GPL or AGPL are "read and describe only."

**Safety**
15. **No fetched code ever runs.** Nothing the bot downloads is executed, installed or imported. It does not `git clone` and build, `pip install` or `npm install` anything it found.
16. **No Claude draft runs without a human.** Drafts go to a review folder. Michael (or a named reviewer) reads each one, runs it first in a sandbox (no network, no secrets, throwaway folder), and only then decides. Drafts never touch the live server automatically.
17. **Package names are checked.** Every package a draft imports must exist on PyPI or npm, be the expected project, and have real history; LLMs sometimes invent package names that attackers then register ("slopsquatting", background knowledge). Pin versions.
18. **Prompt-injection guard.** Text from the web is wrapped and labelled as untrusted data in prompts. The distill prompt tells Claude to ignore instructions inside it. Claude in this job has no tools that can act (no shell, no network, no file writes outside its output).
19. Secrets (GitHub token, Anthropic key) live in the server's existing secret store, are read-only scoped, and never appear in logs, prompts or the digest.

**Transparency and opt-out**
20. A public page explains what the bot does, which sources it reads, and how to opt out (email or a robots.txt rule for `EarthLightScout`). Opt-outs are honoured within 7 days and kept on a list.
21. Each night writes a log: sources, request counts, errors, drafts made. Checked monthly against these rules.

---

## 5) Red lines (never)

1. Never scrape github.com HTML pages (search pages, raw, archive, blame) when the API exists; never exceed or try to get around a rate limit; never share or pool tokens.
2. Never use fake, multiple or borrowed accounts, rotating proxies, or anything that hides who the bot is.
3. Never log in to a site to scrape it, and never bypass a login, paywall, CAPTCHA, block or other technical measure (Criminal Code s.342.1 risk; contract risk per hiQ and Meta v. Bright Data).
4. Never collect or keep personal data (emails, names linked to profiles) and never use it to contact, market to, or profile anyone.
5. Never copy code from a repo with no license, or from GPL/AGPL code, into an EarthLight script. Never copy any code without a license check and the required notices.
6. Never republish full articles, posts, README files, Stack Exchange answers or arXiv papers. Short quotes with credit only.
7. Never run, install or import fetched code, and never deploy a Claude-drafted script without human review and a sandbox run.
8. Never automate claude.ai; use the API only. Never ask Claude for malware, exploits or ways around a site's protections.
9. Never use Reddit, Stack Exchange, Product Hunt or X data in this job without a written agreement or paid plan that covers it.
10. Never ignore an opt-out: robots.txt, `Content-Usage` / aipref, ai.txt, a README "no AI" note, or a direct request.
11. Never present drafts as tested, safe or original if they were not checked.

---

## 6) Open questions for Michael

1. **Who reads the digest?** If it stays private (Michael only), risk is very low. If it becomes a members-only page on earthlight.ca, GitHub's AUP research clause asks that research publications be **open access**; a paywalled digest may not fit. Option: keep the digest free to read, or rely only on the API terms and link-only summaries.
2. **Will any generated script be published, sold or shared?** Private use changes the GPL picture (no distribution, no duty). Publishing or using scripts on the live site (AGPL) raises it.
3. **Which sources for version 1?** Suggested: GitHub API, Hacker News API, arXiv API, PyPI RSS, npm registry, a hand-picked list of blog and release RSS feeds. Skip Reddit, Stack Exchange, Product Hunt, X and Mastodon for now. Agree?
4. **GitHub identity:** a separate machine account, or a GitHub App under Michael's account? (An App has its own limits and clearer separation; a machine account is simpler.)
5. **Reviewer:** who reviews and sandbox-tests drafts before anything runs, and where is the sandbox (the Mac, or a throwaway container on the server)?
6. **Bot page and contact:** OK to publish earthlight.ca/bot with a role email for opt-outs?
7. **Budget:** what monthly Claude spend limit should be set for this job (Message Batches at half price)?
8. **Retention:** is 30 days for raw fetched text acceptable?
9. **Lawyer check:** before members or the public see output, should a Canadian IP and privacy lawyer review sections 3 and 5? (Recommended if the digest is sold or scripts are distributed.)
10. **Checks owed:** Reddit's official Developer Terms and Data API wiki, Stack Overflow's current AUP, and the exact text of Copyright Act s.29 were blocked to the fetcher tonight and rest on secondary sources; worth a quick look by hand.

---

## Source list (all read 15 Dec 2026 unless noted)

GitHub: AUP https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies · ToS https://docs.github.com/en/site-policy/github-terms/github-terms-of-service · REST limits https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api · GraphQL limits https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api · Search https://docs.github.com/en/rest/search/search · robots https://github.com/robots.txt · Privacy https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement · 2017 privacy (archive) https://webarchive.library.unt.edu/web/20170119075848mp_/https://help.github.com/articles/github-privacy-statement · Additional products https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features · Copilot code referencing https://docs.github.com/en/copilot/concepts/completions/code-referencing · Actions hardening https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions

Anthropic: AUP https://www.anthropic.com/legal/aup · Commercial https://www.anthropic.com/legal/commercial-terms · Consumer https://www.anthropic.com/legal/consumer-terms · Rate limits https://platform.claude.com/docs/en/api/rate-limits · Batches https://platform.claude.com/docs/en/build-with-claude/batch-processing

Licenses: https://choosealicense.com/no-permission/ · https://opensource.org/license/mit · https://www.apache.org/licenses/LICENSE-2.0 · https://www.gnu.org/licenses/gpl-faq.html · https://creativecommons.org/licenses/by-sa/4.0/legalcode.en

Other sources: https://github.com/HackerNews/API · https://info.arxiv.org/help/api/tou.html · https://docs.pypi.org/api/ · https://docs.npmjs.com/policies/crawlers · https://docs.npmjs.com/policies/terms · https://data365.co/blog/reddit-api-limits · https://www.redditapis.com/blogs/reddit-data-api-2026 · https://stackoverflow.blog/2024/09/30/ongoing-community-data-protection/ · https://www.devclass.com/development/2024/07/30/stack-exchange-restricts-access-to-dump-of-user-contributed-data-critics-complain-this-contradicts-license/1625192 · https://apis.io/rate-limits/stackexchange/stackexchange-rate-limits/ · https://www.producthunt.com/v2/docs · https://www.producthunt.com/v2/docs/rate_limits/headers · https://docs.x.com/x-api/getting-started/pricing · https://docs.joinmastodon.org/api/rate-limits/ · https://commoncrawl.org/terms-of-use

Canada: https://laws-lois.justice.gc.ca/eng/acts/C-42/section-29.html (blocked; secondary) · https://www.ualberta.ca/en/copyright/intro-to-copyright-law/fair-dealing/index.html · https://en.wikipedia.org/wiki/CCH_Canadian_Ltd_v_Law_Society_of_Upper_Canada · https://publications.gc.ca/site/eng/9.947840/publication.html · https://ised-isde.canada.ca/site/strategic-policy-sector/en/node/455 · https://www.mccarthy.ca/en/insights/blogs/techlex/ai-for-all-canada-s-ai-strategy-overlooks-copyright-and-generative-ai · https://globalnews.ca/news/11892381/canada-ai-strategy-copyright-intellectual-property/ · https://www.michaelgeist.ca/2026/04/ai-without-canada-why-the-heritage-committees-ai-report-could-lead-to-less-canadian-content-in-the-training-data/ · https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/ · https://www.priv.gc.ca/en/opc-news/speeches/2024/js-dc_20241028/ · https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/03063_01 · https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/473_2003 · https://laws-lois.justice.gc.ca/eng/acts/C-46/section-342.1.html

US and EU: https://www.eff.org/deeplinks/2026/09/victory-appeals-court-rejects-expansive-new-copyright-claim · https://www.ropesgray.com/en/insights/alerts/2026/09/ninth-circuit-rules-generative-ai-outputs-are-not-stripped-copies-under-the-dmca · https://www.npr.org/2025/09/05/nx-s1-5529404/anthropic-settlement-copyright-ai-authors · https://www.jurist.org/news/2026/07/judge-approves-record-1-5-billion-settlement-involving-anthropic/ · https://www.nortonrosefulbright.com/en/knowledge/publications/29109e7a/two-us-decisions-find-that-reproducing-works-to-train · https://www.niemanlab.org/2026/09/federal-appeals-court-upholds-thomson-reuters-landmark-ai-copyright-win/ · https://www.americanbar.org/groups/business_law/resources/business-law-today/2026-september/thomson-reuters-v-ross-one-year-later/ · https://www.proskauer.com/blog/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case · https://blog.ericgoldman.org/archives/2024/01/game-on-bright-data-scores-major-victory-in-web-scraping-dispute-with-meta-guest-blog-post.htm · https://www.fbm.com/business-litigation/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/ · https://www.legislation.gov.uk/eudr/2019/790/article/4 · https://artificialintelligenceact.eu/article/53/ · https://www.rfc-editor.org/rfc/rfc9309.html · https://www.ietf.org/archive/id/draft-ietf-aipref-vocab-08.html · https://ietf.org/blog/ai-pref-progress · https://datatracker.ietf.org/doc/draft-car-ai-txt-wellknown/00/

Not re-read tonight (background knowledge, verify before relying): Van Buren v. United States (2021); Google v. Oracle (2021); Copyright Act s.41 (technological protection measures); Competition Act; "slopsquatting" research on invented package names.
