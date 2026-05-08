# skill-simplifier

A Claude Code skill that takes any Claude Code skill and produces a self-contained version with zero external dependencies — ready to drop into any user's `~/.claude/skills/`.

## The problem

Skills in the wild often depend on scripts, bins, or configs from the same repo they live in. If you want just one skill, you can't cherry-pick it — you get dependency hell.

This skill fixes that.

## What it does

- Detects all external dependencies (bin calls, sibling-skill references, persistent paths, third-party CLIs)
- Offers three aggressiveness tiers: Conservative (30–50% reduction), Balanced (70–85%), Aggressive (90%+)
- Handles both single-file (`SKILL.md`) and full skill directory inputs
- Safe by default: backs up the original before making any changes
- Cleans up orphaned files after simplification (multi-file mode)

## Installation

```bash
mkdir -p ~/.claude/skills/skill-simplifier
cp SKILL.md ~/.claude/skills/skill-simplifier/SKILL.md
```

Then restart your Claude Code session.

## Usage

Point it at any skill:

```
simplify this skill: ~/.claude/skills/some-skill/
```

or

```
make this skill self-contained: /path/to/SKILL.md
```

Claude will scan for dependencies, ask two questions (aggressiveness tier + whether to generalize author-specific content), apply changes, and show a before/after summary.

## Trigger phrases

- "simplify this skill"
- "slim this skill"
- "make this skill self-contained"
- "this skill depends on too much"
- "publish-prep this skill"
