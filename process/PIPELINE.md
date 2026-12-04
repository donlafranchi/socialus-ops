# Pipeline — how work moves

**As of 2026-12-04** · Source: hand-written · Maintained by: hand (set by tend-docs from the last commit date; the owner confirms on next edit)

Five kinds of work, each with its own path, because bugs, UX changes and process fixes forced through the scenario pipeline fell outside it. Only scenarios go through design. Anything else is one of these five, or a ruling (`process/WHERE-THINGS-GO.md`).

| Kind | What it is | Opened by | Approval | Tracked as |
|---|---|---|---|---|
| **Scenario** | New feature or behavior a person experiences | Cowork, from IMAGINE or the PM | Cowork approves the scenario; the PM rules only on scope or a contested call | `planning/scenario-*.md` → Issues labeled `scenario` |
| **Change** | UX/UI polish, copy, layout, a small tweak to existing behavior | Anyone | User-facing copy: the PM ([public-is-draft]). Otherwise none | Issue labeled `change` |
| **Bug** | Something built doesn't do what its scenario or the code intends | Anyone | None. `launch-blocking` label if it is | Issue labeled `bug` |
| **Process** | A change to this repo's structure, rules, or lint — or to a skill in `~/Projects/skills` | Cowork, Code or the PM | Names the failure with a dated example, as the rule's "because" | A PR in the repo that owns the file. Cowork merges |
| **Chore** | Dependencies, config, deploy, tooling — nothing a member sees | Code | None unless it touches production ([production-asks-pm]) | Issue labeled `chore` |

## Paths

The build pipeline — fifteen steps from intake to the PM's look, and which steps each kind runs — is `process/PIPELINE-build.md` (shape approved by the PM, 2026-10-06). Working with the PM and through Dispatch: `process/DISPATCH.md`.

- **Process:** name the failure, change it on a branch, open the PR; Cowork merges. Small fixes any time. A reorganisation of the tree is rare, in one session, with a git tag first, because each past one left citations to the old layout.

## Rules of the road (guidelines)

- Anyone may open an Issue in `socialus-web` (Cowork via Dispatch too); only Code commits code there.
- A scenario's **spec** is ≤40 lines of Story, Acceptance, Not this; more is two scenarios. **Why** holds rationale and isn't counted: the cap keeps a spec small enough to hold in your head. Shape: `templates/scenario.md`.
- **Every scenario from F103 on answers the six-line value test in `## Why`** (the PM, 2026-10-05; labels in the template, worked example in `product/foundation/value-test.md`); `scripts/lint.sh` fails a new scenario missing any (F102 and earlier grandfathered). It asks *should this exist here at all* before criteria are written, because business hours were built because they were possible, cluttered the Page and were hidden.
- A scenario marks what it needs from a native platform (push, deep link, camera or photos, location, background work, native sign-in, a store review topic) with `[platform …]`, or `[platform none]` (`process/LIVING-DOCS.md` § Platform readiness); when `sync` deletes a shipped scenario, its markers move to the spine entry.
- A Change that needs acceptance checks is a Scenario. A Bug fix that changes a scenario's promise is a Change to the scenario first.
- Launch-blocking work displaces everything; `sync-roadmap` names what moved to Next.
- Work fitting none of the five: take the nearest path and open a process PR naming the gap.

## Verified or not

A claim that something works is worth the check behind it — a security PR once passed only on a laptop, couldn't apply its migration, and had no way to say so.

- **Every PR states how it was verified**, in one line: `live DB`, `local Postgres`, `unit tests only` or `not verified` (required for security and migration work). Laptop "tests pass" is `unit tests only` until CI agrees.
- **Unverified work opens as a draft**, naming the missing check and what would clear it.
- **"Shipped" answers "what calls it?"** A function whose only importer is its own test is substrate, not a feature (docs called browse nearly done while nothing called `browse_feed`).

## Decision rule — look first, then decide

Word for word. It applies to every agent and every decision, not only UI.

