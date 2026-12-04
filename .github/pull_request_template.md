<!-- The `door` check reads the Door, Cleanup and Friction lines. Rulings and practices go
     through the knowledge store's propose step, not a PR. -->

## Intent
<!-- What this PR does and why, in one or two plain sentences. -->

Door: two-way | one-way
<!-- Keep one. two-way: a revert puts it back; merge it yourself once lint is green.
     one-way: hard to undo (the checks that gate merges, what the reviewer checks, the safety runbook). Never merge it
     yourself: it waits for the PM's `pm-approved` label, added after your last commit.
     Paths in .github/one-way-paths.txt are one-way whatever this line says. -->

Cleanup: none | done | #issue

## System changes
<!-- What this changes in how agents work: a check, a script, a skill, an instruction.
     One to three bullets. "None" is fine. -->

## Verification
<!-- What you ran (bash scripts/lint.sh, a generator) and what it showed. -->

Friction: none | #issue
<!-- What was hard, what was missing? File each lasting one as a friction issue (search open
     `friction` issues first and comment on a match) and list them here, or write none. -->
