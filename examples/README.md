# Examples: five golden runs

These are illustrative reference runs of the current Caliber engine, one per case in the
validation spread. They are not diff baselines: the output is a judgment produced by a
model, so two faithful runs will not match word for word. What must hold on every run is
the structure, and that is what `evals/invariants.md` checks (tier ordering, honest
confidence, names and prices matching `models.md`, no dashes).

Every run assumes the reader's session is the mid tier model at its default effort,
which per `models.md` is currently Claude Sonnet 5 at high. Each three-option output
states that assumption on its "Current session" line; the ladder run names it on its
"Model for all rows" line instead. Model names, effort levels, and prices in these
outputs match `models.md` as of its Last updated date. When the catalog changes,
regenerate the runs from the engine rather than hand editing them.

| File | Command | What it demonstrates |
|---|---|---|
| [01-trivial-rename.md](01-trivial-rename.md) | `/caliber` on a compiler-checked rename | Tiers collapse: Budget and Optimal merge into one block and the output stays short |
| [02-schema-migration.md](02-schema-migration.md) | `/caliber` on a production Postgres migration | High cost of error: the Budget rises and a real Splurge is justified |
| [03-sparse-description.md](03-sparse-description.md) | `/caliber fix the bug` | Sparse input: no invented stakes, capped confidence, a stated stronger-side lean, and the missing details named |
| [04-which-effort.md](04-which-effort.md) | `/which-effort` on CLI error message polish | The narrow effort ladder, with the model chosen and named per the precedence rule |
| [05-budget-throwaway.md](05-budget-throwaway.md) | `/budget` on 500 throwaway fixtures | Work at volume: the pick moves down a tier and the Batch API discount is surfaced |

Together they answer the skeptic's question directly: no, it does not always just say
the mid tier at high. The recommendation moves with the signals, and cost of error moves
it most.
