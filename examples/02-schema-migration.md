# Golden run 02: production schema migration (Budget rises)

*Illustrative reference run, not a diff baseline: outputs are nondeterministic, so check structure against `evals/invariants.md`. The session is assumed to be the mid tier model at its default effort (Claude Sonnet 5 at high, per `models.md`).*

Command:

`/caliber write the Postgres migration to split users.name into first_name and last_name in production, with backfill`

Output:

```
Current session: Claude Sonnet 5 at high (assumed default from models.md)
Cost of error: High (a production data rewrite that is hard to reverse, and a bad name split can ship quietly and compound)

▶ OPTIMAL (default for most tasks)
Claude Opus 4.8 at high effort
Confidence it clears the task: High
Why: a quiet wrong split compounds before anyone notices, so the top tier's accuracy is worth the delta on a change you cannot cheaply undo
If it stalls: Claude Opus 4.8 at xhigh effort
Apply (Claude Code): /model claude-opus-4-8 then /effort high

BUDGET
Claude Sonnet 5 at xhigh effort
Confidence it clears the task: High
Why: high cost of error raises the Budget above the mid tier default; viable if you rehearse the backfill on a copy before running it
If it stalls: Claude Opus 4.8 at high effort

SPLURGE
Claude Opus 4.8 at xhigh effort
Confidence it clears the task: High
Why: the deepest persistent reasoning for the null, multi-word, and single-token name edge cases in the backfill
If it stalls: Claude Opus 4.8 at max effort (token heavy, session only; test it first)

Versus current session: a step up; about 2.5x the per token price of the mid tier at intro pricing, buying top tier accuracy on a migration that is expensive to reverse.

Rehearse the migration and backfill on a copy of production first; that verification loop is what lets the Budget sit a tier below the marked pick with honest confidence.
```

What to notice: High cost of error raises the Budget above the mid tier's default effort and moves Optimal onto the top tier. Budget carries a higher named effort than Optimal, which is valid: effort only orders options that share a model, and a stronger model at a lower named effort still counts as the higher option.
