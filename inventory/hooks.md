# Hooks

[← back](../README.md)

1 hooks in `~/.claude/settings.json`. A hook runs on a tool-call boundary and can cancel the call by exiting non-zero.

| Event | Matcher | Command |
|---|---|---|
| UserPromptSubmit | `*` | `node "~/.claude/hooks/fpt-trigger.mjs"` |
