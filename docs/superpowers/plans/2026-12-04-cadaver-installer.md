# Automatic cadaver Installer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** Install the latest stable `cadaver-rs` as `~/.local/bin/cadaver`
when chezmoi applies these dotfiles.

**Architecture:** One `run_after_` hook selects the platform, downloads and
verifies the release, and replaces the binary only after checking the archive.
The README documents when the hook runs and which platforms it supports.

**Tech Stack:** Bash, chezmoi, curl, awk, tar, and shasum or sha256sum.

**Spec:** `docs/superpowers/specs/2026-12-04-cadaver-installer-design.md`

## Global Constraints

- Support Apple Silicon macOS, Intel macOS, and x86-64 glibc Linux.
- Skip other platforms without downloading anything.
- Verify `SHA256SUMS.txt` against the downloaded archive before extraction.
- Leave the existing binary alone on failure or when it is already current.
- No `sudo`, source build, or execution of the download.
- Include the existing Homebrew `cadaver` removal. Leave other lists alone.

## Review Focus

- Unsupported hosts: Linux aarch64 and x86-64 without glibc skip before curl.
- Missing checksum entry and checksum mismatch: both preserve the old binary.
- Incomplete download and archive without `cadaver-rs`: both preserve it.
- A second apply of the same release leaves the installed file in place.
- A redirect outside the expected release tag path fails before asset requests.

### Task 1: Add the automatic installer

**Files:**
- Create `run_after_install-cadaver.sh.tmpl` for the download and install.
- Update `README.md` to document the hook.
- Write a temporary test harness outside the source tree.

**Interfaces:**
- Chezmoi renders the template with its usual Bash interpreter setting.
- The hook takes no arguments. It writes only the installed executable under
  `$HOME/.local/bin` and removes its temporary download and staging files.
- GitHub redirects `/releases/latest` to `/releases/tag/<tag>`. Assets for
  that tag are `<tag>-<target>.tar.gz` and `SHA256SUMS.txt`. The tar member
  is `cadaver-rs` at the root of the archive.

- [ ] Write a test harness using a temporary `HOME`, a tar archive and checksum
  fixture, and stub `uname`, `getconf`, and `curl` commands on `PATH`. Assert
  the three supported platforms request their exact release targets:
  `aarch64-apple-darwin`, `x86_64-apple-darwin`, and
  `x86_64-unknown-linux-gnu`. Verify the installed bytes and executable bit.
  Cover each review case above. Assert that neither failed nor successful
  invocation leaves temporary files in the install directory, and compare
  the file identity across two successful invocations of the same release.
- [ ] Run the harness before adding the hook. Expect failure because the
  template does not exist.
- [ ] Implement the hook. Select the target from `uname` and check
  `getconf GNU_LIBC_VERSION` on Linux. Resolve the tag with curl's effective
  URL and require the exact repository path and a `cadaver-rs-v` tag.
  Match the checksum entry by archive name and verify it with `shasum -a 256`
  or `sha256sum`. Stream only `cadaver-rs` from the archive to a temporary
  file in the destination directory. Set mode `0755`, compare against any
  installed executable, and rename the temporary file if it differs. Reject
  a directory at the destination and clean up temporary files on exit.
- [ ] Add a README note: the hook checks the latest release on each apply,
  lists supported platforms, and installs to `~/.local/bin/cadaver`.
- [ ] Rerun the fixture harness and run `bash -n` and `shellcheck` on the
  rendered hook. Expect all to pass. In a temporary chezmoi source and home,
  run `chezmoi apply` twice with only this hook and confirm that it installs
  the real host archive and does not replace an unchanged binary. Do not run
  the downloaded executable. Run `git diff --check`.
- [ ] Commit the installer, README, and planning docs after verification.
  Include the existing Homebrew removal in `.chezmoidata/packages.yaml`.
