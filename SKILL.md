---
name: skill-simplifier
description: Take a Claude Code skill and produce a self-contained, simplified version with zero external dependencies. Use when the user says "simplify this skill", "slim this skill", "make this skill self-contained", "this skill depends on too much", or points at a SKILL.md / skill directory and asks to publish-prep it. Dependency removal is the hard floor; aggressive trimming is the optional ceiling.
---

# Skill Simplifier

Take a Claude Code skill (single `SKILL.md` or full skill directory) and produce a self-contained version that drops cleanly into any user's `~/.claude/skills/`.

**Operating principle: dependency-removal-first, simplification-second.** Self-containment is non-negotiable; aggressive trimming is the optional ceiling driven by user choice.

**Two hard rules:**
1. AskUserQuestion is **one question at a time**, never batched.
2. Never delete the original until the user has approved the simplified version (Phase 4). Backup or git commit is the safety net.

---

## Phase 1 — Discover

**Input:** a path to a SKILL.md file or a skill directory.

### Boundary checks

Reject if any of these hold:

1. Path doesn't exist.
2. Directory has no `SKILL.md`.
3. File isn't named `SKILL.md` (unless the user confirms).
4. SKILL.md has no frontmatter.
5. Path resolves to this skill itself — refuse to self-simplify.
6. SKILL.md unreadable, or directory unwritable.

Soft warnings (proceed only after explicit user confirmation):

7. **Symlink** — simplification will modify the linked-to real file.
8. **Path is under `~/.claude/skills/`** — changes take effect on next session restart; recommend copying to a scratch workspace first.
9. **Already-small skill** (< 100 lines) — probably hand-written.

### Already-simplified detection

If **all three** hold — line count < ~150, no external deps detected, frontmatter is just `name` + `description` — ask: "This skill already looks simplified. Continue anyway?" Don't write a marker into the output; the heuristic is enough.

### Static scan

Read SKILL.md and collect:

- **Frontmatter fields** beyond `name` + `description` (e.g. `allowed-tools`, `version`, custom keys).
- **External bin calls** — paths into other skills' bin/ directories: `~/.claude/skills/<other>/bin/...`.
- **Persistent paths outside the skill** — `~/.<anyname>/`, anywhere data crosses sessions.
- **External binaries** — bare command invocations in bash blocks for CLIs the user may not have.
- **Phase headings** — every `## ` second-level heading.
- **Line count.**

For directory mode, recursively list all files (excluding `.git/` internals) — this is the input to Phase 5.

### Git state

Decide rollback strategy:

```bash
git -C <skill-dir> rev-parse --is-inside-work-tree 2>/dev/null
git -C <skill-dir> status --porcelain SKILL.md 2>/dev/null
```

- In a git repo **and** SKILL.md is committed clean → write strategy is **direct overwrite**, rollback = `git checkout SKILL.md`.
- Otherwise → write strategy is **`.bak` first**, rollback = restore from `SKILL.md.bak`.

### State summary

Print to the user:

```
Skill: <name>  (<line-count> lines)
Dependencies detected:
  - <one per line — bin call / external binary / persistent path>
  - ... (or "none" if clean)
Phases:
  - <each ## heading on one line>
Files in directory: <count> (skill-dir mode)
Rollback strategy: <git | .bak>
```

This is the user's first checkpoint.

---

## Phase 2 — Macro Decisions

Two AskUserQuestion prompts, **one at a time**.

### Q-A: Aggressiveness tier

| Tier | Behavior | Reduction |
|---|---|---|
| **Conservative** | Replace external deps with local fallbacks. Migrate persisted state into the skill's own dot-dir. Keep all phases. Frontmatter normalized. | 30–50% |
| **Balanced** *(recommended)* | Delete all external deps. Default-delete persisted state. Delete optional/bonus/if-available phases. Delete cross-skill telemetry / profile / second-opinion systems. Default-delete large resource pools (offer single-pick keep). Merge duplicate hard-rule declarations. | 70–85% |
| **Aggressive** | All Balanced deletions plus: keep only the user-designated 1–2 core phases. Strip teaching content (tone clinics, long examples). Trim output schemas to field names. | 90%+ |

