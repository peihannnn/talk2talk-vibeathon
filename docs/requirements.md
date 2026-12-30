> Original requirements by Brooke Jiang, written under the working name IndieRadar. The hackathon version was built in Bluehost's AI Builder instead of PHP and MySQL. See [how it was built](../talk2talk-workflow.md).

# IndieRadar: Build Spec (MVP, Global)

> A lead finder that shows localization agencies, freelance translators and publishers which Steam games have proven player demand in a language the game does not yet serve, across every major Steam language.
> Hosting: Bluehost shared hosting (PHP 8 + MySQL + cPanel cron). Works with any AI coding tool: paste this whole file as context.

---

## 1. Product summary

**Problem:** Localization agencies and freelance translators find clients by hand. Meanwhile, Steam games get reviews from players in many countries asking for their language, or complaining about a bad translation. That demand is public, but nobody turns it into leads.

**Solution:** IndieRadar scans Steam daily, measures review demand in each language, finds games where that demand is not being served, shows the evidence, and drafts an outreach email that a person reviews and sends.

**Core idea:** players already vote with their reviews. If a game has 300 reviews in Brazilian Portuguese and no Portuguese support, that is a lead.

**Buyers:**
| Buyer | Why they pay |
| --- | --- |
| Localization agencies (multi-language) | One new client is worth far more than the subscription |
| Freelance translators / small studios (one language pair) | Saves hours of manual client searching in their language |
| Small publishers / porting studios | Decide which languages to add next, across their games |

**What it is NOT:** a sales predictor, a general "AI growth agent", an automated outreach bot, or a consultancy.

---

## 2. Markets (languages)

Track every Steam review language, but launch with a priority list where demand and buyers are strongest.

**MVP priority languages (launch set):**

| Language | Steam API code | Steam store label |
| --- | --- | --- |
| Simplified Chinese | `schinese` | Simplified Chinese |
| Traditional Chinese | `tchinese` | Traditional Chinese |
| Russian | `russian` | Russian |
| Brazilian Portuguese | `brazilian` | Portuguese - Brazil |
| Spanish (Latin America) | `latam` | Spanish - Latin America |
| Spanish (Spain) | `spanish` | Spanish - Spain |
| German | `german` | German |
| French | `french` | French |
| Japanese | `japanese` | Japanese |
| Korean | `koreana` | Korean |
| Polish | `polish` | Polish |
| Turkish | `turkish` | Turkish |

**Later:** Italian, Ukrainian, Thai, Vietnamese, Indonesian, Czech, Dutch, Swedish, Arabic, and other Steam languages.

**Rules:**
- Treat **English as the base language**, not a target market (almost every game already supports it).
- Store a mapping table `languages` (API code ↔ store label ↔ display name). Steam store labels can change wording; match carefully and log unmatched labels.
- **Language ≠ country.** Reviews show which *language* players use, not where they live. Say "Portuguese-speaking players," not "Brazil market," unless other evidence supports it.
- Spanish (Spain) and Spanish (Latin America) are separate on Steam. A game supporting one may still have demand for the other; flag as `partial_match`, lower priority.

---

## 3. Lead types (per game × language)

A lead is one **game + language** pair. A game can produce several leads.

| Lead type | Rule | Meaning |
| --- | --- | --- |
| `missing_language` | ≥ 10 reviews in language L AND game does not support L | Players want L, game doesn't have it |
| `language_requests` | ≥ 3 reviews in L explicitly ask for L | Strongest proof of demand |
| `weak_translation` | Game supports L AND ≥ 3 reviews in L complain about translation quality | Translation needs fixing |
| `upcoming_language` | Coming soon, lists L, release within 90–180 days | Translation/page check before launch |
| `partial_match` | Supports a sibling variant only (e.g. Spanish-Spain but not Latin America; Simplified but not Traditional Chinese) | Lower priority opportunity |

---

## 4. Scoring (simple, explainable, no black-box score)

All signals are per **game × language**. Show each separately.

| Signal | How to calculate |
| --- | --- |
| `lang_reviews` | Number of reviews written in language L |
| `lang_share` | `lang_reviews / total_reviews` |
| `lang_positive_adj` | Small-sample-adjusted positive rate: `(lang_positive + 5) / (lang_reviews + 10)` |
| `ask_count` | Reviews in L tagged "asks for this language" |
| `complaint_count` | Reviews in L tagged "complains about translation" |
| `supported` | Whether the game supports L (yes / no / sibling only) |
| `active` | Game updated or got new reviews in last 90 days |
| `has_contact` | Public website or support email on the store page |
| `budget_hint` | Label only: "likely" / "unclear" / "unlikely" from price > $5, total reviews > 200, active. Always shown as a guess. |

