# EarthLight Scout, revised: under US$10 a month, and better for it

Revised plan, 15 Dec 2026, after Michael's decision: "Keep it to no more than $10 a month from the website itself.
Try to make it better because we spend less." Members can suggest their own "scouts" and share what they find with
everyone, with members, or keep it private. It replaces the cost plan in the build outline (section 4) and the order
in section 6; the rules, code of conduct and security design stay as they were. Prices are Anthropic's published
batch prices read on 15 Dec 2026 (Haiku 5.5 US$0.05 in and US$0.25 out per million tokens; Sonnet 5.5 US$1 and US$5).

## 1. Where the money goes now, and why it can drop by 90%

In the first plan most of the cost was Claude reading up to 2,000 items a night (about US$37 to 102 a month). Most of
that reading is wasted: the items that matter can be found without AI.

| Step | Costs money? | How it gets better while costing less |
|---|---|---|
| Fetching (GitHub events, release feeds, OSV advisories, HN, arXiv) | No | One fetch serves every scout: a source is read once a night however many people watch it |
| Scoring (star growth, releases, mentions, fit with the scout's topics, warning signs) | No | Plain arithmetic, tuned by readers' "useful" and "not useful" votes, so it learns what people want |
| Removing duplicates | No | The same story from five places becomes one item with five sources, a sign that it matters |
| Jev's relevance check | About US$0.0001 a call | Jev reads the short list against each scout's own question and drops what doesn't fit, before Claude sees anything |
| Claude summaries | Yes, the only real cost | Only for what survives all of the above, in half-price batches, on the cheapest model that does the job |
| Drafting scripts | Yes, the most expensive | Only when a person asks, on that member's own key (EarthLight's usual rule), never automatically |

## 2. The site's own budget: at most US$10 a month, usually about US$3

The site pays only for EarthLight's own scouts (keeping its software safe, and the public "What's new" digest).
Every scout a member makes or suggests runs on that member's own Anthropic key.

| Item | How often | Size | Cost a month |
|---|---|---|---|
| Security watch on EarthLight's own software (OSV, pip-audit, release feeds) | Nightly | No AI at all; one plain line per finding | US$0 |
| Haiku triage of the night's short list (after scoring and Jev) | Nightly | 150 items, about 1,700 tokens in and 200 out each | about US$0.60 |
| Jev relevance checks | Nightly | 600 calls | about US$1.80 |
| Sonnet summaries for the weekly digest | Weekly | the 25 best items of the week | about US$1.50 |
| One Sonnet pass writing the weekly digest | Weekly | about 30,000 tokens in, 3,000 out | about US$0.20 |
| **Total** | | | **about US$4, under a hard cap of US$10** |

**The cap is enforced twice:**
- **By Anthropic:** a separate Anthropic workspace for the scout, with a monthly spend limit of US$10.
- **By the scout itself:** it keeps its own running total and stops at US$8, leaving room for errors. Once stopped, it goes on fetching and scoring (free) and simply holds the Claude steps until the next month. The Owner Console shows the month's spend.

## 3. Member scouts: people choose what to watch

- **A scout** is a short description and a few keywords, plus optionally named GitHub projects, topics or feeds.
  For example: "new open-source tools for transcribing audio on a laptop" or "security fixes for Django and Pillow".
- **Who can make one:** joined members, up to 5 scouts each, checked once a night or once a week.
- **The free part runs for everyone:** fetching, scoring and Jev's relevance check use the shared nightly fetch, so a
  member's scout costs the site almost nothing (Jev at about US$0.0001 a call).
- **Summaries are on the member's own Anthropic key**, the same rule as everywhere else on EarthLight. Each run shows
  its likely cost before it is switched on (typically a few cents a week with Haiku), and the member's usual price
  caution applies. Without a key, the scout still sends the ranked list with links and the projects' own descriptions.
- **Sharing:** each scout's results can be **private** (only its owner), **members** (joined members), or **public**
  (everyone, on a Scout page). Public and members results go through Jev's batches for Michael's approval, rated
  "everyone" or "members only", like research additions. Private results are never reviewed or shown to anyone.
- **Popular scouts get better:** when several members follow the same public scout, it is read once and shared. Votes
  from all its followers tune its scoring. Claude's summary is made once, by whoever's key is chosen (the scout's
  owner by default), and everyone following it reads that one summary.
- **Suggested scouts run on the member's key** (Michael, 15 Dec 2026). A member who suggests a scout pays for its Claude
  summaries on their own Anthropic key, and nothing they suggest touches the site's budget. They can share it with
  members or the public (through Jev's batches); followers read the summary it already made.

## 4. Why this is better, not just cheaper
1. **Human choice in, human votes out.** Members say what they want watched and mark what was useful. That beats a
   model guessing from 2,000 items.
2. **Agreement across sources is a free quality signal.** An item seen on GitHub, HN and a release feed at once
   outranks a sudden star burst, which is also the usual sign of fake stars.
3. **Weekly depth beats nightly noise.** The public digest becomes a weekly piece: 8 to 12 items, each one read
   properly, with links, licences and credit. The security watch stays nightly because it's free.
4. **Scripts only on request.** No one has to review three unasked-for drafts every morning, and a request says
   exactly what is wanted, which is where coding tools do best.
5. **Spam and prompt injection stay contained.** The free steps and Jev drop most junk before any model reads it. The
   reader model still has no tools.

## 5. Build order (revised)
1. **The security watch for EarthLight's own software** (no AI): nightly, with a page in the Owner Console and an email
   only when something changes.
2. **The shared nightly fetch and scoring**, with the Scout page: the ranked list, no AI yet.
3. **Member scouts**, private only at first, with summaries on members' own keys.
4. **Sharing** (members and public) through Jev's batches, and the weekly public digest on the site's US$10 budget.
5. **Scripts on request**, on the member's own key, with the sandbox and review gates from the security design.

## 6. Open questions for Michael
1. Is up to 5 scouts per member, checked nightly or weekly, the right size?
2. Should the weekly public digest also become a magazine article (edited by you) each week?
3. Is US$8 the right point for the scout to pause Claude, leaving US$2 of room under the US$10 limit?
