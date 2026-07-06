# models.md: Claude model and effort catalog

**Last updated: 2026-07-06**

This is the only file you edit when a model ships, an effort level changes, or a
price moves. The engine in `SKILL.md` and the command files reason in capability
tiers and read every concrete model name, effort level, price, and context size
from this file. They never hardcode a model name. After editing, bump the date
above and follow the "Keeping it current" section in the repo README.

Sources to verify against (official Claude docs):
* Models overview: platform.claude.com/docs/en/about-claude/models/overview
* Pricing: platform.claude.com/docs/en/about-claude/pricing
* Claude Code model configuration: code.claude.com/docs/en/model-config
* Effort: platform.claude.com/docs/en/build-with-claude/effort

---

## Capability tiers (stable; the engine reasons in these)

The engine decides a tier first, then resolves the tier to whatever concrete
model currently fills it, using the tables below.

* **small**: fastest and cheapest, near frontier quality on simple work. No effort dial.
* **mid**: the workhorse. Strong agentic, coding, and knowledge work at moderate cost. The everyday default for most production work.
* **top**: highest accuracy and deepest reasoning for the hardest, highest stakes, longest horizon work.
* **frontier**: above top. The most capable widely released model, for work that is genuinely beyond top. Generally available but the priciest tier, about twice the price of top, so reserve it for the highest stakes, hardest, or longest horizon work where top still falls short. It carries conditions (data retention, safety classifiers, provider coverage); see the table and Special cases.
* **frontier (restricted)**: the same frontier capability delivered through a limited release channel. Treat as unavailable unless your account explicitly exposes it.

---

## Current models (Anthropic Claude API and Claude Code, July 2026)

| Tier | Model | API name | Effort levels | Default effort | Price in / out per Mtok | Context | Max output | Capability note |
|---|---|---|---|---|---|---|---|---|
| small | Claude Haiku 4.5 | `claude-haiku-4-5` | none (no effort dial) | n/a | $1 / $5 | 200K | 64K | Fastest model, near frontier on simple work. Has extended thinking but no adaptive reasoning. Best for high volume, mechanical, latency sensitive tasks. Mind the 64K output cap when a single response must be large. |
| mid | Claude Sonnet 5 | `claude-sonnet-5` | low, medium, high, xhigh, max | high | $2 / $10 intro through 2026-08-31, then $3 / $15 | 1M (native) | 128K | Best balance of speed and intelligence and the most agentic Sonnet. Close to Opus on many tasks at much lower cost. Default model on Free and Pro. |
| top | Claude Opus 4.8 | `claude-opus-4-8` | low, medium, high, xhigh, max | high | $5 / $25 | 1M | 128K | Most capable Opus tier model. Highest accuracy, deepest reasoning, long horizon agentic and high autonomy work. |
| frontier | Claude Fable 5 | `claude-fable-5` | low, medium, high, xhigh, max | high | $10 / $50 | 1M | 128K | Most capable widely released model, above Opus 4.8. Sustains long autonomous sessions, investigates before acting, and self verifies more than smaller models. Thinking is always on. About twice Opus 4.8 price, so reserve it for work genuinely beyond Opus. Needs data retention enabled, so it is unavailable to zero data retention orgs. Safety classifiers can refuse flagged cyber or bio work (rerouted to Opus 4.8 where fallbacks are enabled). |
| frontier (restricted) | Claude Mythos 5 | `claude-mythos-5` | low, medium, high, xhigh, max | high | $10 / $50 | 1M | 128K | Same capability, price, and effort range as Fable 5, delivered through Project Glasswing only. Treat as unavailable unless your account explicitly exposes it. |

---

## Previous generation and provider aliases

The aliases `opus`, `sonnet`, and `haiku` resolve to **different versions on
different providers**, so always match a recommendation to the version your
provider actually serves:

* Anthropic API and Claude Code: `opus` to Opus 4.8, `sonnet` to Sonnet 5, `haiku` to Haiku 4.5.
* Claude Platform on AWS: `opus` to Opus 4.7, `sonnet` to Sonnet 4.6.
* Bedrock, Vertex, and Foundry: `opus` to Opus 4.6, `sonnet` to Sonnet 4.5 (select newer by full name). The default `haiku` resolution is not documented for these providers; Haiku 4.5 is the only current Haiku, so check which version your provider serves before acting on a small tier pick.

