# Theme Lab agent guidance

## Source of truth

- Treat `themes/nova.json` as the canonical Nova identity.
- Keep the schema platform-neutral: name, UI colors, the sixteen ANSI colors, and the diff surfaces.
- Use `theme_lab.py export` only to validate, normalize, and copy that palette.

## Applying Nova elsewhere

- Make destination changes in the destination repository or config directory, not in theme-lab.
- For Windows Terminal, map the palette directly into a `schemes` entry named `Nova`, leaving out the `diff*` surfaces.
- For Neovim, change only the palette table in `lua/user/theme.lua`; keep that file as the single theme entrypoint.
- For Claude Code, write only the diff overrides in `~/.claude/themes/nova.json` as the README describes; on a workstation without that file, create it and have the user select Nova with `/theme`.
- Preserve destination-specific highlight semantics and plugin integration unless the user explicitly asks to redesign them.
- Never invent extra colors while applying Nova. Use only canonical palette values, plus transparency where supported and the documented 1.15 brightening for Claude Code's word-level diff tokens.

## Verification

- Run `PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -v` after theme-lab changes.
- Validate the destination with its native tooling after applying a palette update.
