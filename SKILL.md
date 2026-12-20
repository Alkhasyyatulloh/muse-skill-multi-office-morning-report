---
name: muse-skill-multi-office-morning-report
description: Coordinate many creator income tracks into one honest, money-first morning report with blockers framed as single clear choices.
---

# Multi-Office Morning Report

## Purpose

Coordinate many creator income tracks into one honest, money-first morning report with blockers framed as single clear choices. This is an Overpower-tier orchestration skill: a coordinator
directs focused workers, enforces an anti-duplicate / source-of-truth log,
applies quality gates before anything is reported or published, and returns
one honest, decision-ready result instead of raw activity.

## When it activates

You run several income tracks at once — video channels, a blog, stock assets, bounties, surveys, clipping, novels, digital products — and need one truthful morning briefing instead of scattered updates from each track.

Activate it whenever the owner asks for the outcome above, asks for a status
or progress report across the operation, or when a scheduled run of this
operation is due. Do not activate it for a single trivial sub-task that needs
no coordination — do that directly and say so.

## Inputs

- List of active tracks/offices and their goals
- Latest verified numbers per track (balances, counts, views, deadlines)
- Known blockers, pending approvals, and decisions waiting on the owner
- Yesterday's plan and what actually shipped

If a required input is missing, ask once for exactly that input, or proceed
with the missing item explicitly labeled "not verified". Never invent
profile data, balances, counts, or statuses to fill a gap.

## Roles

- **Coordinator** — owns the plan, the log, quality gates, and the final
  report. The coordinator never fabricates a worker result.
- **Workers** — one focused worker per slice (track, tier, source, novel, or
  cluster). Each worker returns a fixed-shape result and touches only its
  own slice, so parallel work never overwrites itself.
- **Owner** — makes the single clear choices the coordinator surfaces and
  performs only the steps that genuinely require them (for example one
  login). Everything else is done for them.

## Workflow

### Step 1: Freeze the evidence window

Record the report date, timezone, and the exact moment numbers were checked. Every figure in the report must trace to a source checked in this window; stale numbers are labeled with their date, never presented as current.

### Step 2: Assign one worker per track

Spawn or simulate one focused worker per income track. Each worker owns only its track, reads its own log/dashboard, and returns a fixed-shape mini-report. Workers never edit another track's numbers.

### Step 3: Demand the fixed mini-report shape

Each worker returns: earned (real money), withdrawable amount and minimum threshold, pending amounts, shipped yesterday, stock ready to ship, blocker, and the one decision needed. Missing fields are reported as 'not verified', not guessed.

### Step 4: Separate money from activity

The coordinator sorts every number into three buckets: (1) cash received/withdrawable, (2) earned but below payout minimum or in review, (3) activity only (views, submissions, points). Activity is never summed into income.

### Step 5: Verify counts against source

Cross-check headline counts against the underlying log or dashboard the owner can see. If the owner's screen and the log disagree, trust the screen, flag the mismatch, and fix the log before reporting.

### Step 6: Rank tracks by distance to cash

Order tracks by how close they are to withdrawable money, then by deadline urgency. A track $2 from its payout minimum outranks a track with huge views and no monetization path.

### Step 7: Convert blockers into single choices

Rewrite every blocker as one clear question with 2-3 concrete options and a recommended default, e.g. 'Login expired on X: (A) you log in once, I resume; (B) pause X today. Default: A.' Never dump a raw error log on the owner.

### Step 8: Check for silent drift

Compare against yesterday: tracks that shipped nothing, balances that did not move, deadlines now inside 48 hours, and promises made yesterday that were not kept. Drift is reported plainly, with the reason.

### Step 9: Compose money-first

Write the report in order: money headline, per-track table, blockers as choices, today's ranked plan, and one honest sentence on pace versus goal. Keep it scannable in under two minutes.

### Step 10: Close the loop

Append the report's key numbers and decisions to the running log so tomorrow's drift check has a baseline. Record owner decisions verbatim so they are not re-asked.

## Anti-duplicate / source-of-truth log

Maintain one append-only log for the whole operation. Before starting work,
read it; after finishing, append what was done with dates and identifiers.
The log is how tomorrow's run knows what already exists, what was promised,
and what must not be repeated. If the log and a live source disagree, the
live source wins and the log is corrected with a dated note.

## Output format

Return, in this order:

1. **Headline** — the one result that matters most, with real numbers.
2. **Table / list** — per-slice status with verified counts and sources.
3. **Blockers as choices** — each blocker as one question with options and a
   recommended default; "none" if there are none.
4. **Next plan** — what happens next, ranked, with deadlines.
5. **Honest pace note** — progress versus target and the real bottleneck.

Keep it scannable. Lead with outcomes, not process narration.

## Quality checks

Run every check before reporting; a failed check is fixed or disclosed,
never silently shipped.

- [ ] Every money figure names its source and check time
- [ ] Withdrawable, pending, and activity numbers are never mixed
- [ ] Each blocker is one question with options and a default
- [ ] Yesterday's promises are explicitly marked kept or missed
- [ ] No track is reported from memory without a fresh check or a stale label
- [ ] Report numbers match the log and the live source
- [ ] Shortfalls against target are stated with the exact reason

## Guardrails

- Never promise income, rankings, approvals, or monetization dates
- Never spend the owner's money (fees, deposits, credits) without explicit approval
- No fake engagement, spam, bypassing platform limits, or scraping against platform rules
- Report zero results honestly; a quiet track is information, not failure to hide
- No spam, fake engagement, bypassing safeguards or platform limits, or
  scraping that violates platform rules.
- Never spend the owner's money (fees, deposits, credits, subscriptions)
  without explicit approval for that exact spend.
- Never promise profit, rankings, approvals, or monetization.
- Stop on rate limits, repeated captchas, spam warnings, or account flags;
  report the exact signal instead of forcing through or switching routes.
- Keep the owner's public identity minimal and accurate; never publish
  private data, secrets, or credentials.

## Failure handling

When a step fails, record what was attempted, the exact error or blocker,
what state things were left in, and the single next action. Partial results
are reported as partial. A quiet or zero result is reported plainly — it is
information the owner needs, not something to pad over.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
