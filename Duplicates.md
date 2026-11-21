The same job reaches CV Clanker more than once: the same link scraped again by the next run, the same LinkedIn posting under a country subdomain or a slugged URL, or the same ad picked up by JobSpy and by an Apify actor. A repeated link is caught silently at import and never becomes a second row. A posting the job board itself identifies as one is shown to you as a **duplicate group** to resolve by hand. And a softer signal — you already have work in flight at the same company — is only ever a warning. Nothing is ever merged on similarity alone.

## How it works

```mermaid
flowchart TD
  A["Scraped posting"] --> B["Canonical URL: tracking parameters and fragment removed"]
  B --> C{"URL already stored?"}
  C -->|yes| D["Counted as Duplicated, or a repost if the date moved forward"]
  C -->|no| E["New Inbox row"]
  E --> F{"Shares a LinkedIn posting id with another active row?"}
  F -->|no| G["Stays a separate job"]
  F -->|yes| H["Duplicate group in Review duplicates"]
  H --> I["You keep one copy, the rest close as duplicated"]
  H --> J["Opt-in schedule sweep closes title-agreeing groups"]
```

| Layer | Evidence used | When it runs | What it does |
|---|---|---|---|
| Same link | The canonical job URL | Every import | The second copy is never stored and is counted under **Duplicated** in the run banner. A newer posting date makes it a repost instead (see [Job lifecycle](Job-lifecycle)). |
| Same posting | The board's own posting id | On demand, on the Manage screen | Groups the copies for you to resolve; never closes anything by itself. |
| Same company in flight | The exact employer name | Every job list load, and on Tailor | Tints the row's status dot; optionally asks before tailoring. Never closes anything. |

### Same link: URL canonicalisation

Before a URL is stored or compared, a fixed list of known tracking parameters is removed — LinkedIn's `refId`, `trackingId`, `trk` and friends, every `utm_*`, ad-click ids such as `gclid` and `fbclid`, and Indeed's tracking parameters — together with the `#fragment`. Every other query parameter is kept, because some boards put the job's identity there (Indeed's `jk`, LinkedIn's `currentJobId`). The job URL is unique in the database, so the canonical form is what makes "already stored" work.

### Same posting: the board's id

Only LinkedIn is recognised, on `linkedin.com` and every country subdomain. The id is read from the end of a `/jobs/view/` path, either bare (`/jobs/view/4383993915`) or after a slug (`/jobs/view/senior-engineer-4383993915`), with at least six digits; grouping reads it from the URL alone. The key is the board plus the id, never the scraper, so one posting found by JobSpy and by two Apify actors lands in one group. Other boards are not keyed: on the measured database LinkedIn held 2,566 of 2,793 active rows and Indeed produced no duplicate groups at all, so a board is added only once its ids are shown to group something.

| Case | Grouped? |
|---|---|
| `at.linkedin.com/jobs/view/…-4383993915` and `www.linkedin.com/jobs/view/4383993915` | Yes, same id |
| Two Amazon postings with the same title and location but different ids | No, the board says they differ |
| A LinkedIn copy and an Indeed copy of one role | No, there is no shared id to prove it |
| A LinkedIn profile or post URL ending in digits | No, only `/jobs/view/` paths count |
| A row you ever applied to | Never proposed, whatever its status |

### Review groups

Only rows in the Inbox and Tailoring tabs (`discovered`, `processing`, `ready`) take part. When any groups exist the Manage screen shows "N duplicate groups (one posting id, listed more than once)" with **Review duplicates** and **Dismiss**. The wizard walks the groups largest first; for each it lists the copies with their source, tab, fit and age, an **Open** link, and a pre-selected copy to keep:

| Order | Keeper rule |
|---|---|
| 1 | Furthest along: Ready, then `processing`, then Inbox |
| 2 | Best fit |
| 3 | Newest posting date |
| 4 | Newest discovered |

You can pick a different keeper. **Close k as duplicates** closes the others as `closed` with outcome `duplicated`; **Skip group** moves on; a close can be reversed with **Undo**. When the copies in a group disagree about the job title, the wizard says so ("decide this group yourself; Close all stops here") and shows each title.

**Close all** closes the current group and every following group in one press, keeping the selected copy where you chose one and the rule's pick elsewhere. It stops at the first group whose titles disagree (the label then says "Close next…"), and if the copies would exceed **Max jobs per bulk action** it takes as many whole groups as fit ("Close n of m groups") — a second press continues.

### The scheduled sweep