```
DECISION RULE (2026-10-04, the PM)
1. Look first: before designing or deciding anything, find what established platforms do for this exact use case. Name 2–3 precedents with links (e.g. Google, Apple HIG, Airbnb, Meetup, Yelp, Stripe, Linear).
2. Choose: pick the most relevant and elegant option for SocialUs, the simplest one that fits our rulings.
3. Well-worn path: if a clear, established pattern exists, decide and build it yourself. Label the Issue/PR "Path: well-worn", list the precedents, and don't wait for the PM.
4. New territory: if there's no well-worn path, the precedents conflict, or it touches a ruling, legal or privacy exposure, money, or member trust, label it "Path: new territory" and bring it to the PM as A/B/C with a recommendation before building.
5. When unsure which it is, say which in one line and lean toward deciding: the PM's time is the scarcest resource.
```

- The `Path:` line goes on every Issue and PR in the code repo; a lint there fails one without it ([guard-proves-itself]). Precedents and links go beside it, in the Issue before building and in the PR body. The reviewer's first pass checks the build against them; an unexplained departure is a finding.
- "SocialUs" and "our rulings" mean the project the method is running.

## Decision rights

**The PM decides only ideas, what is in each version (the MVP of a feature), and words and look-and-feel.** Agents decide the rest by the soul and defaults (`PRINCIPLES.md`) and the well-worn path, record a dated ruling where it governs, and report what they chose; **only new territory that conflicts with the soul goes to the PM**, as A/B/C (2026-10-25, because most open questions were ones the soul already answered). A PM-owned open question the soul answers is decided by whoever finds it. Money, legal and entity go to counsel. Beside the absolutes, not over them: copy stays a draft until approved ([public-is-draft]); production asks first ([production-asks-pm]).

## Who checks what

**Agents own whether a change is correct; the PM owns whether it is right.** Correct is testable (it compiles, tests pass, the migration applies, the rule is enforced); right is a judgment no test has an opinion on. The PM reads no code; he looks at the running page after merge (from the freeze, the labelled preview).

**He looks only at** *(2026-10-04, narrowed 2026-10-25)*: `Path: new territory` that conflicts with the soul, as A/B/C *before* building; **tone**, new or changed copy ([public-is-draft]); **a deviation** from the scenario, or a criterion with a judgment word (*clear*, *easy*). **Never at** migrations with no visible effect, tests, refactors, docs, infrastructure, dependency bumps. **`Path: well-worn` work that passed the reviewer's first pass merges without him.**

### The mechanism

Every PR body opens with exactly one of:

1. **"PM doesn't need to review."** plus one line why (well-worn work lists its precedents).
2. **The page on socialus.org (after merge; from the freeze, the labelled preview), three numbered steps, and what he should see**, labelled `human-review`, after the reviewer's first pass.

Steps are for someone holding a phone who hasn't read the ticket: *"Open the link, tap Create, choose Business."* No paths, function names, ticket numbers or jargon. **A change that cannot be described that way needs his eyes more, not less**: say so and label it anyway.

### A reviewer's first pass, before the PM sees it

*(the PM, 2026-10-04.)* **Before a UI PR merges or is labelled `human-review`, a reviewer agent that did not write the code runs a first pass,** so the PM sees only judgement calls: a broken rule that reaches him is a review that did not happen.

- **Who:** a fresh subagent or session, never the builder, because a gate judged by the party it constrains is waived (a self-declared accessibility review was marked N/A).
- **What:** it reads the diff, the Issue and its precedents, the scenario, `constraints/code.md`, the copy and design rules, and runs the app when a screen changed. A departure from the precedents or a binding ruling is a rule violation: it fixes it on the branch or sends it back, and checks again. Only what no rule settles goes to the PM. Checklist, severities and skips: the project's `REVIEW.md` (SocialUs: `socialus-web/REVIEW.md`, holding the PM's UX checklist of 2026-10-05 and tidy lines of 2026-10-06 verbatim).
- **How:** a GitHub review by the reviewing session (findings at `file:line`, fixes, judgement calls), named in one `Reviewed by:` line in the PR body. No check reads PR bodies for review words: one passed with the builder as its own reviewer, and a check that can't tell a review from a description of one is inert ([guard-proves-itself]). A gate returns when the reviewer posts under its own identity.
- **Screenshots on demand** *(the PM, 2026-10-27)*: the full matrix (every route, persona, six widths) runs from Actions → CI → Run workflow → full, for a UX redesign; per-PR pictures taken for two weeks were looked at once.
- **Never skipped silently:** if it can't run, label the PR `review-skipped` with the reason and run it when it can.

