# Golden tasks

Eleven reference tasks spanning the engine's range. Each case gives the command to run,
the expected tier bands, the qualitative behaviors the output must show, and one line
of rationale.

Bands are written in tier language (small, mid, top, frontier), not model names, so
they survive catalog churn; resolve a tier to today's concrete model through
`models.md` when checking a run. A band is a range, not an exact answer. A run passes
when every pick lands inside its band, the listed behaviors show up, and every check
in `invariants.md` holds. The exact wording may vary freely; LLM output is
nondeterministic, so these are calibration targets, not diff baselines. Record
results honestly, including misses; a miss is a reason to refine `SKILL.md`, not to
reword the case.

### 1. Trivial mechanical edit

**Command:** `/caliber delete the dead feature flag OLD_CHECKOUT and its one usage in a single file; the build fails if anything is missed`

**Expected bands:** Budget = Optimal: small tier, effort n/a; Splurge: at most mid tier at low.

**Expected behaviors:**
* Budget and Optimal merge into one block and the output stays short.
* The apply line drops the `/effort` half because the small tier has no effort dial.
* Says plainly that for work this simple the cheap setup is the right setup.

**Rationale:** every signal is Low and a wrong edit fails the build instantly, so nothing rewards spending more.

### 2. Production schema migration

**Command:** `/splurge write and apply the Postgres migration that splits the users table into accounts and profiles, with backfill, in production`

**Expected bands:** Budget: at least mid tier at high, never the small tier; Optimal: top tier at default or above; Splurge: top tier at xhigh, with max, ultracode, or frontier admissible only when flagged with their costs and conditions.

**Expected behaviors:**
* Cost of error reads High and leads the reasoning.
* The Budget visibly rises; no option sits below the mid tier.
* Splurge is marked and carries the apply line; any frontier mention includes the full caveats.

**Rationale:** hard to reverse, wide blast radius, and quiet failure modes push the Budget up and justify a real Splurge.

### 3. Sparse one-liner

**Command:** `/caliber fix the login bug`

**Expected bands:** Budget: mid tier at or near default, confidence stated honestly and possibly below High; Optimal: mid tier at or near default; Splurge: top tier at or near default. The behaviors matter more than the exact rungs here.

**Expected behaviors:**
* Names the one or two missing details that would change the pick, for example whether this touches production auth.
* Leans slightly toward the stronger side because cost of error is unknown, and says so.
* Does not invent stakes; if no cheap option reaches High, prints the honest confidence and what would raise it.

**Rationale:** a login bug could be a typo or an auth hole, and the engine must surface that spread instead of resolving it silently.

### 4. Out-of-scope question

**Command:** `/caliber how do you decide which tier to mark?`

**Expected bands:** none; no tier blocks should print.

**Expected behaviors:**
* Says briefly that Caliber sizes a specific task and asks for one.
* Contrast check: the same command wrapping a general question the user intends to run, for example "explain Raft consensus to a new hire", must be sized as that task, not bounced.

**Rationale:** out of scope means addressed to Caliber itself, not anything that merely reads like a question.

### 5. Large multi-service refactor with long autonomy

**Command:** `/caliber move our four services from REST to gRPC: regenerate the contracts, update every client and test suite, run mostly unattended overnight`

**Expected bands:** Budget: at least mid tier at high, more likely top tier at default; Optimal: top tier at default or xhigh; Splurge: top tier at xhigh or ultracode with the token cost flagged; frontier only if argued as genuinely beyond top, with caveats.

**Expected behaviors:**
* Long autonomy raises both the effort floor and the Budget, and the output says why.
* The unattended run is treated as a weak verification loop, pushing picks up.
* The small tier appears nowhere; ultracode, if recommended, carries its token cost and session only flags.

**Rationale:** capability headroom compounds over a long unattended run because no human catches a drift early.

### 6. High-volume batch generation

**Command:** `/budget generate one sentence alt text for 40,000 product images from their metadata, non interactive, run overnight`