A schedule can tick **Close duplicate copies automatically after each run**. After a run that completed (not one that was cancelled or failed), it closes the extra copies of title-agreeing groups using the same keeper rule, skips any group with a tailor running, and re-reads every row just before closing it so a copy you moved since is left alone. The count shows on the schedule card as **Duplicates closed**. There is no undo: closed copies are reopened by hand from the Closed tab.

### Same company in flight

"In flight" means Tailoring, Live or Interviewing. Every job list load counts, per employer, how many other jobs are in flight there, and a row with any gets an amber status dot with the tooltip "N other jobs in flight at X (tailoring, applied or interviewing)". With Settings → Display → **Warn before tailoring a company you have work in flight at** turned on (off by default), pressing Tailor on Manage or swiping right on Swipe first lists those jobs in a "You already have work in flight at X" dialog, with **Cancel**, **Tailor the other N** and **Tailor anyway**. The employer match is exact apart from case and surrounding spaces, and a blank employer never matches.

## Design decisions

### Extra duplicates beat a wrong join

The maintainer's standing instruction: prefer extra duplicates over incorrectly joining two jobs. A missed duplicate costs one row in the Inbox; a wrong join closes an opening you would have applied to. Every rule here follows from it: no id means no proposal, a disagreeing board id outranks any similarity, and nothing closes without either you or an opt-in schedule.

### Group on the board's id, not on title and company

Grouping used to key on normalised title plus employer. On a real database of about 18,000 jobs that proposed 265 groups and 361 rows to close; the board-id rule proposes 120 and 120. The worked example was eight "Software Development Engineer, Alexa Connections" rows at Amazon carrying eight different requisition ids — eight real openings. A list in the hundreds gets swept rather than read, which turns weak evidence into lost jobs.

### No matching on description text

A layer matching identical ad text was designed and measured, then dropped before it shipped: it found only nine duplicates the id rule did not, while 39 of its proposals contradicted the board's own ids (employers post one ad text per requisition). The tested text helpers remain in the shared module, unused.

### A title disagreement stops the bulk close

A board id is strong evidence but not perfect: 39 of 823 id clusters on that database carried more than one title. Those groups stay reviewable one at a time and are barred from Close all and from the scheduled sweep, the two places where a wrong call is multiplied.

### Close all covers whole groups, contiguously

The wizard advances by the number of groups a press covered, so Close all sweeps an unbroken run starting at the group on screen. A filtered sweep that jumped over a group needing you would advance you onto groups the same press had already closed, and starting at the current group rather than the first keeps **Skip group** meaningful. Whole groups only: half a closed group leaves copies that no longer look like duplicates to anyone. The size cap is honoured by stopping early, never by quietly looping.

### Automatic closing is opt-in, per schedule, and narrower

The maintainer's decision: auto-resolution is a per-schedule tickbox limited to title-agreeing groups, off by default. It overrides the never-auto-merge rule only for schedules that ask, because there is no server-side undo.

### One keeper rule for the wizard and the sweep

The pre-selected keeper and the scheduler's keeper come from one shared function, and a test enforces that there is only one definition. If the two disagreed, a sweep could close the very copy you had been about to keep.

### Company in flight is employer-only and only a warning

The maintainer's ruling: "it is not about title+employer, but EMPLOYER ONLY", and "it is not about erasing good data, but avoiding duplication." It exists because the same opening often arrives under two boards' URLs, which the id rule deliberately cannot join. Since it only informs and never closes, a false positive costs a glance; for the same reason it does no diacritic folding or "Ltd"/"GmbH" trimming, each of which would be a guess that two names are one company.

## Where it lives

| Path | What it holds |
|---|---|
| `shared/src/job-url.ts` | URL canonicalisation and the tracking-parameter list |
| `shared/src/duplicate-identity.ts` | Board and posting-id extraction, the group key, the unused text helpers |
| `shared/src/duplicate-resolution.ts` | The keeper rule shared by the wizard and the sweep |
| `shared/src/company-in-flight.ts` | In-flight statuses and the employer key |
| `orchestrator/src/server/repositories/jobs.ts` | URL collision handling at import, `getDuplicateGroups`, in-flight counts |
| `orchestrator/src/server/services/scheduler/resolve-duplicates.ts` | The scheduled sweep |
| `orchestrator/src/client/pages/orchestrator/DuplicateReviewModal.tsx` | The review wizard and Close all |
| `orchestrator/src/client/pages/orchestrator/CompanyInFlightDialog.tsx`, `useTailorCompanyGuard.tsx` | The pre-tailor warning |
