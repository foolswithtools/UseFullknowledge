---
type: note
title: Skill Portability — Claude Code vs agy TUI
tags: [skills, agy, claude-code, portability, loup-skills]
---

# Skill Portability: Claude Code vs agy TUI

## Context

Loup has a skills repo (`foolswithtools/loup-skills`) with three SKILL.md files written in Claude Code's native skill format. CLo asked whether these skills can also be used by agy TUI.

## Findings from agy TUI Investigation (2026-12-06)

### agy Has a Native Skill System

agy TUI (v1.5.23) has its own skill management:
- Skills are stored as `SKILL.md` files with YAML frontmatter (`name`, `description`) — same frontmatter schema as Claude Code
- Discovery prioritizes hierarchical workspace roots alongside global and plugin directories
- Manual path overrides via configuration manifests allow external skill directories
- agy found and read its own skills during the investigation: `agy-customizations/SKILL.md`, `antigravity_guide/SKILL.md`, and others

### Format Compatibility

The SKILL.md format is **shared** between Claude Code and agy:
- Both use YAML frontmatter with `name` (lowercase, hyphenated) and `description` (what the skill does and when to trigger)
- Both use markdown body for the skill content
- agy's discovery mechanics scan workspace roots, global directories, and plugin directories — similar to Claude Code's skills directory lookup

### Key Difference: Discovery Paths

- **Claude Code**: scans `.claude/skills/` in the project directory
- **agy**: scans workspace roots, global config, and plugin directories — broader discovery scope
- A skill placed in a shared location (e.g., a cloned `loup-skills` repo linked from both tools' discovery paths) could be consumed by either tool

### Empirical Test (Pending)

Full empirical test — giving agy a loup-skills SKILL.md and asking it to follow the procedure — is pending. The agy TUI session confirmed it can read and understand the format; the execution test will verify whether it can follow multi-step procedures with tool calls.

## Lessons Learned

1. **SKILL.md is a de facto portable format** — the YAML frontmatter + markdown body convention works across at least two AI agent tools (Claude Code and agy)
2. **Discovery paths differ** — skills must be placed where each tool looks, or linked via configuration
3. **Format ≠ execution capability** — agy can READ a SKILL.md, but whether it can EXECUTE multi-step procedures with the same fidelity as Claude Code's /goal system requires empirical testing
4. **Shared skill repos are viable** — a single `loup-skills` repo could serve both tools if linked into both discovery paths
5. **Skill portability reduces re-derivation** — the same pattern Loup codified once (catalyst execution, pipeline verification, PR triage) can be consumed by any tool that understands SKILL.md format

## Source

- agy TUI session t20261206T184642-5fd5 (2026-12-06 18:46 UTC)
- agy v1.5.23, Gemini 4 Neon model
- loup-skills repo: foolswithtools/loup-skills (3 skills: catalyst-execution, pipeline-verification, pr-triage)
