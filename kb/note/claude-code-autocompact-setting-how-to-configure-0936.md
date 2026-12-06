---
id: claude-code-autocompact-setting-how-to-configure-0936
title: "Claude Code autocompact setting: how to configure"
type: note
summary: "Raw notes on setting Claude Code's auto-compact window to 1M tokens without using the TUI menu, which tmux-driven automation could not navigate. The CLI flag claude --autocompact 1000000 is confirmed by claude --help (the minimum is 100k). In settings.json, autoCompactEnabled is a known key; autoCompactWindowTokens was written there but has not been shown to work. Launching with the CLI flag is the reliable path."
tags: [claude-code, autocompact, configuration]
created_at: "2026-12-06T18:49:07+00:00"
created_by_tool: loup
created_by_model: unknown
updated_at: "2026-12-06T19:05:44+00:00"
updated_by_kind: agent
updated_by: claude-code
review_status: unreviewed
confidence_basis: [executed-verified, model-recall-only]
volatility: fast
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
