# Keep piped bat output plain

## Intent

Keep syntax highlighting for interactive `bat` and `cat` output, while avoiding
ANSI color codes when their output is piped or redirected.

## Scope

The `bat` function in `dot_zshrc` forces `--color=always`. Since `cat` aliases
that function, it has the same behavior. `kubecolor` sets a theme but does not
force color output, so it is out of scope.

## Approaches

- Detect whether stdout is a terminal and use `--color=always` or
  `--color=never`. This preserves the current terminal appearance and keeps
  piped output plain. **Selected.**
- Remove forced color. This avoids escape codes in pipes but loses the current
  highlighting in terminals.
- Keep forced color and strip ANSI codes later. This adds work to consumers and
  does not prevent codes from reaching redirected files.

## Constraints and non-goals

Keep the existing theme, paging, and plain style options. Do not change
`kubecolor` or other commands that already decide color based on the output
terminal.

## Validation

Check the edited function's syntax and confirm the selected color option is
`always` for a terminal and `never` for a pipe.