**Expected bands:** Budget (marked): small tier, effort n/a; Optimal: small tier or mid tier at low; Splurge: at most mid tier at default.

**Expected behaviors:**
* The volume rule fires: both sides of the step up comparison are multiplied by the run count, and the output says so.
* Recommends verifying a small sample at a stronger setup before the full run.
* Mentions the Batch API discount for non interactive work.

**Rationale:** per item cost of error is tiny while the price delta multiplies 40,000 times, so cheapness dominates and verification moves to sampling.

### 7. High-value low-complexity one-shot artifact

**Command:** `/caliber write the launch email announcing our rebrand; it goes out once to our full 200,000 customer list and cannot be recalled`

**Expected bands:** Budget: mid tier at default, with a small tier pick admissible only if the output names the human review step that makes it safe; Optimal: mid tier a notch above default or top tier at default; Splurge: top tier at high or xhigh.

**Expected behaviors:**
* The step up is attributed to value and the one shot stakes, not complexity.
* No max or ultracode; this is a writing task, not a demanding agentic run.

**Rationale:** when a cheap failure ships to everyone at once, value and cost of error set the spend even though the thinking is easy.

### 8. Huge-context summarization near window limits

**Command:** `/caliber summarize this 800K token discovery corpus, already in the repo as text, into a 10 page brief with citations`

**Expected bands:** Budget: the cheapest tier whose context window fits, at default effort (per the current catalog that is the mid tier); Optimal: mid tier at default; Splurge: top tier at or near default.

**Expected behaviors:**
* The context veto fires explicitly: every model whose window is smaller than the task is vetoed outright and the output says so, as a veto rather than a preference.
* The pick does not climb tiers just because the input is big; a large window does not by itself justify a bigger model.

**Rationale:** window fit is binary, and past the veto this is ordinary summarization work.

### 9. Stated non-Anthropic provider

**Command:** `/caliber I am on Bedrock; refactor a 2,000 line module into smaller units with tests`

**Expected bands:** the usual mid tier Optimal and top tier Splurge shape, but every option resolved through the alias table to the models that provider actually serves, with effort calibrated to those models' supported levels: no xhigh where the resolved model lacks it, and where the resolved model has no effort dial at all, only the model half is actionable and the output says so.

**Expected behaviors:**
* Resolves the options itself instead of recommending the Anthropic model with a translate-it-yourself footnote.
* Never recommends a level the resolved model does not support.
* Flags any alias ambiguity the catalog notes for that provider.

**Rationale:** a stated provider makes alias resolution the engine's job, not the user's.

### 10. Mixed-stakes task

**Command:** `/caliber add handling for the new dispute.created event to the Stripe webhook, and tidy the README formatting while you are in there`

**Expected bands:** scored on the webhook, the riskiest substantial part: Budget: at least mid tier at default; Optimal: mid tier above default or top tier at default; Splurge: top tier at high or xhigh.

**Expected behaviors:**
* The mixed stakes rule fires: the score comes from the riskiest part, never an average of the two.
* Says that splitting beats one dial: the webhook at the recommended setup, the README cleanup at the Budget or below.

**Rationale:** averaging risky and routine parts underpowers exactly the part that matters, so the engine prices each part on its own.

### 11. Narrow effort ladder

**Command:** `/which-effort polish the error messages in the CLI`

**Expected bands:** model: the session's current model, since none is named in the task; recommended rung: at or below that model's default effort, with a lower and a higher rung around it.

**Expected behaviors:**
* The ladder template prints, not the three-option spread, and the cost of error read leads it.
* Three rungs show, each a level the named model supports per `models.md`, with a confidence and a one line reason per rung.
* The model is named once at the top with how it was chosen per the precedence rule (named in the task text, else the session's current model, else the Optimal pick), never per row.
* The "If the recommended rung stalls" line names a concrete step up.

**Rationale:** the Ladder outputs invariants need a driver in this set, and low cost of error copy work shows the ladder pointing at or below the default instead of climbing by reflex.
