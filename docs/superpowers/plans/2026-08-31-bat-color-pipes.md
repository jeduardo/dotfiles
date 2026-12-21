# Keep piped bat output plain Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Keep `bat` and its `cat` alias colored in terminals and plain when output is piped or redirected.

**Architecture:** Update the existing `bat` function in `dot_zshrc` to select its color option from whether stdout is a terminal. Leave its theme, paging, and style options unchanged.

**Tech Stack:** Zsh, bat.

**Spec:** `docs/superpowers/specs/2026-08-31-bat-color-pipes-design.md`

## Global Constraints

- Keep the existing theme, paging, and plain style options.
- Do not change `kubecolor` or other commands.

## Review Focus

- Terminal stdout selects `--color=always`.
- Piped or redirected stdout selects `--color=never`.
- Existing `bat` arguments and the `cat` alias continue to work.

---

### Task 1: Select bat color based on stdout

**Files:**
- Modify: `dot_zshrc:155-157`

- [ ] **Step 1: Update the `bat` function**

Use `[[ -t 1 ]]` to choose `always` when stdout is a terminal and `never`
otherwise. Pass the selected value to the existing `command bat` invocation
without changing its other options.

- [ ] **Step 2: Check shell syntax**

Run: `zsh -n dot_zshrc`
Expected: exit status 0.

- [ ] **Step 3: Check both output modes**

Review the function and confirm the terminal branch chooses `always` and the
non-terminal branch chooses `never`. Confirm `alias cat=bat` remains unchanged.