If the user picks **Aggressive**, follow up: "Which 1–2 phases are core?" — populated from the Phase 1 heading list.

### Q-B: Author-specific content

| Choice | Behavior |
|---|---|
| Keep | Preserve original tone, brand mentions, recommended links. |
| **Generalize** *(recommended)* | Remove author-brand content, generic phrasing, drop third-party promotional links. |

These are the only two macro questions — other dimensions fall out of the tier choice.

---

## Phase 3 — Apply

Apply changes to SKILL.md in this order:

1. **Frontmatter** — strip private fields, normalize to `name` + `description` only. Don't add `allowed-tools` (sibling-skill convention is to omit it).
2. **Dependencies** — delete / fallback / keep per tier. For Balanced and Aggressive, target **zero residual references** to external bins, persisted paths, or third-party CLIs.
3. **Phases** — delete per tier; in Aggressive, keep only the user-named core phases.
4. **Persistent state** — per tier (delete / migrate / keep).
5. **Generalize wording** — per Q-B.
6. **Merge duplicate declarations** — repeated hard-rule blocks consolidated into one canonical declaration near the top.
7. **Reconcile H1** — make the first `# ` heading match the frontmatter `name` (proper-cased).
8. **Optimize the description field** — include explicit trigger phrases (slash command if any, common natural-language phrases). Auto-invocation keys off this field.
9. **Build the referenced-files set** (multi-file mode):
   - **A — direct refs**: grep filenames and relative paths in the simplified SKILL.md.
   - **B — transitive refs**: from each retained script/template, grep for further file references; expand until it stops growing.
   - **C — manual gate**: files outside this set become orphan candidates surfaced in Phase 5, never auto-deleted.

### Write strategy

- **Git repo + committed clean** → overwrite original directly. Rollback: `git checkout SKILL.md`.
- **Otherwise** → `cp SKILL.md SKILL.md.bak` first, then overwrite. Rollback: restore from `SKILL.md.bak`.

No `.simplified` intermediate file.

---

## Phase 4 — Review

Print a change summary with three mechanical verifications:

```
Line count: <before> → <after>  (-<n>%)
Residual deps: <pass | FAIL: <list of remaining matches>>
Repetition: <pass | 3+ occurrences of "<phrase>"...>
```

The residual-dep grep covers every command and path identified in Phase 1's scan; expected: zero matches.

Then AskUserQuestion:

- **A) Looks good — proceed** (to orphan cleanup if multi-file, otherwise final summary)
- **B) Partial revert** — user names what to roll back; re-apply and re-show
- **C) Full revert** — `git checkout SKILL.md` or restore from `.bak`

---

## Phase 5 — Orphan Cleanup (multi-file only)

Single-file mode skips this phase.

1. Orphan candidates = all files in the directory minus the referenced-files set from Phase 3.
2. **Default-keep** meta files (never flagged): `LICENSE*`, `README*`, `.gitignore`, `.git/`.
3. Surface each orphan with: path, size, first-line preview.
4. AskUserQuestion: **Delete all** / **Keep all** / **Decide individually** (only offered if ≤ 8 orphans).
5. Apply the decision.

---

## Final summary

```
Simplified: <skill-name>
Lines: <before> → <after>  (-<n>%)
Phases removed: <count> — <names>
Files retained / removed: <n> / <m>
Rollback: <git checkout SKILL.md | restore from SKILL.md.bak>
```

If the path is under `~/.claude/skills/`, remind the user to restart their session.

---

## Interaction budget

3–4 AskUserQuestion rounds total: Q-A + Q-B in Phase 2 (+1 if Aggressive), Phase 4 review, Phase 5 orphan disposition (multi-file only). Macro decisions drive the rest as defaults.
