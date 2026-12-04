<!-- The `door` check reads the Door, Cleanup, Friction and Reviewed by lines. Rulings and practices go
     through the knowledge store's propose step, not a PR. -->

## Intent
<!-- What this PR does and why, in one or two plain sentences. -->

Door: two-way | one-way
<!-- Keep one. two-way: a revert puts it back; merge it yourself once lint is green.
     one-way: hard to undo (secrets, the door check itself, anything else you can't take back).
     Never merge it yourself: it waits for the PM's `pm-approved`, which stands until a later
     commit touches a one-way file. Paths in .github/one-way-paths.txt are one-way whatever
     this line says. -->

Cleanup: none | done | #issue

## System changes
<!-- What this changes in how agents work: a check, a script, a skill, an instruction.
     One to three bullets. "None" is fine. -->

## Verification
<!-- What you ran (bash scripts/lint.sh, a generator) and what it showed. -->

Reviewed by: none: why
<!-- CI files (.github/workflows, scripts/lint.sh) are two-way but need a second session that did
     not write the change: name it here. Otherwise "none: why". -->

Friction: none | #issue
<!-- What was hard, what was missing? File each lasting one as a friction issue (search open
     `friction` issues first and comment on a match) and list them here, or write none. -->
