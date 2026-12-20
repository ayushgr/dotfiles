# Antigravity CLI (`agy`)

The status line script and native Dotfiles theme are tracked here. `~/.gemini/antigravity-cli/settings.json` is mutated interactively by `/config` and `/statusline` and is left per-device.

## Theme

Antigravity CLI 1.6.1+ supports native custom themes. `themes/dotfiles.json.tmpl` generates UI and syntax colors from the active chezmoi palette. `theme.sh` updates the installed theme, and agy reloads UI colors automatically. Restart agy to refresh fenced Markdown syntax highlighting.

AGY 1.6.1 uses its built-in blue color for Markdown headings (xterm palette slot 39).

## Setup (once per device)

Inside `agy`:

- Status line: `/statusline ~/.gemini/antigravity-cli/statusline.sh`
- Theme: `/theme Dotfiles`

Devices migrating from the old ANSI remapping wrapper can delete `~/.gemini/antigravity-cli/theme-accent` and start a new shell.
