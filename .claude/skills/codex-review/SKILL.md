---
name: codex-review
description: Use when handing work to codex for an independent, bias-free review — a completed feature diff before pushing/opening a PR, a plan before implementing it, or a sanity check on code fixes. Codex advises and suggests alternatives; Claude triages, verifies, and acts.
---

# codex-review

Hand work to **codex** for an independent review, then triage what comes back.
Codex judges the work against the *intent* of the task — never against how it
was implemented.

**Codex advises. Claude triages, verifies, and acts.** A codex finding is never
applied because codex said so; it is applied because you verified it against the
real code and agreed.

## Three invocations

| Invocation | Reviews | After findings |
|---|---|---|
| **fix** (default) | branch diff | edit code, re-run, loop (cap 20 rounds) |
| **plan** | a plan file | revise the plan, re-run, loop (cap 20 rounds) — see `references/plan-mode.md` |
| **advise** | branch diff | report findings only, **never edit**, no loop |

`fix` and `advise` send codex an identical prompt; they differ only in what you
do afterwards. `advise` is what `/pr-review` uses — you are reviewing someone
else's work, so you report, you do not fix.

## The one rule that makes this work: no technical bias

The intent you write describes **only**:

- the task goal,
- requirements,
- acceptance criteria,
- hard constraints.

It MUST NOT:

- describe how the change was implemented,
- point codex at specific files/lines as correct,
- justify or defend any design choice.

Anchoring codex to the implementation defeats the purpose — it would validate
your choices instead of judging them. Frame everything as *what the work must
achieve*, and let the script tell codex to treat the artifact as unverified.

State repo-specific facts as **constraints** to prevent false positives (e.g.
nextest is process-per-test; no-panic and no-unchecked-arithmetic rules; codecs
are generated). These belong in the runtime intent you write — **never** in this
skill file.

## Workflow

Create a TodoWrite item per step.

### 1. Preconditions

The script checks git, codex, codex login, and jq, and fails loud. Do not work
around a failure.

### 2. Write the unbiased intent

Gather intent in priority order: the superpowers spec/plan for this feature
(`docs/superpowers/specs/*`, `docs/superpowers/plans/*`), otherwise the task as
stated in this conversation.

All four sections are **required and must be non-empty** — the script rejects
the intent otherwise:

```
## Task goal
[one or two sentences]

## Requirements
- [requirement]

## Acceptance criteria
- [observable criterion]

## Constraints
- [hard constraint: performance, security, API compatibility, repo rules]
```

Do NOT add a reviewer preamble, the diff, or "report findings" instructions —
the script supplies those.

### 3. Run codex

**Always run in the background.** The Bash tool caps at 600s; a review may take
up to 1200s, so a foreground call cannot complete.

```bash
printf '%s' "$INTENT" | ~/.claude/skills/codex-review/scripts/codex-review.sh \
  --base main --dismissed "$DISMISSED_FILE"
```

The script assembles the delta from the merge-base of `--base` through the
**working tree** (committed + uncommitted + untracked), excluding lockfiles and
generated/vendored paths, and always secret-looking files (`.env*`, keys,
credentials) — which it discloses to codex and on stderr by name so nothing is
silently omitted. Binary files, nested repositories and included untracked files
are listed too. It prints the findings JSON path on stdout
(`schemas/findings.schema.json`); codex's event stream goes to a log file, not
your context.

The script always uses the newest Astra model in codex's catalog, resolved on
each run and printed to stderr as `codex model: …`. It fails if none is listed.

Options: `--mode plan --plan <path>`, `--timeout <s>` (default 600, max 1200),
`--max-diff-bytes <n>` (default 512000), `--no-exclude`, `--log <path>`.

**While the review is in flight: read, never write.** The script hard-fails if
the tree changes mid-review, because findings would reference a diff that no
longer exists. Use the wait to read the diff yourself so your triage is
independent.

### 4. Triage each finding

