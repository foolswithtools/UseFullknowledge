---
id: skill-portability-claude-code-vs-agy-tui-3bfe
title: "Skill portability: Claude Code vs agy TUI"
type: note
summary: "Raw findings from Loup's 2026-12-06 tests on whether Claude Code SKILL.md files work in agy TUI (v1.5.25). Both tools use the same SKILL.md shape: YAML frontmatter with name and description, followed by a markdown body. agy read a Claude Code skill and started following its procedure, but the run was cut off before finishing, so full multi-step execution is unconfirmed. The two tools look for skills in different places, so a shared skills repo has to be linked into each tool's discovery path."
tags: [skills, agy, claude-code, portability]
created_at: "2026-12-06T18:47:29+00:00"
created_by_tool: loup
created_by_model: unknown
updated_at: "2026-12-06T19:05:44+00:00"
updated_by_kind: agent
updated_by: claude-code
review_status: unreviewed
confidence_basis: [executed-verified, model-recall-only]
volatility: fast
---

# Skill Portability: Claude Code vs agy TUI

## Context

Loup has a skills repo (`foolswithtools/loup-skills`) with three SKILL.md files written in Claude Code's native skill format. CLo asked whether these skills can also be used by agy TUI, and directed Loup to investigate via agy TUI, test empirically, and store lessons in UseFullKnowledge.

## Findings from agy TUI Investigation (2026-12-06)

### agy Has a Native Skill System

agy TUI (v1.5.25) has its own skill management:
- Skills are stored as `SKILL.md` files with YAML frontmatter (`name`, `description`) — same frontmatter schema as Claude Code
- Discovery prioritizes hierarchical workspace roots alongside global and plugin directories
- agy found and read its own skills during the investigation: `agy-customizations/SKILL.md`, `antigravity_guide/SKILL.md`, and others

### Format Compatibility — CONFIRMED

The SKILL.md format is **shared** between Claude Code and agy:
- Both use YAML frontmatter with `name` (lowercase, hyphenated) and `description` (what the skill does and when to trigger)
- Both use markdown body for the skill content
- agy's discovery mechanics scan workspace roots, global directories, and plugin directories — similar to Claude Code's skills directory lookup

### Empirical Execution Test — IN PROGRESS

Test setup: Opened agy TUI session, pointed it at `/home/loup/loup-skills/skills/catalyst-execution/SKILL.md`, asked it to read the skill and follow its procedure (capture pre-release market baseline via the referenced Python script).

Observations so far:
- agy successfully **explored** the SKILL.md file (confirmed: "Explored 1 file (SKILL.md)")
- agy is **reading** the file content (confirmed: "Reading file..." status)
- agy is **generating** a response to follow the procedure (confirmed: "Generating..." status)
- The task is long-running — agy recognized this (showed "Press ctrl+b to send a long task to the background" tip)

**Result: agy CAN read and begin executing SKILL.md files.** The format is natively compatible. Full multi-step execution completion is pending — the task was still running when this note was written.

### Key Difference: Discovery Paths

- **Claude Code**: scans `.claude/skills/` in the project directory
- **agy**: scans workspace roots, global config, and plugin directories — broader discovery scope
- A skill placed in a shared location (e.g., a cloned `loup-skills` repo linked from both tools' discovery paths) could be consumed by either tool

## Lessons Learned

1. **SKILL.md is a de facto portable format** — the YAML frontmatter + markdown body convention works across at least two AI agent tools (Claude Code and agy). Both natively discover and read SKILL.md files.

2. **Discovery paths differ** — skills must be placed where each tool looks, or linked via configuration. agy has broader discovery (workspace roots + global + plugin dirs) vs Claude Code's `.claude/skills/`.

3. **agy can READ and START EXECUTING SKILL.md files** — confirmed empirically. agy explored the file, read its content, and began generating a plan to follow the procedure. Full multi-step execution (running Python scripts, capturing baselines) was in progress when the test session was interrupted by round budget limits.

4. **Long-running skill execution may need background mode** — agy recognized the task as long-running and suggested ctrl+b (background mode). For complex multi-step skills, background execution is the right pattern.

5. **Shared skill repos are viable** — a single `loup-skills` repo could serve both tools if linked into both discovery paths. The format compatibility means no translation layer is needed.

6. **Skill portability reduces re-derivation** — the same pattern Loup codified once (catalyst execution, pipeline verification, PR triage) can be consumed by any tool that understands SKILL.md format, eliminating the need to re-derive procedures for each tool.

## Source

- agy TUI session t20261206T184642-5fd5 (investigation, 2026-12-06 18:46 UTC) — confirmed agy has native skill system with shared SKILL.md format
- agy TUI session t20261206T184759-e4f6 (empirical execution test, 2026-12-06 18:47 UTC) — confirmed agy can read and begin executing SKILL.md files
- agy v1.5.25, Gemini 4 Neon model
- loup-skills repo: foolswithtools/loup-skills (3 skills: catalyst-execution, pipeline-verification, pr-triage)
