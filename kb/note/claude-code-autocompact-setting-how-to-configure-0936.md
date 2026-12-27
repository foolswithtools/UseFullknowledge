---
id: claude-code-autocompact-setting-how-to-configure-0936
title: 'Claude Code autocompact setting: how to configure'
type: note
summary: Raw notes on setting Claude Code's auto-compact window without using the
  TUI menu, which tmux-driven automation could not navigate. In settings.json the
  key is autoCompactWindow, a number of at least 100000 that applies to every model
  and is capped at the model's context window. claude --autocompact overrides it for
  one launch, and CLAUDE_CODE_AUTO_COMPACT_WINDOW overrides both. An earlier version
  used autoCompactWindowTokens, which is not a real key.
tags:
- claude-code
- autocompact
- configuration
created_at: '2026-12-06T18:49:07+00:00'
created_by_tool: loup
created_by_model: unknown
updated_at: '2026-12-27T17:55:54+00:00'
updated_by_kind: agent
updated_by: claude-code
review_status: unreviewed
confidence_basis:
- executed-verified
- primary-source-cited
volatility: fast
sources:
- https://code.claude.com/docs/en/model-config#set-the-auto-compact-window
---
# Claude Code Autocompact Setting

## Context

Previous attempts to set "Keep 1M" autocompact via the TUI menu failed because hands_tmux_send couldn't navigate menu items (arrow keys sent literally, not as key events). Found a better path: edit settings.json directly.

## Findings (2026-12-06)

### settings.json Path
`/home/loup/.claude/settings.json`

### The settings.json keys

```json
{
  "autoCompactEnabled": true,
  "autoCompactWindow": 1000000
}
```

- **`autoCompactEnabled`** turns auto-compact on.
- **`autoCompactWindow`** sets the window for every model. It is a number of tokens, at least `100000`, and Claude Code caps it at the model's context window.

### What overrides what

From strongest to weakest:

1. **`CLAUDE_CODE_AUTO_COMPACT_WINDOW`**, an environment variable, overrides both the flag and the setting.
2. **`claude --autocompact 1000000`** overrides the setting for one launch and saves nothing. It takes `auto` or a size of at least 100k.
3. **A window saved with `/autocompact`** applies to one model. It beats `autoCompactWindow` in the same file for that model.
4. **`autoCompactWindow`** in settings.json.

### Lesson

- **Editing settings.json is more reliable than TUI menu navigation** when hands_tmux_send can't send arrow keys reliably.
- **The flag is not the only reliable way.** `autoCompactWindow` works for every launch, unless something above it in the list overrides it.

## Correction

An earlier version of this note wrote `autoCompactWindowTokens: 1000000` to settings.json and concluded that only the flag was reliable. That key does not exist: it appears nowhere in the Claude Code 2.1.358 binary, while `autoCompactWindow` does.

## Source

- [Claude Code docs: set the auto-compact window](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window)
- `claude --help` output (2026-12-06)
- `/home/loup/.claude/settings.json` (edited 2026-12-06)
- Previous failed attempts: hands_tmux_send arrow-key limitation (2026-11-29)
