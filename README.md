# walk-forward-validation — Claude skill

Choose parameters on past data only, step forward, and stitch the out-of-sample curve.

A Claude Agent Skill: `SKILL.md` instructions plus bundled references
(and, for code skills, runnable Python). Built by the skill factory from the
cleaned course repo; see `NOTICE` for source attribution and licences.

## Install

```bash
git clone https://github.com/yllvar/quant-walk-forward-validation.git ~/.claude/skills/walk-forward-validation
```

Or copy this directory into a project's `.claude/skills/walk-forward-validation/`.

## Use

Ask Claude for the task in `SKILL.md`'s description (e.g. "Choose parameters on past data only, step forward, and stitch the out-of-sample curve."), or
invoke it directly as `/walk-forward-validation` in Claude Code.

## Layout

- `SKILL.md` — trigger description + workflow (read when the skill fires)
- `references/` — detailed material, loaded on demand
- `scripts/` — runnable code (code skills only); `--synthetic` runs offline
- `assets/` — templates (when present)
- `evals/` — trigger and task test cases

## Licence

Code: MIT. Prose: CC BY 4.0. See `LICENSE.md` and `NOTICE`.
Educational only, not financial advice.