**Default sort:** `ask_count` desc, then `lang_reviews` desc.

**Game-level summary:** "Top unserved languages" = the 3 languages with the most reviews where the game has no support. This powers a quick "language gap" view per game.

**Rules:**
- AI is used ONLY to tag and translate review text. AI never creates a score.
- Missing data shows as "unknown", never as zero.
- Every lead shows *why* it was flagged, in plain words.

---

## 5. Screens (4 pages)

### 5.1 Lead feed (`index.php`)
- **Language filter first** (multi-select): buyers usually serve specific language pairs
- Other filters: lead type, genre, release status, min reviews in language, status (new / contacted / replied / won / not fit)
- Table columns: game, target language, lead type(s), lang_reviews, lang_share, ask_count, complaint_count, budget_hint, status
- Click a row → game evidence page, opened on that language

### 5.2 Game evidence page (`game.php?appid=&lang=`)
- Header: name, capsule image, price, genres, supported languages, Steam link
- **Language gap table:** every tracked language with review count, share, supported yes/no, ask_count
- Selected language block: signals (section 4), "why flagged" sentence, 3–5 review quotes in the original language with English translation and Steam links
- Example reason: "287 Brazilian Portuguese reviews (14% of all reviews), 22 ask for Portuguese, no Portuguese support."
- Public contact info if listed
- Button: "Draft outreach email"
- Status dropdown + notes (saved per game × language)

### 5.3 Outreach draft (`draft.php?appid=&lang=`)
- AI-generated English email citing the evidence for that language (or several languages for multi-language agencies)
- Editable textarea + "Copy" button
- **No send button.** A human sends from their own email.

### 5.4 Market view (`markets.php`)
- One row per language: number of open leads, total unserved reviews, top genres with unserved demand
- Helps agencies and publishers see which languages have the most unmet demand this month

---

## 6. Tech stack (Bluehost)

- PHP 8.x, MySQL (DB + user created in cPanel)
- Plain HTML + Tailwind via CDN, minimal vanilla JS
- cPanel Cron Jobs for data refresh
- LLM API called server-side with cURL (any provider with JSON output and good multilingual ability)
- Secrets in `config.php` placed **outside `public_html`**

**Folder layout:**
```
/home/USER/
  config.php                 # DB creds, LLM API key (NOT web-accessible)
  public_html/indieradar/
    index.php                # lead feed
    game.php                 # evidence page
    draft.php                # outreach draft
    markets.php              # market (language) view
    api/feedback.php         # POST status/notes
    lib/db.php               # PDO connection
    lib/steam.php            # Steam fetch functions (adapter)
    lib/languages.php        # language mapping + keyword lists
    lib/llm.php              # LLM call + JSON parsing
    lib/score.php            # signals + lead rules
    cron/refresh.php         # batched job (block web access via .htaccess)
    cron/seed.php            # one-time: build tracked game list
    assets/
```

**Shared hosting limits:** scripts may time out (often ~30–60s). Process small batches (e.g. 10 games × all languages per run), run cron every 15–30 minutes, track progress in `jobs`.

**Request budget:** per game, 1 store call + 1 review-summary call per tracked language + 1 review fetch for languages with ≥ 10 reviews. With 12 languages and 500 games, a full refresh is several thousand requests: refresh review summaries weekly, not daily, and spread them across the week.

---

## 7. Data sources

| Data | Source | Notes |
| --- | --- | --- |
| Store details (name, price, supported languages, genres, release date, website, support email, capsule) | `https://store.steampowered.com/api/appdetails?appids={appid}` | Public, rate-limited. Cache; refresh weekly. Supported languages come as an HTML-formatted string: parse and map to API codes. |
| Reviews + per-language counts | Steam reviews method | Steam moved bulk reviews to a new Web API method in 2026. **Check current Steamworks docs** and implement inside `lib/steam.php` so it can be swapped. Request per language code (`language=brazilian`, etc.) and use the query summary for totals. |
| Game list | Steam app list / search + genre filters, or a hand-made CSV for the hackathon | See seed rules |

**Rate limits:** sleep ≥ 1.5s between requests, back off on HTTP 429/403, cache everything. Never degrade Steam's service.

