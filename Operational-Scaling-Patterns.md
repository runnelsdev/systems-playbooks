# Operational Scaling Patterns

> Repeatable patterns for scaling operations across people, locations, and volume — without proportionally scaling overhead.

## The Scaling Problem

Early operations run on people who "just know how things work." That breaks at scale: knowledge doesn't transfer, quality drifts, and overhead grows faster than output.

## Pattern 1 — Single Source of Truth

Consolidate authoritative data into one system. Every other tool reads from it. Eliminates the "which number is right?" problem.

## Pattern 2 — Standardize the Common Path

Define the default workflow for the 80% case. Make it the path of least resistance. Handle exceptions as deliberate, documented detours.

## Pattern 3 — Make State Observable

If leadership can't see operational state without asking someone, the operation can't scale. Dashboards turn questions into glances.

## Pattern 4 — Decouple Knowledge from People

Document load-bearing processes so they survive turnover. Replace "ask Sarah" with "follow the runbook."

## Pattern 5 — Route, Don't Pile

As volume grows, route work to the right owner automatically instead of letting it pile in a shared queue. Routing preserves accountability.

## Pattern 6 — Tier by Risk

Apply automation and AI aggressively to low-risk work; keep human review on high-risk work. Scaling means knowing where *not* to automate.

## Applying the Patterns

1. Identify the constraint that breaks first as you grow.
2. Apply the pattern that addresses that constraint.
3. Re-measure; the constraint will move.
4. Repeat.

## Closing Thought

Scaling is not about doing more of everything — it's about removing the specific constraint that caps output, one pattern at a time.
