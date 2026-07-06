# Changelog

All notable changes to Caliber are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Catalog edits to
`skills/caliber/models.md` land here too, so you can tell when your installed
copy predates a model or price change.

## [1.0.0] (2026-07-06)

Initial public release.

### Highlights

* The advisory engine: four signals (complexity, cost of error, value, viability) scored per task and resolved into three tiers (Budget, Optimal, Splurge).
* The hand-edited model catalog, `skills/caliber/models.md`, as the single source of truth for model names, effort support, prices, and context sizes.
* Five slash commands for Claude Code (`/caliber`, `/splurge`, `/budget`, `/which-model`, `/which-effort`) plus the uploadable claude.ai skill.
* Session-aware delta framing and copy-paste apply lines.
* Golden-run examples and an invariants checklist, under `examples/` and `evals/`.

### Unreleased history

Before first publish, the engine and catalog were revised against a mid-2026 deep review: the Fable 5 catalog addition, engine consistency fixes, and factual corrections against live docs.

[1.0.0]: https://github.com/JordanGrothentic/caliber/releases/tag/v1.0.0