### When he merges without looking

Nothing blocks it: a gate the PM can't bypass on his own repo is worse than the problem. `human-review` **stays on after merge**, so `is:merged label:human-review` lists what shipped without his eyes: a list to review, not an alarm.

## Build rules — the Mac's load

*(the PM, 2026-10-04; new Mac 2026-11-11.)* Mac only (cloud sessions share no machine); it stays a build host. Machine-specific rules: `~/.claude/CLAUDE.md`.

- **At most 4 changes building or testing at once; Playwright `--workers=4`.**
- **One dev server port per change**, shut down when it finishes. **Close headless browsers after every run.**
- **Fan out network- and model-bound work; serialize browser and build work.** Searches, API reads, subagent thinking run in parallel; anything starting a browser, dev server or build waits its turn.
- **Worktrees are removed the day their branch merges** *(the PM, 2026-10-05)*: the merging agent runs `git worktree remove` (tree clean, nothing unpushed), then `git worktree prune`, because 136 stale worktrees once filled the disk (78GB).
- **No per-worktree dependencies or build output:** seed `node_modules` with an APFS clone of the main checkout's (`cp -cR`), never `npm ci`; delete `.next` after a run. At most 10 live worktrees per repo; a read-only or docs session reuses one.
- **One checkout per repo under `~/Projects`,** plus its worktrees. A retired checkout is removed once its untracked files (`.env`) are saved.
- **Weekly sweep, by the week's first build session:** `docker builder prune --filter until=168h`, `npm cache verify`, `git worktree prune` per repo, never pruning what a running build uses.
- **If a rule would slow a deadline, flag it to the PM before breaking it**, naming the rule. Never silently.

### Economy

*(the PM, 2026-10-05.)* Plan limits (CI minutes, deployments, model use) once ran out in a day of heavy building.

- **Push once, when ready** (every push runs CI); **stacks at most two PRs deep.**
- **Batch migrations:** fewer applies, one migration PR per milestone where practical, strictly ordered.
- **Match the model to the work:** cheaper for status, merges, doc sweeps, conflict catch-ups; top for design and tricky builds.
- **A loop ends with its PR;** nothing carries over. **No new paid tools before beta** unless one replaces PM time.

## Generated files