**Compliance (before charging money):** Steam Web API Terms of Use allow distributing Steam Data to end users for *personal use*. A paid B2B feed may fall outside that. Get a legal opinion before selling subscriptions. Show counts, short quotes and links back to Steam, not full review copies. Do not store reviewer profile data. If selling to EU customers, check GDPR basics for any personal data you store (keep it minimal).

**Not in MVP:** Discord, Reddit, regional social platforms (platform rules forbid or restrict scraping).

---

## 8. Database schema (MySQL)

```sql
CREATE TABLE languages (
  code VARCHAR(32) PRIMARY KEY,          -- e.g. 'brazilian'
  store_label VARCHAR(64),               -- e.g. 'Portuguese - Brazil'
  display_name VARCHAR(64),              -- e.g. 'Brazilian Portuguese'
  sibling_code VARCHAR(32) NULL,         -- e.g. 'portuguese'
  priority TINYINT DEFAULT 0,            -- 1 = MVP launch set
  active TINYINT(1) DEFAULT 1
);

CREATE TABLE games (
  appid INT PRIMARY KEY,
  name VARCHAR(255),
  price_usd DECIMAL(8,2) NULL,
  genres VARCHAR(255),
  supported_codes TEXT,                  -- comma-separated API codes
  coming_soon TINYINT(1),
  release_date VARCHAR(64),
  developer VARCHAR(255),
  publisher VARCHAR(255),
  website VARCHAR(512) NULL,
  support_email VARCHAR(255) NULL,
  capsule_url VARCHAR(512),
  updated_at DATETIME
);

CREATE TABLE review_stats (
  id INT AUTO_INCREMENT PRIMARY KEY,
  appid INT,
  lang_code VARCHAR(32),                 -- 'all' for totals
  snapshot_date DATE,
  reviews INT,
  positive INT,
  UNIQUE KEY (appid, lang_code, snapshot_date)
);

CREATE TABLE reviews (
  review_id VARCHAR(64) PRIMARY KEY,
  appid INT,
  lang_code VARCHAR(32),
  text TEXT,
  voted_up TINYINT(1),
  created_at DATETIME,
  asks_language TINYINT(1) NULL,
  complains_translation TINYINT(1) NULL,
  en_translation TEXT NULL,
  tagged_at DATETIME NULL
);

CREATE TABLE leads (
  appid INT,
  lang_code VARCHAR(32),
  lead_types VARCHAR(128),
  lang_reviews INT,
  lang_share DECIMAL(5,4),
  lang_positive_adj DECIMAL(5,4),
  ask_count INT,
  complaint_count INT,
  supported ENUM('yes','no','sibling'),
  active TINYINT(1),
  has_contact TINYINT(1),
  budget_hint ENUM('likely','unclear','unlikely'),
  reason TEXT,
  updated_at DATETIME,
  PRIMARY KEY (appid, lang_code)
);

CREATE TABLE feedback (
  id INT AUTO_INCREMENT PRIMARY KEY,
  appid INT,
  lang_code VARCHAR(32),
  status ENUM('new','contacted','replied','won','not_fit') DEFAULT 'new',
  note TEXT,
  updated_at DATETIME
);

CREATE TABLE jobs (
  name VARCHAR(64) PRIMARY KEY,
  cursor_pos INT DEFAULT 0,
  last_run DATETIME
);
```

---

## 9. Pipeline

**Seed (one time, `cron/seed.php`):**
1. Load the `languages` table (section 2).
2. Pick 5–8 genres with strong international audiences (e.g. roguelike, survival, simulation, strategy, horror, narrative, co-op).
3. Collect 500–1,000 candidate appids (Steam search/app list, or a CSV for the hackathon).
4. Keep games with ≥ 100 total reviews (more reviews = more reliable language split), plus coming-soon games.

**Refresh (`cron/refresh.php`, batched):**
1. Store details for next batch → update `games` (parse supported languages to codes).
2. Review summary for `all` + each priority language → `review_stats` snapshot.
3. For languages with ≥ 10 reviews: fetch up to 50 recent reviews → `reviews`.
4. Tag untagged reviews: **keyword rules first**, then LLM for the rest.
5. Recalculate signals + lead types per game × language → upsert `leads`.

**Keyword rules (`lib/languages.php`):**
Start with a few high-confidence phrases per language (for example Simplified Chinese: `求汉化`, `求中文`, `有中文就买`, `机翻`). For other languages, **let the LLM do the tagging first**, then build keyword lists from tagged examples and have a native speaker check them. Do not rely on unchecked keyword lists.

