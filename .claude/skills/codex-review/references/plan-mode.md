# Plan mode

Review a plan *before* any code exists, when changing course is still cheap.

```bash
printf '%s' "$INTENT" | ~/.claude/skills/codex-review/scripts/codex-review.sh \
  --mode plan --plan docs/superpowers/plans/thing.md
```

Plan mode needs no base branch, no diff, and tolerates a dirty tree.

## Inline plans must be written to a file first

If the plan lives in the conversation rather than on disk, write it to a scratch
file and pass that. This is deliberate, not friction:

- findings get real `file:line` anchors, so the existing schema works unchanged;
- you have a stable artifact to diff on round 2, so you can verify the plan
  actually changed.

## Intent vs plan

The same separation as diff mode. The intent is *what the work must achieve*;
the plan is *the candidate how*, under review. The bias rule is unchanged — the
plan is the artifact being judged, so never annotate it, defend it, or mark
parts of it as settled.

## Edit authority depends on provenance

- **Agent-drafted, not yet shown to the user** → revise freely, then present the
  revised plan together with the findings that drove each change.
- **User-approved** → present the triage table and change **nothing** without
  approval. Silently rewriting an approved plan to match codex's preferences
  launders an external model's design opinions into a plan the user signed off
  on, and they would never see it happened.

`kind: alternative` findings are design opinions by definition. In plan mode
they are almost always `needs-your-call`.

## Cap: 20 rounds

Head each round's table `Round N/20`.

**Read non-convergence correctly — it means two different things.** If findings
*recur* after you fixed them, or each round re-litigates the same design choice,
the plan is wrong at the root: stop and have a conversation about the approach,
not another round. That is the failure this cap used to guard against, and three
rounds is plenty to detect it.

But a detailed plan that keeps yielding **novel, verifiable defects** in distinct
areas is not failing to converge — it is deep enough to be reviewed like code,
and stopping early leaves known-findable bugs in a document people will build
from. Keep going while each round produces new confirmed defects and the fix rate
stays high.

**Stop before the cap when:** a finding recurs after a fix (escalate — either the
fix failed or codex is wrong, and both need a human); rounds start returning only
`alternative` opinions and lows; or the same design decision comes back a third
time. Report rounds run and why you stopped, always.

## What to look for beyond codex's findings

Codex reviews the plan it is given. It cannot know what the plan omits relative
to the wider system, so check yourself:

- steps that assume state no earlier step establishes;
- acceptance criteria in the intent that no step delivers;
- migration, backfill, or rollback needs the plan never mentions;
- sibling code paths that need the same change.