| Model | API name | Effort levels | Default effort | Price in / out per Mtok | Context | Max output | Note |
|---|---|---|---|---|---|---|---|
| Claude Opus 4.7 | `claude-opus-4-7` | low, medium, high, xhigh, max | **xhigh** (Claude Code); high (API) | $5 / $25 | 1M | 128K | Previous top. The only model that defaults to xhigh, and only in Claude Code; on the API it defaults to high. |
| Claude Opus 4.6 | `claude-opus-4-6` | low, medium, high, max (no xhigh) | high | $5 / $25 | 1M | 128K | Older top. No xhigh; an xhigh request falls back to high. |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | low, medium, high, max (no xhigh) | high | $3 / $15 | 1M (full access on the API; subscription plans need usage credits) | 128K | Previous mid. No xhigh; an xhigh request falls back to high. |
| Claude Sonnet 4.5 | `claude-sonnet-4-5` | none (no effort dial) | n/a | $3 / $15 | 200K | 64K | Older mid. No effort dial and a flat 200K window on every provider. |

Two effort caveats when an alias lands on a previous generation model, which
the engine mirrors:

* On models without xhigh, an xhigh request silently runs as high. The rule: cap persistent effort at high; max remains available above it, session only and overthink prone.
* Where `sonnet` resolves to Sonnet 4.5, only the model half of a recommendation is actionable, because Sonnet 4.5 has no effort dial at all.

---

## Effort levels (Claude Code)

**The effort scale is calibrated per model. The same level name does not represent
the same underlying value across models.** Read every level as relative to the
model it runs on, not as an absolute setting.

| Level | What it does | Persists across sessions? |
|---|---|---|
| `low` | Minimal reasoning. Short, scoped, latency sensitive work that is not intelligence sensitive. | yes |
| `medium` | Moderate reasoning. Cost sensitive work that can trade off some intelligence. | yes |
| `high` | Balanced reasoning. The default on current models. Right for most coding. | yes |
| `xhigh` | Deeper reasoning at higher token spend. Only on Fable 5, Mythos 5, Sonnet 5, Opus 4.8, and Opus 4.7. Default on Opus 4.7 in Claude Code. | yes |
| `max` | Deepest single pass reasoning with no token ceiling. Can **overthink** and shows diminishing returns; test before adopting broadly. | no (session only; persists only if set via `CLAUDE_CODE_EFFORT_LEVEL`) |
| `ultracode` | A Claude Code **mode**, not a level. Sends xhigh AND has Claude orchestrate dynamic multi-agent workflows for substantive tasks. Token heavy. For large, correctness critical, multi-step agentic builds. | no (session only) |

Behavior notes the engine relies on:

* If you set a level a model does not support, Claude Code uses the highest supported level at or below it. Example: xhigh runs as high on Sonnet 4.6. On a model with no effort dial, the setting has no effect.
* Default effort is high on every cataloged model with an effort dial, with one exception: Opus 4.7 in Claude Code, where it defaults to xhigh (on the API it defaults to high). Models without an effort dial have no default; the tables mark them n/a.
* `/effort auto` resets to the model default.
* The keyword `ultrathink` placed anywhere in a single prompt adds deeper reasoning for that one turn without changing the session effort level. It is a cheap way to add depth to a single hard step.
* Set effort with `/effort <level>`, the slider inside `/model`, the `--effort` flag, the `CLAUDE_CODE_EFFORT_LEVEL` variable, or `effort` in skill or subagent frontmatter. The settings file persists low, medium, high, and xhigh only. max and ultracode are session only, with one exception: max persists across sessions when set through the `CLAUDE_CODE_EFFORT_LEVEL` environment variable. ultracode has no such escape.

---

## How cost shows up (as of 2026-07-06)

The prices in the tables are API dollars per Mtok, but what a recommendation
costs you depends on how you access Claude:

* **API and pay-as-you-go plans**: cost is literal. You pay the per Mtok prices in the tables above.
* **Pro and Max subscriptions**: cost is usage limit burn, at the same ratios. A model at twice the per token price drains your limit about twice as fast, so the price columns still order the options correctly even though no invoice changes.
* **Plan availability differs**: not every plan exposes every model. Confirm your plan actually exposes a model before adopting a recommendation built on it.

This note is maintained by hand. If the date above looks stale, verify plan
availability and prices against the pricing page before trusting the dollar
comparisons.

---

## Cost levers beyond model and effort (context for the engine's reasoning)

* **Prompt caching**: a cache read costs roughly 10 percent of the input price. A large saver whenever the same context (a big file, a system prompt) is reused.
* **Batch API**: 50 percent off input and output for non interactive, non urgent bulk work.
* **1M context**: standard pricing, no premium for tokens beyond 200K, on models that support it. A large window does not by itself justify a bigger model.
* **Tokenizer note**: Opus 4.7 and later, Sonnet 5, Fable 5, and Mythos 5 use a newer tokenizer that produces about 30 percent more tokens for the same text than Sonnet 4.6 and earlier. When comparing raw per token prices across generations, the effective cost gap is smaller than the sticker numbers suggest.
