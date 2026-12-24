# Support Debian's `batcat` Name Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Keep the shell wrapper and bat theme cache working when Debian names
its executable `batcat`.

**Architecture:** Prefer `bat` when it exists, then fall back to `batcat`.
Use that resolved executable in the wrapper and cache build script.

**Tech Stack:** Zsh, POSIX shell.

**Spec:** User-approved design in the conversation.

## Global Constraints

- Preserve existing wrapper arguments and `cat` alias behavior.

## Review Focus

- When only `batcat` exists, both entry points use it.
- When both commands exist, prefer `bat`.
- When neither exists, do not attempt a missing command.

---

### Task 1: Resolve `bat` or `batcat`

**Files:**
- Modify: `dot_zshrc`
- Modify: `run_onchange_after_build-bat-cache.sh.tmpl`

- [x] Add executable resolution, preferring `bat` and falling back to
  `batcat`.
- [x] Use the resolved command for the existing wrapper invocation and cache
  build.
- [x] Verify both commands available, `batcat` only, and neither available
  with temporary fake commands or static checks.
