Job sources are where postings come from: seven built-in extractors (one of them, JobSpy, serves both LinkedIn and Indeed) and any number of Apify actors you add yourself, either from one of three ready-made LinkedIn templates or configured by hand. You switch sources on and configure them on the **Sources** page, and each [Search Profile](Search-profiles) picks which of them its runs use. Whatever the source, every scraped row lands in the same discovery step, goes through the same [location filter](Location-matching) and blocked-company check, and is imported, deduplicated and scored the same way.

## How it works

At boot the server scans the `extractors/` folder and registers every board that has a manifest. A run then builds one discovery task per built-in extractor and one per Apify actor, runs them in parallel (up to the **Discovery concurrency** setting, default 3), and pools what they return.

```mermaid
flowchart TD
  X["extractors folder: one manifest per board"] --> R["Extractor registry, built at boot"]
  C["Sources page: enabled, defaults, mappings"] --> T["Discovery tasks for this run"]
  R --> T
  P["Search Profile: pins, terms, location, budgets"] --> T
  AP["Apify actor instances"] --> T
  T --> G{"Can the source serve this location?"}
  G -- "no" --> SK["Skipped with a reason"]
  G -- "yes" --> POOL["Run in parallel"]
  POOL --> J["Scraped rows, from failed sources too"]
  J --> F["Location filter and blocked companies"]
  F --> I["Import"]
```

Before anything runs, each built-in source is checked against the run's location: the three remote-only boards are skipped on a non-remote profile, and startup.jobs is skipped when there is neither a country nor a city. If built-in sources were selected and none of them can serve the location, the run fails with "No compatible sources ..." and names why. Apify actors are not checked here; a remote profile excludes them earlier, when the run is assembled.

### The built-in sources

| Card on the Sources page | Boards | How it fetches | Search terms | Location sent | Max job age | Runs on |
|---|---|---|---|---|---|---|
| JobSpy | LinkedIn, Indeed | The python-jobspy library, one Python subprocess per location | All terms OR-joined into one query | One search per city, the city sent bare; with no cities, the country. Indeed also gets the country. | Exact (3 days when blank) | Any profile |
| Hiring Cafe | Hiring Cafe | Camoufox (a Firefox build that gets past bot checks) reads the search page's embedded data; each job's description is fetched separately | One search per term | Each city geocoded and searched as a radius, else the country | Approximate, see below | Any profile |
| startup.jobs | startup.jobs | The startup-jobs-scraper package: a search-index pass, then each job page, paced against rate limits | One search per term | The city list, else the country | Ignored | A profile with a country or a city |
| Working Nomads | Working Nomads | Its public search API | All terms OR-joined | Country and region words only; cities are ignored | Ignored | Any profile |
| Himalayas | Himalayas | Its JSON API, newest first, 20 per page | Matched on our side | None | Walks back to the window, 7 days when blank | Remote profiles only |
| We Work Remotely | We Work Remotely | Category RSS feeds (four programming feeds by default) | Matched on our side | None | Skips older postings | Remote profiles only |
| Jobicy | Jobicy | Its JSON API | One request per term | Only the optional **Geo filter** field | Skips older postings | Remote profiles only |

Glassdoor still appears as a label and filter on old jobs but no longer runs: it was retired (see below).

Hiring Cafe has no publish-date filter; the only date it can filter on is when it indexed a posting, which can be months after publication. So the extractor drops postings whose estimated publish date is older than the window (with two days of tolerance, keeping any posting with no usable date), and asks for newest-first results whenever the run hands it a window, so a capped search fills with recent postings instead of relevant old ones.

### Configuring a built-in source