---

## 10. LLM prompts

### 10.1 Review tagging (batch of up to 20 reviews, one language per batch)
```
You are tagging Steam reviews written in {language_display_name}.
The game {supports / does not support} {language_display_name}.
For each review, return JSON only:
[{"review_id": "...",
  "asks_language": true|false,          // asks the developer to add this language
  "complains_translation": true|false,  // complains about translation quality in this language
  "en_translation": "short faithful English translation, max 40 words"}]
Rules: judge only what the text says. Do not guess. If unclear, false.
Reviews:
<JSON array of {review_id, text}>
```
Validate JSON; on failure retry once, then skip and log.

**Quality check:** for each launch language, have a native or fluent speaker review 30 tagged reviews before trusting that language in the feed. Track error rate per language.

### 10.2 Outreach draft
```
Write a short, polite English email (max 150 words) from a localization
professional to an indie game developer.
Use ONLY these facts; do not invent numbers or claims:
- Game: {name}
- Language opportunity(s): {for each: language, reviews, share %, ask_count, supported yes/no}
- Example player quote (translated): "{quote_en}" ({language})
Goal: offer a short call about adding or improving these languages.
No pressure, no sales guarantees. Plain text, include a subject line.
```

---

## 11. Hackathon scope and demo

**Build:** sections 5, 8, 9, 10 on a cached set of 300–500 games and the 12 launch languages, collected before the event. Manually check the top 5 leads per language.

**Demo (3 minutes):**
1. Problem (20s): players worldwide ask games for their language in reviews; translators find clients by hand.
2. Market view (30s): which languages have the most unserved demand this month.
3. Feed (30s): filter by Brazilian Portuguese (or any language); show a game with hundreds of reviews in that language and no support.
4. Evidence (40s): language gap table + translated quotes.
5. Outreach (25s): generate the draft; a human sends it.
6. Business (25s): free pilots → paid plans by language pack.
7. Close (10s): "Demand players already wrote down, in every language, turned into clients."

---

## 12. Pricing (test prices, not market rates)

| Plan | Buyer | Includes | Price |
| --- | --- | --- | --- |
| Freelancer | Translators with one language pair | 1 target language, 25 leads/week | ~$49–$99/mo |
| Agency | Multi-language localization agencies | All languages, unlimited leads, team seats, outreach drafts, status tracking | ~$300–$800/mo |
| Publisher | Publishers, porting studios | Language-gap watchlist for chosen games, monthly market report | ~$300–$1,000/mo |
| Extra language pack | Freelancers adding languages | +1 language | ~$20–$40/mo |

Start with free pilots for 3–5 agencies in different language markets. No payment system in MVP.

---

## 13. Validation and go/no-go

**Tests:**
1. Interview 10–15 agencies/translators across at least 4 languages: how do they find clients, what is one client worth?
2. Send each 20 real leads in their languages; they mark relevant / not relevant.
3. Blind test vs simple filter (`lang_reviews ≥ 30 AND not supported`): is IndieRadar's top 20 rated better?
4. 6–8 week free pilot: track contacted → replied → won, per language.

**Go:** most top leads rated relevant, ≥ 1 client won, ≥ 2 agencies willing to pay.
**Narrow:** only some languages perform → focus on those.
**Stop:** agencies say client-finding isn't their problem, leads don't beat the simple filter, or legal advice blocks commercial use of Steam data.

---

## 14. Acceptance criteria (MVP done when)

- [ ] `languages` table loaded; store labels map correctly to API codes
- [ ] Seed + batched cron run on Bluehost without timeouts
- [ ] ≥ 300 games with per-language review stats for 12 languages
- [ ] Reviews tagged (keywords + LLM) with English translations; 30-review quality check done per launch language
- [ ] Lead feed filters by language and sorts correctly
- [ ] Evidence page shows language gap table, reason, translated quotes, Steam links
- [ ] Market view shows unserved demand per language
- [ ] Outreach draft uses only real numbers from the DB
- [ ] Status + notes save per game × language
- [ ] `config.php` outside `public_html`; `cron/` blocked from web access
- [ ] Steam requests rate-limited and cached

---

## 15. Later (not in MVP)

- All remaining Steam languages
- Weekly email digest per language
- Team accounts and login
- Publisher watchlists across a portfolio
- Learning from feedback (which languages and lead types turn into clients)
- Other platforms' public review data, where terms allow
