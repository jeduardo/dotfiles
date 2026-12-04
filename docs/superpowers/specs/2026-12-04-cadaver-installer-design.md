# Automatic cadaver installer

## Goal

Install the latest stable `jeduardo/cadaver-rs` release at
`~/.local/bin/cadaver` when chezmoi applies the dotfiles. No `sudo`, source
build, or manual install step is required.

## Approaches

- A manual script avoids network requests during `chezmoi apply`. The user
  chose automatic installation instead.
- A `run_onchange_` script runs only when its contents change. It would
  miss new upstream releases when the dotfiles are unchanged.
- A `run_after_` script checks GitHub on each apply. Use this approach so
  new releases install without changes to the dotfiles.

## Behavior

- Support Apple Silicon macOS, Intel macOS, and x86-64 glibc Linux. Skip
  other platforms without downloading anything.
- Resolve the latest release tag once. Download the platform archive and
  `SHA256SUMS.txt` from that tag, then verify the archive before extracting
  only the `cadaver-rs` binary.
- Stage the executable beside its destination and replace it only after
  verification and extraction succeed. Leave an identical executable
  alone. An unavailable download, missing checksum, or failed check must
  leave any installed binary untouched.
- Use shell and standard host utilities. Do not execute the downloaded
  binary during installation. Include the existing removal of Homebrew's
  `cadaver` from the macOS package list. Leave other package lists alone.
