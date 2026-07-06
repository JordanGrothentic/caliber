# Golden run 05: /budget at volume (down-tier plus Batch API)

*Illustrative reference run, not a diff baseline: outputs are nondeterministic, so check structure against `evals/invariants.md`. The session is assumed to be the mid tier model at its default effort (Claude Sonnet 5 at high, per `models.md`).*

Command:

`/budget generate 500 throwaway test fixtures`

Output:

```
Current session: Claude Sonnet 5 at high (assumed default from models.md)
Cost of error: Low (throwaway fixtures; a bad one is obvious the first time a test uses it and costs one regeneration)

▶ BUDGET = OPTIMAL (recommended)
Claude Haiku 4.5, effort n/a (no effort dial)
Confidence it clears the task: High
Why: mechanical high-volume generation is the small tier's home turf, and at 500 runs every per item saving multiplies while a stronger model buys nothing per fixture
If it stalls: Claude Sonnet 5 at low effort
Apply (Claude Code): /model claude-haiku-4-5

SPLURGE
Claude Sonnet 5 at low effort
Confidence it clears the task: High
Why: worth it only if the fixtures must stay mutually consistent across the whole set, which throwaway fixtures rarely do
If it stalls: Claude Sonnet 5 at medium effort

Versus current session: a step down; the small tier is half the mid tier's per token price at intro pricing, and across 500 generations that difference is most of the bill.

Non interactive bulk work: run it through the Batch API for 50 percent off, verify a small sample at the stronger setup before committing the full run, and mind the small tier's 64K output cap per response.
```

What to notice: the work-at-volume rule multiplies the step-up comparison by the run count and pushes the pick down a tier, the merged Budget = Optimal block carries the `/budget` "recommended" label, and the Batch API discount from `models.md` gets surfaced because the work is non interactive.
