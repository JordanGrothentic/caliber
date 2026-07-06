# Invariants

The mechanically checkable per-output list. `golden-tasks.md` checks judgment; this
file checks form. Run any Caliber output against it, whatever the task: every box
must check or the output is a miss. `models.md` is the reference for every model
name, effort level, price, and context size below.

## Ordering and tiers

* [ ] Budget is at or below Optimal is at or below Splurge on model tier, always.
* [ ] Effort orders two options only when they share a model; a stronger model at a lower named effort still counts as the higher option.
* [ ] On the effort scale, no dial (the small tier) is the floor and max or ultracode is the ceiling.
* [ ] Converged adjacent tiers print one merged block, for example `BUDGET = OPTIMAL`, never two near identical blocks.

## Confidence

* [ ] Budget's confidence is High, or the output shows the cheapest option still worth sending, prints its honest confidence, and names what would raise it.
* [ ] Confidence reads as a judged probability, never as a guarantee.

## Catalog fidelity

* [ ] Every model name matches a row in `models.md`.
* [ ] Every recommended effort level is one the named model supports per `models.md`: no xhigh where unsupported, and no effort at all on a no dial model, rendered exactly as `<Model name>, effort n/a (no effort dial)`.
* [ ] Any price or cost multiple cited matches `models.md` at output time.
* [ ] No option names a model whose context window in `models.md` is smaller than the stated task size.
* [ ] No total task dollar estimate anywhere; the optional cost line is a per token multiple only.

## Required lines (three-option outputs)

* [ ] Cost of error is a single value, Low or Medium or High, never a range.
* [ ] Every "If it stalls" line names a concrete next step: a model and effort, or at the ceiling a process step plus a plain statement that no stronger setup exists.
* [ ] The apply line appears exactly once, after the marked tier's block, formed as `/model <API name from models.md> then /effort <level>`; the `/effort` half drops for a no dial pick; a max or ultracode pick carries the session only note.
* [ ] On surfaces without `/model` and `/effort` (claude.ai), the apply line is absent, the output leads with the model pick, and the effort half of each option is marked as applying in Claude Code or the API.
* [ ] The current session line is present at the top, stating the model and either the known session effort or the assumed default, marked as assumed.
* [ ] The closing line states the delta from the current session: a step down, a match, or a step up, with roughly what the step saves or buys.

## Safety rails

* [ ] Any frontier recommendation names the price (about twice the top tier), the data retention requirement, the safety classifier caveat, and tells the user to confirm their account and provider expose it.
* [ ] Any max or ultracode recommendation flags the token cost and session only nature; neither appears as a routine Splurge.

## Ladder outputs (/which-model and /which-effort)

* [ ] The ladder shows three rungs; a missing rung at the end of the scale prints as a stated boundary, and a context vetoed rung keeps its row with its confidence clause replaced by the veto, formed as `<Model name>: vetoed, <reason>`, never an invented model.
* [ ] The cost of error read leads the ladder.
* [ ] `/which-model` names one default effort at the top, never per row; a no dial rung renders as `<Model name>, effort n/a (no effort dial)` and is exempt from that header. `/which-effort` names the model used and how it was chosen, and ladders on the cheapest dialed model when the chosen one has no effort dial.

## Style

* [ ] No em dashes, no en dashes, and no standalone hyphens as punctuation anywhere; hyphenated compound words are fine.
