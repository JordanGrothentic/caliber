# Golden run 04: /which-effort (the narrow effort ladder)

*Illustrative reference run, not a diff baseline: outputs are nondeterministic, so check structure against `evals/invariants.md`. The session is assumed to be the mid tier model at its default effort (Claude Sonnet 5 at high, per `models.md`), which is why the session model anchors the ladder.*

Command:

`/which-effort polish error messages in the CLI`

Output:

```
Cost of error: Low (user facing strings, easy to review and trivially reverted)
Model for all rows: Claude Sonnet 5 (the session's current model; none named in the task)

low: confidence Medium, fine for pure wording swaps but may miss messages that need their surrounding context read
▶ medium: confidence High, enough reasoning to keep tone consistent and match each message to its failure case
high: confidence High, the model default, but it buys little over medium on copy edits like this

If the recommended rung stalls: high, then xhigh only if the messages turn out to encode real control flow decisions
```

What to notice: the ladder template, not the three-tier spread. The model is stated once at the top per the precedence rule (no model named in the task text, so the session's current model is used and named as such), every rung is a level Claude Sonnet 5 actually supports per `models.md`, and the recommendation sits below the model's default because the work is genuinely simple.
