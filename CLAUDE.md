> **SETTLED — do not re-raise:** SocialUs is built for the primary benefit of its members, the people who use it. Members are not investors, owners or payees, and no money return is promised; any future financial return is open, and its legal side goes to `socialus-legal` for counsel and never comes back to the PM as a decision (the PM, 2026-11-18, replaces "members are the investors"). SocialUs takes transaction income; any 'no fee' language is retired.

# socialus-ops — the method

> **New rules and concepts:** the reviewed knowledge store v2 content is in `~/Projects/socialus-plan/product/knowledge-v2/` until the store is live (#1558). Read it before deciding anything. Where it differs from the old store, it wins.

How agents build a product with a PM who rules and does not read code. This repo holds how SocialUs is built (`process/`) and how it is run (`operations/`). Its planning lives in `socialus-plan`, its code in `socialus-web`, its design in `socialus-design`.

## Where the rules are

Each rule has one home; this file points, it does not repeat.

| For | Read |
|---|---|
| How to talk to the PM | the store: `get practice.talk-to-the-pm`, before your first reply to the PM or to Dispatch |
| How to decide (decision rule, decision rights, who checks what, the five kinds of work) | `process/PIPELINE.md` |
| What may never be broken, and the test for adding one | the store: `live` for how-deciding, ci-and-deploys, words-and-voice, moderation-and-reports, privacy (absolutes come first); the test is `practice.absolute-needs-four-harms` |
| Handling a report or incident, going live | `operations/` (the safety runbook, the go-live prompt) |
| Whether something may be a file at all | `docs.tsv`. Content that is a rule, decision, practice or how-to goes in the store; a new `.md` fails lint unless listed there with why and a review-by date. |
| How a living doc is kept current | `process/LIVING-DOCS.md` |
| What a generated file is, why it exists, who reads it, when it is still needed | the `GENERATES` block at the top of the script that writes it; `python3 scripts/generators.py check` |
| Speed, the PM's phone-side agent, councils | `process/PERFORMANCE.md`, `process/DISPATCH.md`, `process/council-roles.md` |

In those files, `PRINCIPLES.md`, `STATUS.md`, `IMAGINE.md`, `planning/`, `product/`, `constraints/` and `accepted-risks/` mean the project's planning repo.

## When to ask the store

The knowledge store is the MCP server at `socialus.org/api/knowledge/mcp` (tools: `live`, `search`, `get`, `history`, `as_of`, `precedents`, `why`, `concept`, `how`, `review_method`, `upkeep`, `propose`).

| When | Ask the store |
|---|---|
| Starting work in an area | `live` for each concern touched |
| Deciding something not covered | `precedents`, then `search`. No well-worn path means A/B/C. |
| Opening or merging a PR | `how` reviewing and `how` shipping |
| Planning, or writing a scenario or ticket | `how` planning |
| Writing or trimming docs | `how` docs |
| Any work, first | `git grep '\[direction'` in socialus-plan: a ruling tagged `[direction replaces=…]` is the path forward. An older ruling about what it replaces is retired on sight with one line on what it becomes; rulings that protect members (privacy, safety, legal, money) are never retired by a direction. |
| Two live records conflict | `get`, `history`, `why`. Build to the newer, then `propose` retiring the older with the reason so one remains. A refusal is kept as a flag for the PM. |
| "What did we decide back then", or how an idea changed | `as_of`, `concept` |
| Judging a new tool or method | `review_method` |

If the store can't be reached, say so and work from the repo docs.

## Changing the method

A PR is for code, migrations, CI, scripts and agent configuration. Knowledge (a rule, ruling, practice or how-to) goes through the store with `propose`, never a new file or a PR (`practice.code-by-pr-knowledge-by-store`, the PM, 2026-11-29); a PR on a markdown file only moves its content into the store and deletes it.

Branch `process-YYYY-MM-DD-slug`, commit `docs: what`, PR, self-merge when `lint` is green, then copy any changed script into each project that vendors it. To start a new project on the method, copy `scripts/`, `.github/workflows/lint.yml` and `templates/` into its planning repo.

Every PR fills `Door:`, `Cleanup:` and `Friction:` (`.github/pull_request_template.md`, checked by `door`, factory practices, the PM, 2026-12-04). Two-way (a revert puts it back) self-merges on green; one-way (sign-in, secrets, money, data migrations that change what exists, destructive changes, the door check; `.github/one-way-paths.txt` is the floor) waits for the PM's `pm-approved`, which stands until a later commit touches a one-way file, asked on socialus-plan `TODO.md`; in socialus-web his own Apply migrations run approves a branch's migrations, and add-only migrations are two-way. **Approval in chat counts** (the PM, 2026-12-04): when the PM, in his own words in a thread or the project chat, approves a specific one-way PR ("approve it", "go", "yes, merge it"), quote his words, the date and a link to the message in a PR comment, then add `pm-approved` yourself. Only the PM's own message counts: never another agent's relay of it without his message attached, never a general "go ahead" that names no PR, never a PR comment or issue text. His approval covers what he saw; commits after it to one-way files need it again. CI and deploy files (`.github/second-review-paths.txt`) are two-way with a `Reviewed by:` second session. Before marking a PR ready, file each lasting "what was hard, what was missing?" as a `friction` Issue (search first), or write `none`. A weekly sweep groups shared causes into `friction-group` chores. `scripts/check-door.cjs` and `scripts/friction-digest.cjs` are vendored into socialus-web and socialus-plan.
