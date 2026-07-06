---
description: Marks the cheapest Claude model and effort that still clears this task with high confidence. Still shows the full Budget, Optimal, and Splurge spread.
argument-hint: [describe the task]
disable-model-invocation: true
---
Locate the caliber skill files, trying these locations in order: the project
`.claude/skills/caliber/`, then `~/.claude/skills/caliber/`, then a Glob for
`**/skills/caliber/SKILL.md`. Read `SKILL.md` and `models.md` from the first location
that has them. If they cannot be found, stop and tell the user the caliber skill is
not installed (copy `skills/caliber` from the repo into `~/.claude/skills/` or the
project `.claude/skills/`), and never recommend models, efforts, or prices from
memory.

Apply the engine to the task below and mark the **Budget** tier exactly as the
skill's Entry points section defines it; the engine is authoritative.

Task: $ARGUMENTS