Each card has an enable tick, **Source-specific defaults** (for example "Max jobs per term", JobSpy's "Country (Indeed)", startup.jobs' "Detail concurrency", We Work Remotely's "Category feeds"), and **Global field mappings**. A mapping, when ticked, lets the run's own value, which comes from the Search Profile, override the source's default; unticked, the source keeps the value typed on its card. **Show raw** shows the settings the source would receive right now, computed against the default Search Profile.

| Global field | Comes from | Notes |
|---|---|---|
| City | the profile's **Cities** | JobSpy, Hiring Cafe and startup.jobs; Working Nomads and the remote-only boards ignore cities |
| Country | the profile's **Country** | JobSpy only, as Indeed's country; Hiring Cafe, startup.jobs and Working Nomads read the profile's country directly |
| Workplace types | the profile's **Work arrangement** | A remote profile always sends Remote |
| Max jobs per term (budget) | the profile's **Max jobs discovered**, divided over terms times boards | On by default, so the card's own number is normally overridden |
| Max job age (days) | the profile's **Max job age (days)**, or the since-last-run window | Not offered by startup.jobs or Working Nomads |

Under each card's title, **Enable in all profiles** and **Disable in all profiles** tick or untick that source on every Search Profile at once, without touching the card's own enable tick. The same control sits on each Apify actor card, where Enable asks for confirmation first, since it starts paying for that actor on every profile, scheduled runs included.

### Apify actors

The **Apify (paid API)** tab holds one Apify API token for the account and a card per actor. **Add actor** creates one either from a template or as a custom actor: you give the actor reference, an input template in JSON, and an output mapping that says where each job field sits in the actor's results (`jobUrl` and `title` are required; rows missing them are counted as unreadable, not imported half-empty). A custom input template can use the placeholders `{{searchTerms}}`, `{{city}}`, `{{country}}`, `{{workplaceTypes}}`, `{{maxJobsPerTerm}}`, `{{maxJobs}}` and `{{maxAgeDays}}`. Each actor runs as its own source, labelled with the name you gave it, with its own optional max jobs and max job age.

An actor run is started on Apify and then polled until it finishes, after which its result dataset is read page by page. A run that times out or is aborted still hands back everything it scraped: those rows are imported, while the source is marked failed and its [scrape watermark](Search-profiles) does not advance.

| Template | Actor | Runs per search | Result cap | Max job age | Stops early |
|---|---|---|---|---|---|
| LinkedIn Jobs Scraper (curious_coder) | `curious_coder/linkedin-jobs-scraper` | One run per term, one after another; each city is one search URL in that run | The term's budget (at least 10), shared evenly across the cities | Sent exactly | Yes |
| LinkedIn Jobs Scraper (cheap_scraper) | `cheap_scraper/linkedin-job-scraper` | One run per term, one after another | The larger of 150 and the term's budget, for the whole run | 24 hours, 7 or 30 days, rounded up | No |
| LinkedIn Jobs Scraper (valig) | `valig/linkedin-jobs-scraper` | One run per term and city, several at once (setting **Apify term-run concurrency**, default 8) | The term's budget split across its cities, 1 to 1000 each | 24 hours, 7 or 30 days, rounded up | No; it filters on the title instead |

All three take their budget from the profile's **LinkedIn jobs per search term** (and the per-term numbers there or in the Term matrix), not from the actor card, and all three send each city qualified with the selected country, for example "Cambridge, United Kingdom". A posting that matches two terms is fetched, and billed, by both runs. After a run, the run banner reports for each actor which terms reached their budget ("LinkedIn likely had more"), which failed, which were not searched, and which stopped early.

**Stopping a term early (curious_coder).** LinkedIn ranks a one-term search by relevance and then keeps padding it with loosely related postings. While a term's run is going, the app reads its results every 10 seconds. A city search has run dry when fewer than N of its 20 deepest-ranked results have a title naming the term, where N is the setting **Stop a LinkedIn search term early** (default 2; 0 switches it off). The run is aborted once every city search has run dry, reached its own cap, or gone quiet for a minute while another city kept growing, and at least one of them ran dry. A city search that has returned nothing never counts as finished, because it may simply not have started yet.

**valig** takes the other route to the same problem: it only returns postings whose title contains every word of the term, so the padding is dropped before it is billed.

### Checking that a source works

| Check | Where | What it does |
|---|---|---|
| **Test** on an Apify actor card | Sources → Apify (paid API) | Runs the actor once with the default profile's terms and location and shows up to five mapped rows. A per-term actor tries the terms in order until one returns postings; valig searches only the first city. Stopped after five minutes, keeping what it found. |
| Extractor health check | API only: `GET /api/<source>/health` | Runs one built-in board with the term "software" in the United Kingdom, asking for a single job, and reports healthy if it returns a valid one. Cached for an hour. No button calls it today. |

## Design decisions

### Boards are discovered at runtime, and the registry refuses an inconsistent one
Adding a board is a folder under `extractors/` with a manifest; nothing imports it by name. In exchange the registry checks every manifest at boot: two manifests claiming the same board, or a global mapping that points at a field the card does not have, stop the server from starting. The second rule exists because unticking a mapping falls back to the card's own field, and a mapping with no field to fall back to would silently throw the value away.

### Retire a dead source, never delete it
Glassdoor stopped returning jobs while still reporting success: the library builds a broken request URL, and the token its search needs can no longer be fetched from Glassdoor's bot-walled pages. The installed library was already the latest release, so there was nothing to upgrade to. It was retired rather than deleted: the id stays so old jobs keep their label, Stats rows and filter chip, while it is removed from the runnable list and from JobSpy's manifest together. A retired board that a manifest still provides stops a production server from starting (outside production it is a warning), because the Run menu would otherwise offer a tick that then fails the whole run.

### A city never reaches a LinkedIn actor bare
LinkedIn resolves a bare city name to whichever place it ranks highest, not the one in your country: a plain "Cambridge" returned Toronto-area jobs. Those rows were paid for on a per-result actor and then thrown away by the location filter. So the Apify templates always send "city, country". JobSpy still sends bare cities, because its location field is shared between LinkedIn and Indeed.

### One actor run per search term
Joining all terms into one LinkedIn query let the padding LinkedIn adds to every search eat the whole result cap. Running each term on its own, capped at that term's budget, was the maintainer's design for curious_coder; cheap_scraper follows the same shape, and valig goes one step further with one run per term and city.

### Early stop ships on
LinkedIn front-loads a one-term search: measured on curious_coder, a Vienna search was 72% matches in its top 25 and 0% after, and stopping once fewer than 2 of the last 20 results named the term would have bought 51% of the rows while keeping 97% of the matching ones. The maintainer chose to ship it on with that threshold. A city with no results never counts as done, so an early stop cannot skip a city that had not started.

### Apify actors never run on a remote profile
LinkedIn's forced AI search turned the actors' remote filters into a plain "remote" keyword, so every actor would bill for rows that are not remote at all. The maintainer's call was to keep the actors out of remote profiles entirely; the remote-only boards, which are remote by construction, serve those profiles instead.

### Failed sources keep what they scraped
An Apify run that hits its timeout has often already fetched, and been billed for, useful rows; the same goes for a startup.jobs run cut short by rate limiting. Those rows are imported while the source still reads as failed, and its watermark holds so the next run reaches back over the gap. (The run used to call Apify's synchronous endpoint, whose connection limit of about five minutes aborted longer runs and returned none of their rows.) Every row a mapper cannot read is counted and shown in the run banner rather than skipped silently.

### Hiring Cafe is read the way its own pages are
Hiring Cafe's search results come from the data embedded in its search page, and each description from the job's own page, both fetched through the extractor's browser session. The site also answers a much lighter JSON endpoint for descriptions, and it is deliberately not used: Hiring Cafe has shut its JSON endpoints before, which is why search had to move to page data in the first place, and the maintainer's call is not to depend on another one. Its newest-first sort is requested only when the run hands it a window (a max job age, or the since-last-run narrowing), because the sort decides which postings a capped search keeps, and a profile that expressed no freshness wish should keep relevance ranking.

## Where it lives

| Path | What it holds |
|---|---|
| `extractors/` | One folder per built-in board, each with its manifest and runner |
| `orchestrator/src/server/extractors/` | Manifest discovery and the registry's boot checks |
| `shared/src/extractors/index.ts` | The board catalog: labels, order, remote-only and retired flags |
| `orchestrator/src/server/services/source-configs/resolve.ts` | How card defaults and global mappings combine into a source's settings |
| `orchestrator/src/server/providers/apify/` | The Apify client, per-term runs, templates and custom mapping |
| `shared/src/term-stop.ts` | The early-stop rule |
| `orchestrator/src/server/services/extractor-health.ts` | The built-in health probe |
| `orchestrator/src/client/pages/SourcesPage.tsx`, `pages/sources/` | The Sources page, Apify tab and actor cards |
