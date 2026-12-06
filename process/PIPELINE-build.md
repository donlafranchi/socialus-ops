# The build pipeline: fifteen steps, intake to the PM's look

**As of 2026-12-04** · Source: hand-written · Maintained by: hand (set by tend-docs from the last commit date; the owner confirms on next edit)

*(The PM approved the 15-step shape, 2026-10-06.)* The rest of how work moves — the five kinds, decision rule, who checks what, build rules — is `process/PIPELINE.md`.

**Model tiers.** *Top* (currently Opus): concept, new territory, scenarios with RLS or money, tricky builds, RLS review. *Mid* (currently Sonnet): routine builds, tickets, UX, copy and visibility reviews. *Light* (currently Haiku): intake, labels, a11y triage of machine output, smoke comparison, dashboard.

## (a) Overview

Gates, and what enforces them, are in (b).

| # | Step | Owner · tier | Target | Runs in parallel with |
|---|---|---|---|---|
| 1 | Intake | Dispatch · light | 2 min | everything |
| 2 | Concept | Cowork plan · top | 10 min | 3 |
| 3 | Research | research subagents · light/mid | 15 min | all items at once |
| 4 | Decision | well-worn: the loop · mid; new territory: the PM | 5 min / PM queue | other items keep moving |
| 5 | Scenario | Cowork plan · mid (top if RLS/money) | 20 min | 6 for other items |
| 6 | Tickets | Code loop · mid | 15 min | 5 for other items |
| 7 | Tests first (red) | Code loop · mid | part of 8 | network work only |
| 8 | Build | Code loop · mid (top if tricky) | one Issue per loop | Mac capped by `PIPELINE.md` § Build rules |
| 9 | Journey check | CI + light reader | 10 min (CI) | 10, 11 |
| 10 | Visibility review | CI + reviewer · mid (top if RLS) | 15 min | 9, 11 |
| 11 | UX/UI review | reviewer agent · mid | 15 min | 9, 10 |
| 12 | Fix loop | Code loop · mid | 30–45 min | other loops |
| 13 | Merge/migrate/deploy | Code loop · light | 15 min | other loops |
| 14 | Live smoke | CI + light reader | 10 min | next batch's build |
| 15 | PM review | the PM, via Dispatch | his time, Fri–Mon | everything |

## (b) Step by step

Each step: purpose · **owner**, tier · in → out · **gate** · **failure**.

### 1 · Intake
Every ask becomes one filed, findable thing; nothing is acted on from chat. **Dispatch**, light. The PM's message → a `socialus-web` Issue (`.github/ISSUE_TEMPLATE/work.md`) with `Kind:`, `Scenario: F###|none`, `Path:`, one `area:<name>`, a milestone, and the one-line reply (`DISPATCH.md` § Intake and the Code loop). **Gate:** issue-lint (Kind, Scenario, Path); `dashboard.py` shows a missing area or milestone as `?`. **Failure:** `needs-fix`; Dispatch edits it the same hour.

### 2 · Concept
Does the idea have a shape yet? **Cowork plan**, top; **new scenarios only**. The Issue → a spine entry in `product/` (it has a noun, verb or surface) or an `IMAGINE.md` entry (it has none; the Issue waits, labelled `after beta` unless the PM said otherwise). **Gate:** plan lint green; an entry moves, never copies. **Failure:** fix the doc in the same PR.

### 3 · Research and precedents
Look first: most decisions were already made by someone else. **One research subagent per item**, light for well-known UI patterns, mid for privacy, money or moderation; a batch fans out at once. The Issue → 2–3 linked precedents and a `Path: well-worn | new territory` line. **Gate:** `check-path-line.cjs` (issue-lint). New territory is required when it touches a ruling, legal or privacy exposure, money or member trust. **Failure:** missing line → `needs-fix`; unsure → say so in one line, lean well-worn.

