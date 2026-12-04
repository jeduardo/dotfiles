# dotfiles managed by chezmoi

To bootstrap it, run the following script:

```shell
bash <(curl -s https://raw.githubusercontent.com/jeduardo/dotfiles/main/setup.sh)
```

## cadaver

Each `chezmoi apply` checks for the latest `cadaver-rs` release and installs
its verified binary to `~/.local/bin/cadaver`. The hook supports Apple Silicon
macOS, Intel macOS, and x86-64 Linux with glibc. It skips other platforms.
