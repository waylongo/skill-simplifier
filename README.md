# skill-simplifier

**Drop any Claude Code skill into any environment — no dependency hell.**

Skills in the wild often reference sibling scripts, shared bins, or repo-specific configs. You can't cherry-pick one skill without dragging everything along. `skill-simplifier` scans for those dependencies and removes them, producing a clean `SKILL.md` that works anywhere.

## Usage

Just point Claude at any skill and say:

```
simplify this skill: ~/.claude/skills/some-skill/
make this skill self-contained: /path/to/SKILL.md
slim this skill down
publish-prep this skill
```

Claude will walk you through two choices (how aggressive, whether to strip author-specific branding), apply changes safely, and show a before/after summary.

## Example: simplifying `office-hours` from gstack

`office-hours` is a 1,640-line YC-style product brainstorming skill. It's deeply integrated into the gstack framework — it can't run without it.

**Dependencies detected:**

```
Skill: office-hours  (1640 lines)
Dependencies detected:
  - bin: gstack-update-check, gstack-config, gstack-repo-mode, gstack-slug
  - bin: gstack-telemetry-log, gstack-timeline-log, gstack-learnings-search
  - bin: gstack-learnings-log, gstack-review-read
  - binary: codex (external CLI)
  - dist: browse/dist/browse, design/dist/design
  - persistent: ~/.gstack/sessions/, ~/.gstack/analytics/, ~/.gstack/projects/
  - sibling skill: gstack-upgrade/SKILL.md, ETHOS.md
Phases:
  - Preamble, Context Recovery, Phase 1, Phase 2A (Startup), Phase 2B (Builder),
    Phase 2.5, Phase 2.75, Phase 3, Phase 3.5, Phase 4, Phase 4.5, Phase 5,
    Phase 6 (Handoff), Spec Review Loop, Capture Learnings
Rollback strategy: git
```

**After simplification (Balanced tier):**

```
Line count: 1640 → 287  (-82%)
Residual deps: pass
Repetition: pass

Phases removed: 9 — Preamble, Context Recovery, Phase 2.5, Phase 2.75,
  Phase 3.5, Phase 4.5, Visual Design Exploration, Spec Review Loop,
  Capture Learnings
```

The result is a standalone YC office hours skill — two modes, six forcing questions, design doc output — with zero gstack infrastructure required.

## Installation

```bash
mkdir -p ~/.claude/skills/skill-simplifier
cp SKILL.md ~/.claude/skills/skill-simplifier/SKILL.md
```

Restart your Claude Code session after copying.

## What it handles

- **Bin calls** — references to other skills' `bin/` directories
- **External binaries** — CLI tools the target environment may not have
- **Persistent paths** — state that leaks outside the skill's own directory
- **Orphaned files** — leftover assets after simplification (multi-file mode)
- **Duplicate declarations** — repeated hard-rule blocks consolidated into one

Three aggressiveness tiers: **Conservative** (30–50% reduction), **Balanced** (70–85%), **Aggressive** (90%+).

Safe by default: backs up the original before touching anything.

## License

MIT