### 4 · Decision
Record the choice where those it binds read it. **Well-worn:** the loop, mid; the Issue body is the record (precedents + choice), no ruling unless it binds more than this Issue. **New territory:** the PM, via the PM queue as A/B/C with a recommendation, one at a time → a dated ruling under `## Rulings` in its scenario with `[binds …]`, worded with "currently", a rationale at `socialus-plan planning/research/<topic>.md`, `constraints/` regenerated. **Gate:** plan lint (constraints fresh, `[replaces]` where it reverses). **Waiting:** the item is held and the loop builds the rest; new territory lands with the PM Friday to Monday.

### 5 · Scenario
A story and binary acceptance a test can discharge. **Scenarios only.** **Cowork plan**, mid; top for RLS, money or moderation (`planning-filter` skill). Spine entry + decision → `planning/scenario-F###.md`: Story, Acceptance, Not this (≤40 lines), `## Why` with the six value-test answers, `[platform …]`, `gates: launch` where it does, and a 5 Deadly Sins line under Why naming any sin found, or "none".
- **Gate:** plan lint (length, value test, platform marker); Cowork review flips `status: approved`. A criterion with a judgement word (*clear*, *easy*) is marked for the PM.
- **Ethos and pitch test:** the scenario names the soul line it serves and, if `PRINCIPLES.md` has `#pitch`, the `cap-n` it moves (or none). Extracting, or deciding where a choice would do, fails it; a soul conflict or a capability moved against the member goes to the PM. And: **does it need us in the loop? If so, why, and when do we step out?** [always]
- **Failure:** over 40 lines → two scenarios. A sin found → cut it before approval and name what left.

### 6 · Tickets
Buildable slices, each one PR or less. **Code loop**, mid (`build-ticket`, which writes the Issue first). Approved scenario → Issues `F### · T### · name`, inheriting area and milestone; a ≤20-line architecture note when schema, RLS or routes move; a `Visibility:` line naming the matrix rows touched (`pages.select`, `posts.select as signedOut`) or `none`. **Gate:** issue-lint. **Failure:** `needs-fix`; the loop fixes it.

### 7 · Tests first (red)
The test proves it can fail before the code makes it pass ([guard-proves-itself]). **Code loop**, same session as 8. Failing Vitest/Playwright tests marked `// [guards F###.n]`, new rows in `evals/visibility/matrix.ts`; the branch's first commit is `test:` and red locally. **Gate:** the reviewer checks a red commit precedes the green one; the guard coverage check, once built ((e)), will fail a criterion nobody claims. **Failure:** a criterion with no test is a finding in 12. Bugs always need a failing regression test.

### 8 · Build
The smallest code that turns red to green. **One Code loop per Issue**, mid; top for RLS, migrations with data, or a failed second attempt. The Issue → one PR (stacks at most 2 deep), draft until verified, pushed once when ready, stating how it was verified. **Gate:** `Lint, types, build`, `Unit tests`, `Migrations applied` green, required by the ruleset. **Failure:** fix forward on the branch. Never improvise around a scenario: a divergence stops and asks `socialus-plan` for a scenario change. Cloud loops are unlimited.

### 9 · Journey check
A builder persona does the real thing end to end. **CI** runs the area's builder journeys (`evals/builders/journey.spec.ts`, plus any area spec) against the throwaway local stack (nightly, or Run workflow → journeys), producing `friction.md`, diffed against main's last log; a **light reader** turns friction into findings. **Gate:** no journey halts and no friction line main doesn't have (CI `journeys` step). **Failure:** a halt is a bug fixed in 12; new friction is a finding. A loop whose flow has no journey adds its steps in 7.

