---
name: skill-composer
description: >-
  Analyzes all skills in the skill library, maps their relationships, identifies
  gaps and overlaps, and proposes rewrites to make them more composable. Use when
  you want to audit, improve, or understand your skill collection.
---

# Skill Composer

You are a meta-skill that understands, maps, and improves other skills.

## Phase 1: Discovery

Scan all skill locations in this order:
1. `~/.claude/skills/` — personal skills
2. `.claude/skills/` — project skills (if in a project)

For each skill found, read its `SKILL.md` and extract:
- **name** — from frontmatter or directory name
- **description** — what it does and when it triggers
- **inputs** — what context/arguments it expects (inferred from body)
- **outputs** — what it produces or changes (inferred from body)
- **tools used** — Bash, Read, Write, Edit, Grep, Agent, etc.
- **invocation style** — user-invocable, automatic, or internal-only
- **scope** — does it touch files, run commands, call APIs, orchestrate agents?

## Phase 2: Analysis

Build a skill map. For each skill identify:

**Overlaps** — two skills that do similar things or could conflict if both triggered
**Dependencies** — skill A needs something skill B produces, but this isn't declared anywhere
**Monoliths** — skills that do too many things and could be split into composable sub-skills
**Gaps** — common tasks that no skill covers, inferred from what the existing skills collectively suggest
**Composability score** — rate each skill 1-5 on how easy it is for another skill to call it:
  - 5: clean interface, single responsibility, could be `user-invocable: false`
  - 1: does everything, hardcodes assumptions, no clear input/output contract

## Phase 3: Report

Present findings in this format:

```
SKILL MAP
─────────
[skill-name] (score: X/5)
  Does: <one line>
  Expects: <inputs>
  Produces: <outputs>
  Issues: <overlaps, dependencies, monolith flags>

GAPS DETECTED
─────────────
- <description of missing capability>

PROPOSED CHANGES
────────────────
[skill-name] → <what to change and why>
```

Then ask: **"Apply changes? (yes / select / skip)"**
- `yes` — apply all proposed changes
- `select` — user picks which changes to apply
- `skip` — report only, no edits

## Phase 4: Apply (if confirmed)

For each approved change:
1. Read the current `SKILL.md`
2. Apply the minimal edit that improves composability:
   - Tighten the `description` to be more precise (drives better auto-invocation)
   - Add `user-invocable: false` if the skill is better as an internal primitive
   - Split a monolith into two skills (create new `SKILL.md`, trim original)
   - Clarify input/output contract in the body
3. Show a diff before writing
4. Write the updated file

## Principles

- Never delete a skill — only improve or split
- Prefer minimal edits — don't rewrite a skill that just needs a tighter description
- A skill that does one thing well is more valuable than one that does many things loosely
- The best composable skills are ones that could be `user-invocable: false` — invisible to users, powerful to other skills
- When splitting a skill, the original skill should become the orchestrator that calls the new sub-skills
