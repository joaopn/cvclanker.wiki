CV Clanker is a self-hosted workspace for a job search. It scrapes job boards through built-in extractors and Apify actors, filters what it finds against your Search Profiles, optionally scores each posting's fit with an LLM, and lets you triage the result in a list or a swipe deck. For the jobs you pursue it tailors a copy of your own LaTeX or Word CV and writes a cover letter, then tracks the application until it closes. It runs as a single Docker container with everything in one SQLite file, and it never submits an application for you.

This wiki explains how it works inside — what happens when you press something, what connects to what, and why it was built that way. The user-facing how-to lives in the repository's `docs/` folder.

```mermaid
flowchart LR
  SP["Search profiles"] --> RUN["Pipeline run"]
  SRC["Job sources"] --> RUN
  RUN --> LOC["Location and company filters"]
  LOC --> DUP["Duplicate check"]
  DUP --> SC["LLM scoring"]
  SC --> VIEW["Manage list and Swipe deck"]
  VIEW --> TAIL["Tailored CV and cover letter"]
  CV["Uploaded CV and brief"] --> TAIL
  TAIL --> LIFE["Applied, in progress, closed"]
```

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | The container, the server, the SQLite file, the helper programs, and how the app boots. |
| [CV upload and rendering](CV-upload-and-rendering) | How a LaTeX, Word or HTML CV is accepted only when it can be reproduced exactly, and how it is rendered back. |
| [Tailoring and cover letters](Tailoring-and-cover-letters) | Per-job tailoring from the personal brief, ATS coverage, the ghostwriter chat, cover letters and generated PDFs. |
| [Search profiles](Search-profiles) | What a profile holds — terms, places, sources, blocked companies — and how it drives a run. |
| [Job sources](Job-sources) | The built-in extractors, Apify actors and templates, their costs and health. |
| [Location matching](Location-matching) | How a job's location is judged against a profile's countries, cities and remote setting. |
| [Pipeline runs](Pipeline-runs) | What a run does step by step, its progress banner, multi-profile chains and scheduling. |
| [Job lifecycle](Job-lifecycle) | Job statuses, what moves a job between them, the applied mark, stale jobs, live status and adding jobs by URL. |
| [Manage and Swipe views](Manage-and-Swipe-views) | The job list, tabs, filters, sorting, the ctrl+K search and the Swipe deck. |
| [Duplicates](Duplicates) | How the same posting from different places is recognised, and how duplicates are reviewed. |
| [LLM providers and scoring](LLM-providers-and-scoring) | The provider layer, how fit is scored, model benchmarking, and the editable prompts. |
| [Settings and onboarding](Settings-and-onboarding) | The settings registry, the onboarding wizard, user profiles, sign-in and the database controls. |
| [Stats](Stats) | What the Stats page measures, including per-search-term yield. |
| [Dev lane](Dev-lane) | How changes are planned, reviewed, landed on this Gitea and collected into GitHub. |
