# bin

This folder holds commands that the owner runs by name. For that to work, the owner's shell config adds this folder to `PATH`.

## Conventions

- Make each file executable, and name it the way the owner types it, with no file extension.
- Keep each command self-contained. Supporting files belong in `scripts/`.
- When you add a command, record what it does in the matching memory file.
