# Revdiff Tokyo Night Theme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> superpowers:executing-plans to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make revdiff use matching Tokyo Night Storm and Day interface and
syntax colors.

**Architecture:** Add revdiff's INI config and two theme files to the chezmoi
source. Configure automatic choice by terminal background and use revdiff's
built-in Tokyo Night syntax styles.

**Tech Stack:** chezmoi templates, revdiff INI theme files.

**Spec:** `docs/superpowers/specs/2026-12-21-revdiff-tokyonight-design.md`

## Global Constraints

- Keep all revdiff configuration and theme files in chezmoi.
- Do not change Ghostty, tmux, WezTerm, or bat themes.
- Do not add or change revdiff installation.
- Keep line wrapping on by default.
- Skip tests as requested.

## Review Focus

- Dark terminal background selects Tokyo Night Storm.
- Light terminal background selects Tokyo Night Day.
- Both theme files set the matching Tokyo Night Chroma syntax style.

---

### Task 1: Add Tokyo Night themes for revdiff

**Files:**
- Create: `private_dot_config/revdiff/config.tmpl`
- Create: `private_dot_config/revdiff/themes/tokyonight-storm`
- Create: `private_dot_config/revdiff/themes/tokyonight-day`

**Interfaces:**
- Consumes: Existing Tokyo Night palette values in
  `private_dot_config/ghostty/themes/tokyonight_storm` and
  `private_dot_config/ghostty/themes/tokyonight_day`.
- Produces: `~/.config/revdiff/config` with automatic theme selection and
  two custom theme files in `~/.config/revdiff/themes/`.

- [x] **Step 1: Add revdiff automatic theme selection**

Create `private_dot_config/revdiff/config.tmpl` with `theme = auto`,
`wrap = true`, `auto-theme-dark = tokyonight-storm`, and
`auto-theme-light = tokyonight-day`.

- [x] **Step 2: Add the Storm theme file**

Create `private_dot_config/revdiff/themes/tokyonight-storm` in revdiff's
INI theme format. Set `chroma-style = tokyonight-storm` and set its 23 color
fields to values from the existing Tokyo Night Storm palette, including
background `#24283b` and foreground `#c0caf5`.

- [x] **Step 3: Add the Day theme file**

Create `private_dot_config/revdiff/themes/tokyonight-day` in revdiff's INI
theme format. Set `chroma-style = tokyonight-day` and set its 23 color
fields to values from the existing Tokyo Night Day palette, including
background `#e1e2e7` and foreground `#3760bf`.

- [x] **Step 4: Review the changes without running tests**

Inspect the added files and compare their palette values with the existing
Ghostty Tokyo Night files. Do not run tests.
