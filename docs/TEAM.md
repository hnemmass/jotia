# jotia — team organisation

This file says who does what and how the work is managed from start to finish. It extends `docs/PLAN.md` (what to build, in which order) and `docs/design/04-final-decisions.md` §6 (ownership). The reference version was produced by an AI integrator and its subagents (see README → How AI was used); this plan is how **the team rebuilds, reviews and defends it**, one section of `docs/BUILD_GUIDE.md` at a time.

> Change recorded: `docs/design/01-product-design.md` line 12 named aachata "team lead + repo owner". Per the team's decision, **Hamza Nemmassi is the chef d'équipe**; `04-final-decisions.md` (which wins over 01) leaves roles open, so nothing else conflicts.

## 1. Roles

| Member | Role | What the role means |
|---|---|---|
| **Hamza Nemmassi** (`hnemmass`) | **Chef d'équipe** (team lead = Project Manager; also holds the Product Owner and Tech Lead hats) | Plans the waves, assigns the tasks, reviews and merges every pull request, owns `main`, `PROGRESS.md` and the checkpoints, unblocks the others, decides when the design is silent, and answers for the whole project at the evaluation. Writes **no feature of their own**: their output is the plan, the reviews, the merges and the green `make check`. |
| `kbarkan` | Développeur | Builds and defends the features listed in §2. |
| `aachata` | Développeur | Builds and defends the features listed in §2. |
| `kraoui` | Développeur | Builds and defends the features listed in §2. |

Only logins are known in the repository; full names of the three developers can be added to this table.

## 2. Work split in three

The four parts of `04-final-decisions.md` §6 gave Part 4 (public API, monitoring, backups, demo, CI) to the team lead. As the lead now manages instead of coding, **Part 4 is redistributed** so that each developer ends up with a similar load. Parts 1 to 3 stay with their owners.

| Developer | Original part | Added from Part 4 | Final scope |
|---|---|---|---|
| **kbarkan** | Part 1: foundation (T00–T07 explanation), F01 accounts, F03 files + profile, F05 listings, F11 roles + admin, F13 42 OAuth, F16 ratings | **F17** backups + `/status` (it saves the uploads folder written by the file service kbarkan owns) | 8 items |
| **aachata** | Part 2: F04 live connection + friends, F09 chat + attachments, F10 notifications, F12 two-factor | **F07** monitoring (Prometheus, exporters, Grafana, alerts) **+ CI** (`ci.yml`) | 6 items |
| **kraoui** | Part 3: F02 design system + legal pages, F08 search, F14 reports + moderation, F15 languages + RTL, F19 browsers | **F06** public API + API keys + Swagger, **F18** demo dataset (both sit on the listings and search services kraoui already knows) | 7 items |

Why these assignments: each added feature is next to something the developer already owns (files → backups, metrics and tests → monitoring and CI, listings and search → public API and demo). If the load turns out unbalanced during the rebuild, the lead moves a feature and records it in `PROGRESS.md` → "Decisions taken".

Documents follow the owner: the explanation docs and defense entries of F06/F07/F17/F18 stay in `docs/learn/part4/` and `docs/defense/part4-hnemmass.md` (file names unchanged), but each new owner reads them, keeps them true, and defends their own feature. The lead reads all of them.

## 3. How the lead manages, from start to finish

Rules that apply in every phase (they come from `CLAUDE.md` and `04-final-decisions.md` §2):
- One short branch per feature `feat/<id>-<name>` → pull request → CI green → **"Rebase and merge"** into `main`. Never squash, never commit on `main`.
- Definition of done = `04-final-decisions.md` §7. The lead does not merge anything that does not meet it.
- At most **two developers on a wave at once**. Shared files (`schema.prisma`, `shared/`, translation files, router) get small additive changes only; the lead resolves conflicts.
- A task that fails three times is reverted, marked "blocked" in `PROGRESS.md`, and the team continues by priority (P0 > P1 > P2 > P3).

| Phase / wave | Tasks | Developers | What the lead does |
|---|---|---|---|
| **Kick-off** | read `docs/design/` 01–06 together | all | Presents the plan and this split; each developer confirms their scope; opens the board (`PROGRESS.md`). |
| **Phase 0** (P0) | T00–T07 monorepo, Docker + nginx, Prisma schema, `shared/`, backend + frontend skeletons, tests + `make check`, docs skeleton | kbarkan leads, others follow along | Reviews and merges the foundation, checks `make env && make` and `make check`, tags **`checkpoint-0`**. |
| **Wave 1** (P1) | F01 accounts + sessions · F02 design system + layout | kbarkan · kraoui | Reviews both PRs against the design, merges, runs `make check`. |
| **Wave 2** | F03 files + profile · F07 monitoring | kbarkan · aachata | Same; checks `/metrics` is not reachable through nginx. |
| **Wave 3** | F05 listings · F04 live connection + friends | kbarkan · aachata | Same; checks the visibility rules and the 10 s presence grace. |
| **Wave 4** | F08 search · F09 chat + attachments | kraoui · aachata | Same; checks garbage input gives 4xx, never 500. |
| **Wave 5** | F06 public API · F10 notifications | kraoui · aachata | Same; checks the API key rules and the notification coverage audit. |
| **Checkpoint 1** | P1 complete (the 14 points) | all | `make check` + `make e2e`, reviews the screenshots, updates `PROGRESS.md`, tags **`checkpoint-1`**, decides the attachments safety exit if needed. |
| **Wave 6** (P2) | F11 roles + admin · F12 two-factor | kbarkan · aachata | Reviews, merges; checks the 2FA ↔ self-delete wiring. |
| **Wave 7** | F13 42 OAuth · F14 reports + moderation | kbarkan · kraoui | Reviews, merges; gets the 42 credentials registered. |
| **Wave 8** | F15 languages + RTL audit | kraoui | Reviews; organises the native proofreading of `fr` and `ar`. |
| **Checkpoint 2** | up to 19 points | all | `make check` + `make e2e`, tags **`checkpoint-2`**. |
| **Wave 9** (P3) | F16 ratings · F17 backups + status | kbarkan (both, one after the other) | Reviews, merges. |
| **Wave 10** | F18 demo dataset · F19 additional browsers | kraoui (both, one after the other) | Reviews, merges; adds real demo photos; runs `make e2e-all` with Edge installed. |
| **Wave 11 — final** | F20 README, defense kit, build guide | whole team (lead integrates) | Completes README (roles, contributions, channels), checks module names and points against the subject PDF, final `make check` + `make e2e-all`, tags **`final`**. |
| **Evaluation prep** | defense kit | all | Runs one mock defense per developer using `docs/defense/`, follows the demo order in `docs/defense/README.md`, and speaks for the whole project. |

## 4. Weekly rhythm (to confirm with the team)
- Short stand-up each working day: done / next / blocked.
- Wave review: the lead reads each PR the same day it is opened.
- End of each wave: the lead updates `PROGRESS.md` (task status, decisions, problems) and commits.
- Channels and meeting times: to be decided by the team and written in README → Project Management.
