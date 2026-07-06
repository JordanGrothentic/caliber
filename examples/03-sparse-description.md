# Golden run 03: sparse description (honest missing-detail behavior)

*Illustrative reference run, not a diff baseline: outputs are nondeterministic, so check structure against `evals/invariants.md`. The session is assumed to be the mid tier model at its default effort (Claude Sonnet 5 at high, per `models.md`).*

Command:

`/caliber fix the bug`

Output:

```
Current session: Claude Sonnet 5 at high (assumed default from models.md)
Cost of error: Medium (not stated; unknown stakes get the stronger-side read, so this leans up rather than down)

▶ OPTIMAL (default for most tasks)
Claude Sonnet 5 at xhigh effort
Confidence it clears the task: Medium
Why: one notch above the default as the safer-side lean while the stakes are unknown; confidence is capped by the description, not the model
If it stalls: Claude Opus 4.8 at high effort
Apply (Claude Code): /model claude-sonnet-5 then /effort xhigh

BUDGET
Claude Sonnet 5 at high effort
Confidence it clears the task: Medium
Why: the cheapest setup worth sending blind; no cheaper option honestly reaches High on an unnamed bug, and naming the file or the failing test would raise this to High
If it stalls: Claude Sonnet 5 at xhigh effort

SPLURGE
Claude Opus 4.8 at high effort
Confidence it clears the task: Medium
Why: the right send if the bug turns out to live in production or to be subtle, which the description does not say
If it stalls: Claude Opus 4.8 at xhigh effort

Versus current session: a step up; one effort notch on the same model, a modest extra token spend for a better shot at locating an unspecified bug.

Two details would change this read: where the bug lives (a failing test in one file collapses everything onto the small tier) and whether it touches production (that moves the Budget to the top tier).
```

What to notice: no stakes are invented. The unknown cost of error is read on the stronger side and the output says so, confidence is capped at Medium everywhere including the Budget (the cheapest option still worth sending, with what would raise it), and the closing line names the one or two details that would change the recommendation.
