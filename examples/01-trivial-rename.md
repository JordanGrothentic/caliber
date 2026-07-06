# Golden run 01: trivial rename (tiers collapse)

*Illustrative reference run, not a diff baseline: outputs are nondeterministic, so check structure against `evals/invariants.md`. The session is assumed to be the mid tier model at its default effort (Claude Sonnet 5 at high, per `models.md`).*

Command:

`/caliber rename getUser to fetchUser in one file, 3 call sites, TypeScript compiler catches anything wrong`

Output:

```
Current session: Claude Sonnet 5 at high (assumed default from models.md)
Cost of error: Low (a broken rename fails TypeScript compilation instantly)

▶ BUDGET = OPTIMAL (default for most tasks)
Claude Haiku 4.5, effort n/a (no effort dial)
Confidence it clears the task: High
Why: a mechanical three-call-site rename with an instant compile check rewards nothing above the small tier
If it stalls: Claude Sonnet 5 at low effort
Apply (Claude Code): /model claude-haiku-4-5

SPLURGE
Claude Sonnet 5 at low effort
Confidence it clears the task: High
Why: only worth it if the rename hides ambiguity the compiler cannot see, which is unlikely here
If it stalls: Claude Sonnet 5 at high effort

Versus current session: a step down; the small tier runs this at half the mid tier's per token price at intro pricing and loses nothing on work this mechanical.

For work this simple, do not spend attention on the dial; the cheap setup is the right setup.
```

What to notice: Budget and Optimal converge and merge into one block, the whole output stays short, and the apply line drops its `/effort` half because the small tier has no effort dial.
