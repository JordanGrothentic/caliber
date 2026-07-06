---
description: Model recommendation only for this task. Shows a narrow ladder of just the model, from a cheaper option to a stronger one, at one default effort named at the top.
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

Apply the engine to the task below and produce the model only ladder exactly as the
skill's Entry points section defines for `/which-model`; the engine is authoritative.

Task: $ARGUMENTS
