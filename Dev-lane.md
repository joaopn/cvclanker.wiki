This page is about how changes to CV Clanker are made, not about the app itself: how an agent working in the sandbox turns a request into a pull request, how you review and land it, and how it reaches your GitHub repository. Everything an agent produces passes through this Gitea instance first; nothing reaches GitHub until you collect it.

## How it works

```mermaid
flowchart LR
  GH["Your GitHub repo"] -->|"mirrored"| UP["upstream: read-only mirror"]
  UP -->|"sync: rebase dev onto mirror"| DEV["origin/dev on the agent fork"]
  DEV -->|"rs-wt new"| WT["agent/name branch in its own worktree"]
  WT -->|"push early"| PR["Pull request into dev"]
  PR -->|"preview webui"| YOU["You review and click"]
  YOU -->|"land it"| LAND["rs-land: fast-forward, tag, delete branch"]
  LAND --> DEV
  DEV -->|"rs-fetch cvclanker --pr N"| GH
```

| Remote | Where | Who writes |
|---|---|---|
| `upstream` | the mirror of your GitHub repo on this Gitea | nobody here — it follows GitHub |
| `origin` | the agent's fork on this Gitea | agents, through branches and pull requests |

The base branch is `dev`. `main` is stale and never a target.

### One piece of work, start to finish

1. **Plan.** You ask for something; the agent reads the code, measures, and comes back with a plan and its open questions. The plan is mirrored as a Gitea issue.
2. **Go.** Nothing is built until you say so in the session ("go", "go, but change X"). An answer to a question, a card in Next or an issue on the board is not a go.
3. **Worktree.** The agent creates `agent/<name>` from the current `dev` in its own worktree; the shared clone never leaves `dev`.
4. **Pull request, early.** The first working slice is pushed and the PR opened against `dev` straight away, so you have something to read while the work continues.
5. **Review per slice.** Each commit-sized slice gets an adversarial review by a fresh read-only checker agent, plus the type check, the full test suite and biome, run in the tools image. Any code change after a review gets a fresh review.
6. **Preview.** A copy of the app built from the branch is started at PR-open and its URL given to you — port 3005, or the next free port when another preview holds it. On 3005 it runs against the sandbox's own database; on any other port it runs against a copy of it, so changes made there vanish with the preview.
7. **Land.** When you say "land it", `rs-land` fast-forwards `dev` to the PR, tags it `<pr>-<feature>` and deletes the branch; the preview is torn down.
8. **Collect.** You pull it into GitHub with the command at the end of every PR body: `rs-fetch cvclanker --pr <N>`. The mirror then carries your collected commits back, and the next sync rebases `dev` onto them.

### The boards

Open issues are cards on the Gitea project boards, one board per `area:*` label. Every open issue carries exactly one area label, which decides its board; changing the label moves the card and keeps its column.

| Board | Covers |
|---|---|
| **sources** | Built-in extractors, Apify actors and their cost |
| **location** | Location matching and remote profiles |
| **pipeline** | Runs, scheduling and Search Profiles |
| **jobs** | Job statuses and actions, tailoring guards, duplicates, the jobs table |
| **ui** | The Manage, Swipe and CV screens, accessibility |
| **platform** | Database, security, settings, onboarding, LLM plumbing, tooling, docs |

Every board has the same five columns:

| Column | Meaning |
|---|---|
| **Now** | an agent is on it, or its PR is open and waits for review |
| **Next** | your stack, top first — where "work on the next issue" picks from |
| **Decide** | a question that blocks the work waits for you |
| **Inbox** | filed, not placed yet (where new cards land) |
| **Backlog** | parked |

```mermaid
stateDiagram-v2
  [*] --> Inbox: issue filed
  Inbox --> Next: you place it
  Inbox --> Backlog: you park it
  Next --> Now: work starts after your go
  Now --> Decide: blocking question asked
  Decide --> Now: answered
  Now --> Next: work stopped early
  Now --> [*]: PR landed, issue closed
```

Agents move cards only through `rs-board`; you move them by dragging. A card you drag out of Decide loses its decision label — the column wins.

### Ledgers and issues

Bugs found along the way that are not the current work are recorded as `B<n>`, improvements as `I<n>`, each with a symptom, a reproducer and a fix sketch. Codes are never reused or renumbered. Every entry is mirrored verbatim as a Gitea issue whose title starts with its code, so "do B12" names exactly one thing; the issue is closed naming the PR when the fix lands. A fix always lands in its own PR, never inside unrelated work.

## Design decisions

### Nothing starts without your go

An agent can read, measure and plan freely, but creating a branch, editing a tracked file or opening a PR needs your explicit instruction in the session. A misread request costs you a minute to correct as a question and a day to unwind as built work.

### Every piece of work gets its own worktree

Several agents can work this repository at once and they share one clone. If one of them switched the clone's branch, every other agent's next branch would silently start from the wrong place — so the clone stays on `dev` permanently and all work happens in per-branch worktrees.

### `dev` stays a straight line on top of your repo

Collection replays commits one by one, and a merge commit cannot be replayed that way. So `dev` is never merged with the mirror: each sync rebases it onto the mirror's head, which drops the commits you have already collected and keeps only what is new. Agents commit under the same identity your collection uses, so a collected commit keeps its id and the sync is normally a plain fast-forward.

### Landing is fast-forward only, with a tag

`rs-land` refuses anything that is not a fast-forward of `dev` rather than merging, so what lands is byte-for-byte the commits you reviewed. Each landing leaves a `<pr>-<feature>` tag as the permanent record of what landed, even after the branch is deleted and the commits are rewritten by collection.

### The PR opens at the beginning

An open PR costs nothing and gives you something to read, comment on and click while the work is still going — and the preview is tied to PR-open. Holding a branch back until every review round is green was tried and left you with nothing to look at.

### Every slice is reviewed adversarially

A reviewer that starts without the implementer's reasoning judges the code, not the story about it. Making the review optional for "display-only" changes was proposed and rejected: the change that prompted it was labelled display-only and still carried a migration and two write paths.

### No CI

The repository has no CI on purpose — it is treated as attack surface. The type check, the tests and biome run locally in a tools image built from the same Dockerfile, before every commit.

### This wiki stays on Gitea

Collection takes only the code repository, so this wiki never reaches GitHub. It is checked against each landed PR and updated where the PR changed how something works.
