---
type: note
title: Claude Code Autocompact Setting — How to Configure
tags: [claude-code, autocompact, configuration, loup-skills]
---

# Claude Code Autocompact Setting

## Context

Previous attempts to set "Keep 1M" autocompact via the TUI menu failed because hands_tmux_send couldn't navigate menu items (arrow keys sent literally, not as key events). Found a better path: edit settings.json directly.

## Findings (2026-12-06)

### settings.json Path
`/home/loup/.claude/settings.json`

### Two Settings Applied

1. **`autoCompactEnabled: true`** — enables autocompact globally (confirmed valid settings.json key)
2. **`autoCompactWindowTokens: 1000000`** — attempts to set the window size to 1M tokens (unverified — may not be a recognized settings.json key)

### CLI Flag (Guaranteed Approach)

The guaranteed approach is the CLI flag:
```
claude --autocompact 1000000
```
This sets the auto-compact window to 1M tokens. Minimum is 100k. Options: `auto`, or a token count.

### Lesson

- **settings.json editing is more reliable than TUI menu navigation** when hands_tmux_send can't send arrow keys reliably
- **`autoCompactEnabled` is a valid settings.json key** — confirmed by its presence in the settings schema
- **`autoCompactWindowTokens` may NOT be a valid settings.json key** — it's primarily a CLI flag (`--autocompact`). If it doesn't take effect, use the CLI flag when launching Claude Code TUI sessions
- **Future TUI sessions should be launched with**: `claude --autocompact 1000000` to guarantee the 1M window

## Source

- `claude --help` output (2026-12-06)
- `/home/loup/.claude/settings.json` (edited 2026-12-06)
- Previous failed attempts: hands_tmux_send arrow-key limitation (2026-11-29)