Use `superpowers:receiving-code-review` discipline: technical rigour, not
performative agreement, and not blind implementation. **Verify every finding
against the real code before it can appear in your table** — read the
macro/helper/callee it implicates.

`kind` tells you how to triage:

- `defect` — verify against the code; if real, fix it.
- `risk` — decide whether the hazard can actually fire here.
- `alternative` — a design opinion. Never apply silently; this is usually a
  `needs-your-call`.
- `question` — the intent was unclear. Answer it, or escalate.

Weight `confidence` when deciding how hard to verify, never as a reason to skip
verification.

If the script printed *"Findings citing files outside the reviewed set"*, those
ids need explicit verification — but do **not** drop them. A finding about an
untouched sibling file is often the most valuable one in the batch.

Present a per-round table headed **`Round N/20`**, with: id, kind, severity,
confidence, title, `file:line`, classification, one-line note. Classifications:

- **agree → fix**
- **dispute → surface** (capture your reasoning)
- **needs-your-call** (a judgment or product decision)

### 5. Apply fixes, stop to confirm

- Implement the **agree** findings (TDD where applicable).
- For any **dispute** or **needs-your-call**, **stop and confirm with the user**
  before continuing. Never silently skip and never silently comply.

### 6. Loop

Append every dismissed or disputed finding to the dismissed file as
`<id>: <title>` — **ids and titles only, never your reasoning**, so codex is
deduplicated without being handed your defence of your own code. Pass it as
`--dismissed` on the next round.

Stop when any of these holds:

- codex returns an empty findings array;
- no remaining finding is `medium` or above (report the lows/nits in the final
  summary rather than burning another round);
- **20 rounds**, both modes — the header count is yours to maintain;
- **a finding recurs after you fixed it** → stop and escalate. Recurrence means
  either the fix did not work or codex is wrong, and both need a human.

### 7. Final report

Rounds run, findings fixed, findings disputed/dismissed with reasons, and
anything left below the severity floor. Pushing and opening the PR stay manual.

## When codex fails

Exit codes: `2` usage · `3` precondition · `4` timeout · `5` codex failure ·
`6` bad/no output.

Report the failure class and the log tail, then **stop and ask**: retry, proceed
explicitly unreviewed, or abort. Never auto-retry — it hides the failure and
costs another 10–20 minutes. **Never state the work was reviewed when the review
did not complete.**

## Embedding in an implementation agent

Auto-invoke at exactly two checkpoints, never per-edit:

1. **A plan is about to be implemented** → `plan` mode, before any code exists,
   while changing course is still cheap.
2. **Implementation is complete and tests pass** → `fix` mode, before handing
   back.

Skip a round only when *every* changed file is non-executable (markdown, docs,
lockfiles, generated output) — and **say so** ("codex review skipped: docs-only
change, 3 files"). A silent skip makes "reviewed" a lie. Do not gate on diff
size: a small diff reviews in a minute or two anyway, and line count is a poor
proxy for risk.

## Trust assumption

The diff is embedded in codex's prompt as untrusted data behind per-run random
delimiters. Codex runs in a read-only sandbox from an empty directory, so the
reviewed repo's `AGENTS.md`, `.codex/` config and skills are never loaded, and
`.gitattributes` and `.gitmodules` cannot hide content. The sandbox also denies
reads of secret-looking files inside the repo. A malicious diff cannot modify
your repo, but it could still try to skew the review, secrets hardcoded in
ordinary source are still sent, and codex can read files outside the repo. Do
not treat this as a sandbox for hostile third-party PRs.

## What this skill does NOT do

- It does not push or open a PR.
- It does not persist findings across sessions (the dismissed file is
  per-review scratch).
- It does not enforce the round cap — that count is maintained by you, in the
  `Round N/20` header.
- It does not auto-trigger outside the two checkpoints above.

## Tests

`bash tests/test_codex_review.sh` — dependency-free, uses a codex stub.
