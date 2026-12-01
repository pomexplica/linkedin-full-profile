# LinkedIn Full Profile Scraper + Company Data (No Cookies)

Full LinkedIn profiles in the field names of the biggest profile scrapers, plus the current company's website, domain, industry, size and headquarters. No cookie needed; add your own li_at to get every position, openToWork and hiring.

**[Run it on Apify](https://apify.com/pomlabs/linkedin-full-profile?utm_source=github&utm_medium=readme&utm_campaign=linkedin-full-profile)**: no install, free credit on a new Apify account.

Full LinkedIn profiles as clean JSON, in the **same field names the biggest LinkedIn profile scrapers use** (`id`,
`publicIdentifier`, `firstName`, `lastName`, `headline`, `about`, `photo`, `followerCount`, `connectionsCount`,
`experience`, `education`, `skills`, `certifications`, `receivedRecommendations`, `patents`, `honorsAndAwards`,
`languages`, `moreProfiles`...), so your existing pipeline keeps working, **plus the current company flattened for CRMs
and lead lists**: website, domain, industry, size, employees on LinkedIn, headquarters, founding year, specialties and
description.

- **No login or cookies needed from you.** Paste profile URLs or usernames and run.
- **Bring your own `li_at` (optional)** to read as you: every position (no 10-job cut), open to work, hiring, verified,
  featured.
- **Inputs from other Actors work unchanged:** `profileUrls`, `urls`, `publicIdentifiers`, `profileIds`, `queries`,
  `profiles` and `username` are all accepted.
- **You pay only for profiles read and delivered** (`status` `ok`, `unchanged` or `no_email`). Not found, private, invalid or refused profiles are free.

## Three ways to read, chosen for you

| | **Public page** (default) | **Your li_at** | **Our account** |
|---|---|---|---|
| What you give | Profile URLs or usernames | Profile URLs + your `li_at` cookie | Profile URLs (mode auto) |
| What you get | Everything LinkedIn shows without login (see below) + current company | Everything you see when logged in, every position | Everything a member sees |
| Price | **$0.0036 per profile** | **$0.0025 per profile** | **$0.008 per profile** |
| Speed | 3-6 s for up to 10 profiles | 8-20 s between profiles (you choose), to protect your account | One at a time, when our account is available |

With *How to read* on **Auto**, profiles go to our account when it is available and to the public page otherwise. Each
row says which one read it in `source` (`public`, `own_cookie` or `our_account`).

### What LinkedIn hides from visitors who are not logged in

On the public page LinkedIn does not show `openToWork`, `hiring`, `verified`, `registeredAt`, `featured` or `premium`,
and shows only the positions the owner chose to make public. Rows read from the public page list these in
`notAvailableWithoutLogin`, so nothing missing is silent. Fill `liAt` to get them.

## Work e-mail (optional)

Turn on `findEmail` (or `includeEmail`) and the Actor tries the usual company formats (`first.last@`, `first@`,
`firstlast@`, `flast@`, `f.last@`...) at the current company's domain, plus any e-mail the person shows on the profile,
and checks each one on the company's mail server, stopping before any message is sent.

- `email` comes only when the server **confirmed** that mailbox on a domain that does not accept everything.
  `emailSource: "pattern_verified_by_smtp"` means we built it from the name and the server accepted it: it was **not
  published by the person**. `emailSource: "shown_on_profile"` means the person shows it on the profile.
- Otherwise `email` is null and `emailStatus` says why: `catch_all` (the server accepts any address), `not_found`,
  `unverified` (a mail server we cannot check, or no check possible right now) or `no_company_domain`. The most likely
  address comes in `emailGuess`, free and marked unverified.
- You pay the e-mail event only for confirmed e-mails. `isEmailRequired` returns profiles without one as `no_email`, charged as a profile (no e-mail charge).
- Legal basis (Brazil): the LGPD waives consent for data made manifestly public by the person (Law 13.709/2018, art. 7,
  § 4), and the use must respect the purpose, good faith and public interest of that disclosure (art. 7, § 3). Use it
  for B2B contact consistent with the person's public professional profile, and honor removal requests.

## Job-change monitor (optional)

Give your watchlist a name in `stateKey` and turn on `onlyChanged`. The first run saves each profile's company, title,
headline and location. On every next run with the same `stateKey`, profiles where any of them changed come with
`changes` (field, before, after) and `changeType` (`job_change` when the company changed, `title_change`,
`headline_change`, `location_change`); profiles where nothing changed come back as `unchanged`, charged as a profile read (we read the profile again to compare).
Schedule it weekly to catch people who changed jobs. Monitors not run for 180 days are forgotten.

## Input

```json
{
  "profileUrls": ["https://www.linkedin.com/in/williamhgates", "satyanadella"],
  "includeCompanyDetails": true,
  "includePosts": true,
  "mode": "auto"
}
```

| Field | What it does |
|---|---|
| `profileUrls` (also `urls`, `publicIdentifiers`, `queries`, `profiles`, `username`) | Profile URLs or public identifiers. Repeats are read once |
| `profileIds` | LinkedIn member ids (`ACoAA...`). LinkedIn opens them only for members: fill `liAt` |
| `includeCompanyDetails` | Read the current company's page and add the `current_company_*` fields (default on; one page per company per run) |
| `includePosts` | Recent posts with exact time, reactions and comments, and articles (default on) |
| `mode` | `auto` (default) or `public` |
| `onlyChanged`, `stateKey` | Job-change monitor (see above) |
| `findEmail` (also `includeEmail`), `isEmailRequired` | Work e-mail by name pattern, checked on the company mail server (see above) |
| `liAt`, `userAgent` | Optional: your session cookie and your browser's user agent. Used for this run only, never stored |
| `proxyUrl` | Optional, with `liAt`: a proxy in the country you use LinkedIn from. Without it, your session goes through one fixed Brazilian mobile exit for the whole run, never a shared data-center IP; if that exit is down, the run stops before reading and you are not charged |

### Using your own `li_at`

1. Log in to LinkedIn in your browser. DevTools (F12) → Application → Cookies → `https://www.linkedin.com` → copy the
   value of `li_at` into *Your li_at cookie* (a secret field: Apify keeps it encrypted, it never shows in logs or the dataset).
2. Paste your browser's user agent in *Browser user agent* (search "what is my user agent"): LinkedIn ties the session to
   the browser.
3. We keep one exit IP for the whole run and wait between profiles. At LinkedIn's first warning (logout, 429, 999) the run
   stops and the rest is returned as `not_processed`, free, to protect your account.
4. If LinkedIn does not accept the cookie, every profile comes back `session_expired` and nothing is charged.

## Output (one row per profile)

```json
{
  "publicIdentifier": "maria-exemplo",
  "linkedinUrl": "https://www.linkedin.com/in/maria-exemplo",
  "firstName": "Camila", "lastName": "Farani", "fullName": "Maria Exemplo",
  "headline": "...", "about": "...", "photo": "https://media.licdn.com/...",
  "location": {"linkedinText": "São Paulo, São Paulo, Brazil", "countryCode": "BR", "city": "São Paulo"},
  "followerCount": 911938, "connectionsCount": 500,
  "currentPosition": {"title": "...", "company": "FEN Educação"},
  "experience": [{"title": "...", "company": "...", "startDate": "...", "endDate": "Present"}],
  "education": [...], "skills": [...], "certifications": [...], "languages": [...],
  "receivedRecommendations": [...], "honorsAndAwards": [...], "patents": [], "moreProfiles": [...],
  "recentPosts": [{"url": "...", "postedAt": "2026-11-22T02:51:34Z", "reactions": 120}],
  "current_company_name": "FEN Educação",
  "current_company_website": "http://www.faraniescola.com.br",
  "current_company_domain": "faraniescola.com.br",
  "current_company_industry": "Education Administration Programs",
  "current_company_size": "11-50 employees",
  "current_company_employee_count": 23,
  "current_company_headquarters": "Rio de Janeiro, Rio de Janeiro",
  "current_company_founded": 2024,
  "memberId": "57950287", "urn": "urn:li:member:57950287",
  "query": {"publicIdentifier": "maria-exemplo", "profileId": null},
  "source": "public", "status": "ok", "success": true,
  "notAvailableWithoutLogin": ["openToWork", "hiring", "verified", "registeredAt", "featured", "premium", "positionsHiddenByOwner"]
}
```

`id` and `entityId` (LinkedIn's `ACoAA...` id) come only when the profile is read logged in (your `li_at` or our account);
from the public page you get `memberId` and `urn` instead.

Statuses: `ok`, `unchanged` and `no_email` (charged), `not_found` (does not exist or is shown only to members), `invalid_url`, `needs_login` (a
profile id without `li_at`), `session_expired`, `rate_limited`, `not_processed`, `our_account_unavailable`, `error`
(all free).

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~linkedin-full-profile/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"profileUrls": ["https://www.linkedin.com/in/williamhgates", "satyanadella"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/linkedin-full-profile").call(run_input={"profileUrls": ["https://www.linkedin.com/in/williamhgates", "satyanadella"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add linkedin-full-profile "https://mcp.apify.com?tools=pomlabs/linkedin-full-profile" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=linkedin-full-profile)
