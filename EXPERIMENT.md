# Codex Native Markdown Experiment

This is a small experimental fork of OpenAI Codex focused on native TUI Markdown presentation.

## What changed

- Adds an opt-in enhanced Markdown rendering path for assistant messages.
- Styles prior user messages with a subtle surface background when the experiment flag is enabled.
- Keeps the default Codex behavior unchanged unless `CODEX_NATIVE_MD_STYLE` is enabled.

## Enable locally

```bash
CODEX_NATIVE_MD_STYLE=enhanced codex
```

Recognized truthy values include `1`, `true`, `yes`, `on`, `enhanced`, and `native`.

## Status

Archived experiment. It was useful for testing the UX direction, but it is not maintained as a daily driver.
