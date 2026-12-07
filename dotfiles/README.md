# dotfiles

This folder holds the owner's real config files. A symlink in the home folder points to each one, so this repository is the source of truth for shell, git, and tool configuration.

## Add a dotfile

1. Check the file for secrets. Tokens, passwords, and keys don't belong in a tracked file. If the file contains one, move the secret out before you continue.
1. Move the file into this folder. Drop the leading dot from the name, so `~/.zshrc` becomes `dotfiles/zshrc`.
1. Create a symlink from the original path to the file here.
1. Record the symlink in `memory/system-setup.md`.

## Conventions

- Edit the file here, never through a copy in the home folder.
- Keep secrets in a file outside this repository, such as `~/.secrets`, that the tracked shell config sources.
- Keep machine-specific settings in a file outside this repository that the tracked file loads, such as `~/.gitconfig.local`.