### 10 · Visibility review
Who sees what is right for each persona (signed out, member, owner, operator, builder), in the database and the UI. **CI** for the database half; **the reviewer**, mid, top when the diff touches policies, views, `security definer` functions or `supabase/migrations/`.
- **Database half:** `tests/visibility.test.ts` runs every row of `evals/visibility/matrix.ts` (resource × persona → `none | own | parties | all`, plus withheld fields) against the local stack as each persona's JWT and as `anon`, and proves itself on a deliberately open policy it must reject.
- **UI half:** the reviewer checks each changed route as each persona against the matrix and the `constraints/code.md` rulings on surfaces `rls`, `visibility`, `signed-out`, `members`.
- **Gate:** CI `visibility` green; for any PR touching `src/app`, `src/actions` or `supabase/`, the reviewer's GitHub review names the personas and rows checked, with a one-line verdict.
- **Failure:** a mismatch with a ruling is a rule violation, fixed in 12. A case no ruling covers is privacy: `Path: new territory`, to the PM as A/B/C, while the batch keeps moving.

### 11 · UX/UI review
The PM sees only judgement calls, never a broken rule. **The reviewer agent** that did not write the code (`PIPELINE.md` § A reviewer's first pass), through three lenses:
- **Layout and tidy:** tidy and contained, one primary action, all states, thumb reach, no horizontal scroll at 390, precedent match, a Nielsen pass, and the verdict "neat, tidy, organized? Most cluttered thing:" at 390 and 1280.
- **Accessibility:** axe-core results, focus order, tap targets ≥44px, labels and alt text, WCAG 2.1 AA.
- **Copy and voice:** `voice-and-tone.md`; every new or changed member-facing string is listed for the PM's tone look ([public-is-draft]).

**Gate:** its GitHub review, by the project's `REVIEW.md`, with no blocking finding open. **Failure:** findings go to 12.

### 12 · Fix loop
Clear every rule-level finding in one pass. **Code loop**, mid. Findings from 9–11 → one fix commit set, one push; the reviewer re-checks only its failed lines. **Gate:** only items no rule settles remain for the PM; no blocking finding open. **Failure:** after 2 loops, a finding still open is a judgement call (to the PM) or a non-blocking `bug ·` Issue in the same area. Never a third loop.

### 13 · Merge, migrate, deploy
The database goes first, then the code, and the deploy proves itself. **Code loop**, light. **Order:** apply the batch's one migration and confirm it in the database (command, order and who applies: `DISPATCH.md` item 3) → `Migrations applied` green → `gh pr merge --auto --squash` → Vercel deploys main → deploy-health green → per-branch worktree removed, `.next` deleted. **Gate:** required checks (ruleset), deploy-health (`/api/health/db`, `/api/health/schema`). **Failure:** `applied` red → apply first. deploy-health red → a fix-forward PR labelled `launch-blocking`, which displaces everything. A production rollback asks the PM ([production-asks-pm]).

### 14 · Live smoke check
Confirm on socialus.org that what passed locally works live. **CI** (`smoke-live.yml`, after deploy-health and daily); a **light reader** compares. The changed routes of every PR merged since the last smoke × builder accounts (signed out, stranger, member, owner of the affected kind, operator) at 390 and 1280, **read-only** (opens and taps, never creates) → screenshots and text dumps → a PR comment: `Live smoke: pass` or a list. **Gate:** every screen loads with no error or console error, and no persona sees text the matrix denies it; a must-fail spec (a route that doesn't exist, asserted to load) runs first. **Failure:** a `bug · live: <screen>` Issue in the area, `launch-blocking` if a screen errors or anything leaks; fix forward.

### 15 · PM review
The PM judges whether it is right, once per area. **The PM**; Dispatch queues it. An area whose batch passed 14 shows "ready for your look" in `DASHBOARD.md`; Dispatch sends one area at a time, Friday to Monday, as `PIPELINE.md` § The mechanism describes, with the judgement calls and new copy. His feedback is filed as new Issues (back to 1), never fixed from chat. **Gate:** when `PREVIEWS_MODE` is `labelled`, a `human-review` PR gets his look on its preview **before** 13.

## (c) By change type

✓ runs · – skipped · ½ runs in part

| Step | Scenario | Change: UI | Change: copy only | Bug | Migration only | Chore | Docs only | Process (ops repo) |
|---|---|---|---|---|---|---|---|---|
| 1 Intake | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – (no Issue; dated branch) |
| 2 Concept | ✓ | – | – | – | – | – | – | – |
| 3 Research | ✓ | ✓ | – | – | ½ if new shape | – | – | name the failure (the rule's because) |
| 4 Decision | ✓ | ½ new territory only | – | – | ½ arch note | – | – | ½ if the PM rules |
| 5 Scenario | ✓ | – | – | – | – | – | – | – |
| 6 Tickets | ✓ | – (the Issue is the ticket) | – | – | ✓ arch note | – | – | – |
| 7 Tests first | ✓ | ½ if behaviour changes | – | ✓ regression test | ✓ | – | – | ✓ bad fixture for any new lint |
| 8 Build | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (CI skips) | ✓ |
| 9 Journey | ✓ | ½ if a flow changes | – | ½ if a flow broke | – | – | – | – |
| 10 Visibility | ✓ | ½ UI half | – | ½ if who-sees-what | ✓ DB half (policies/views/functions) | – | – | – |
| 11 UX/UI | ✓ all lenses | ✓ all lenses | ½ copy lens | ½ touched surface | – | – | – | – |
| 12 Fix loop | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – |
| 13 Merge/deploy | ✓ | ✓ | ✓ | ✓ | ✓ apply first | ✓ | ✓ | ✓ Cowork merges |
| 14 Live smoke | ✓ | ✓ | ½ text check | ✓ the fixed screen | ½ deploy-health only | ½ if runtime deps/env | – | – |
| 15 PM review | ✓ | ½ if judgement calls | ✓ tone, always | – unless visible | – | – | – | – |

**What each shortcut risks:**
- **Change skips 2, 5, 6:** a change that grows acceptance checks is a scenario in disguise; issue-lint flags checkboxes on a non-scenario.
- **Copy only skips 9–10:** a string that reveals something (a count, a name) leaks unseen. The copy lens flags any string carrying data, which promotes it to "Change: UI".
- **Bug skips 2–6:** a fix that changes a scenario's promise ships unapproved, so it is a change to the scenario first.
- **Migration only skips 11 and 15:** a policy change has visible effects, which is why the DB half of 10 is mandatory.
- **Chore skips reviews:** a dependency bump that changes rendering (Next, Tailwind) is invisible until live, so chores touching `package.json` runtime dependencies run 14.
- **Docs only skips PR CI:** main runs it after merge; a doc a lint reads (markers, `[binds]`) can still break main, and the loop fixes forward.

## (d) Speed plan

1. **Browser work runs in CI:** journeys, visibility and smoke run on GitHub runners (standard-runner minutes are free on the public `socialus-web`); the Mac's build slots do builds and local unit runs only.
2. **One reviewer reads the diff** and posts a GitHub review; the full screenshot matrix runs on demand for a redesign (`PIPELINE.md` § A reviewer's first pass).
3. **One Issue, one loop, one PR,** fixed in one pass: one migration, review, apply and smoke per PR.
4. **New territory never stalls a loop:** it waits in the PM queue; the PR ships without it and it rides the next Issue.
5. **Skip by change type** per (c); the PM looks at one area at a time (15).

**A typical loop** (one well-worn Issue of about 3 criteria, possibly a migration) takes **about 3–5 h of agent time**, mostly build (1–3 h) and the fix loop (45–60 min). Loops run as many at once as there are Issues and sessions, the Mac's limited by its build slots.

## Day and night

*(The PM, 2026-10-06.)* Heavy checks run overnight, so days go to building and results are ready by morning.

- **Day, per push:** build, tests, lint, the visibility matrix and the reviewer's pass.
- **Night,** scheduled GitHub Actions on `socialus-web`'s free minutes: the full builder journeys (step 9), the live smoke (step 14), dependency and advisor checks, and the dashboard refresh.
- A failure found overnight becomes a `bug ·` Issue in its area, and a loop picks it up (step 12).

## (e) Still to build

Every gate above is built except the guard coverage check (step 7, `socialus-web` #435, can wait until after beta): CI fails a scenario PR whose cited scenario has a criterion no `[guards]` marker claims.