*(Path: well-worn, 2026-10-11.)* Precedents: [trunk-based development](https://trunkbaseddevelopment.com/), GitHub Linguist's [`linguist-generated`](https://github.com/github-linguist/linguist/blob/main/docs/overrides.md) (marked, not reviewed), lockfiles' "regenerate, don't merge" ([npm](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json)).

- **Feature PRs never commit generated files** (`DASHBOARD.md`, `STATUS.md`, `README.md`, `dashboard/status-dashboard.html`): only the workflow or a handoff regenerates them, on main, in a `docs: regenerate` commit; `scripts/lint.sh` fails a PR touching one otherwise. **Carve-out:** `constraints/` and `PLATFORM-*.md` ride with the PR changing their markers (`markers.py` fails one left stale).
- **A conflict in a generated file is resolved by regenerating it**, never merging.
- **A branch behind main merges main in,** never rebases; **main never waits for feature branches.** Manual edits to shared files (e.g. `CLAUDE.md` milestones) go in their own small PR and merge fast.

## Accepted risk

A lint finding ruled acceptable is recorded once (its dated `## Rulings` line plus one `accepted-risks/*.json` with an owner and a `review_by` the lint enforces) and stops being re-argued. File format, expiry and `scripts/advisor-diff.sh`: `process/LIVING-DOCS.md` § Expiring risks.

## Open questions

An unanswered question is marked **inline, in the file the answer will change**, and nowhere else (one once stood in three places at once). **The index is generated:** `STATUS.md` § Open questions, by `python3 scripts/markers.py index`, oldest first.

**The marker — copy this, without the backticks:**

`[open-question owner=don raised=2026-09-27] Where is a picture of a child detected — review before visible, or the uploader's word?`

- **`owner`** must answer (`don`, `cowork`, `code`), not who asked; **`raised`** is the first-asked date, never updated. The question on the same line; A/B/C and a recommendation below. In code, after the comment token (`-- [open-question owner=code raised=…] …`). In backticks it is a mention, not a marker.
- **Where:** what a member experiences → the scenario's `## Why` (no scenario yet → its spine entry in `product/`); only how it's built → the `socialus-web` Issue body, Code owns it; one line of code or one migration → a comment on that line. **Never** in a PR description, commit message or Issue comment (unscanned, uneditable once merged, so it can't close), nor in `PRINCIPLES.md`, which holds answers. An Issue restating a scenario's question points at it.
- **Who writes one:** whoever raises a question they won't answer this session, instead of *"open"*, *"TBD"* or *"needs a ruling"*.
- **Closing.** `owner=don`: a dated ruling first ([ruling-is-dated-line]); **the same commit** removes the marker and edits the text it changes, by whoever records the ruling (Cowork, or Code when it reached an Issue). `owner=cowork` / `owner=code`: the change's commit removes it and says so; a ruling only if it would otherwise be re-argued. **Never deleted without an answer:** a moot one closes with a commit message saying why, and a scenario or Issue carrying one isn't deleted or closed until it is answered or moved.
- **Checks.** `scripts/lint.sh` (in `.github/workflows/lint.yml`) fails a marker missing an owner, date or question, or in `PRINCIPLES.md`, after proving its checker rejects every bad fixture in `scripts/fixtures/markers/` ([guard-proves-itself]); other markers: `process/LIVING-DOCS.md`. `socialus-web` CI runs the same grammar on code comments. Issue bodies aren't gated; a malformed marker there shows in the index as malformed.

## Rulings

The PM's dated process rulings for SocialUs, moved verbatim from the planning repo (2026-10-12). Words are not edited; a superseded one is deleted, and the refine pass folds each into the rule above it serves.

- **2026-10-25 — Decision rights: the PM decides only ideas, what is in each version, and words and look-and-feel; agents decide the rest by the soul and defaults, record it and report; only new territory that conflicts with the soul goes to the PM.** The PM approved the plan 2026-10-25. [always] [binds tiers=planning,code surfaces=process build=none]
- **2026-10-11 — The pipeline guard is trimmed (option A): bookkeeping meta PRs self-merge on green; the PM owns two numbers, docs current and overrule rate; the other three (main stays green, reviews happen, nothing closes half-built) are Dispatch alarms that reach the PM only after two red readings in a row.** The PM, 2026-10-11, `socialus-ops` #106. [replaces none] [binds tiers=planning surfaces=process,dashboard build=none]
- **2026-09-12 — A change that cannot be described in three plain steps needs the PM's eyes more, not less.** The PR says so and carries the label. An agent unable to explain it without jargon has found something worth his attention.
- **2026-09-12 — Spine entries use labelled slots from a closed set: Now · Later · Blocked · Trigger · Never.** The PM: *"minimize prose, maximize formatting for readability and differentiation."* One line when one line says it; slots when an entry carries more. **The closed vocabulary is the anti-sprawl mechanism** — a thing fitting none of the five slots is either systems-doc detail or a `DECISIONS.md` line, so the format cannot quietly grow back into prose. Replaces the same-day decision to compress multi-part entries onto one dense line, which was terse but unscannable.
- **2026-09-12 — Entries added to `IMAGINE.md` carry a date, an owner, and one line saying what would make them real.** Plus a separation of the PM's framing from any agent analysis, where both exist. Retiring an entry is the normal outcome, not a failure. Entries predating the rule are distillations with git history behind them and are not retro-fitted.
