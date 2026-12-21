# Revdiff Tokyo Night Theme Design

## Intent

Make revdiff match the Tokyo Night themes used by Ghostty, so annotated code
and the review interface fit the user's current terminal appearance.

## Goals

- Add revdiff themes for Tokyo Night Storm and Tokyo Night Day.
- Use Tokyo Night Storm and Tokyo Night Day syntax highlighting.
- Select the dark or light theme based on the terminal background.
- Keep line wrapping enabled by default.
- Keep the configuration and theme files in chezmoi.

## Non-goals

- Change Ghostty, tmux, WezTerm, or bat themes.
- Change revdiff installation or its review workflow.

## Approaches

1. Use Tokyo Night syntax highlighting with revdiff's existing interface themes.
   This is smaller, but leaves revdiff's panels and diff colors mismatched.
2. Add dark and light revdiff theme files and configure automatic selection.
   This matches both the interface and code colors, so this is the chosen
   approach.

## Design

Add Tokyo Night Storm and Day theme files under the chezmoi-managed revdiff
config directory. Set their `chroma-style` values to `tokyonight-storm` and
`tokyonight-day`. Configure revdiff to use `theme = auto`, with the two custom themes as its dark and light choices. Enable line wrapping by
default.

## Constraints

Revdiff must be installed and support automatic theme selection. Its automatic
selection uses the terminal background, so the terminal needs to report the
correct dark or light background.
