# Setup

This file is for the agent. Follow it when `memory/owner-profile.md` doesn't exist, or when the owner asks you to run setup again.

Setup makes this copy the owner's own. Work through the steps in order. Ask one question at a time, and use your question tool if you have one. Change nothing outside this repository without the owner's yes for that change.

## 1. Confirm the repository is the owner's private copy

Your memory will hold personal details about the owner and their machine, so this repository must be private and theirs.

1. Run `git remote get-url origin`.
1. If the GitHub CLI is installed, run `gh repo view --json visibility,viewerPermission`.
1. Compare the result with these cases:
   - **No `origin`, or the owner can't push to it.** The owner cloned the template directly. Offer to create a private repository for them and set it as `origin`.
   - **The repository is public.** Tell the owner, and ask them to make it private before you save anything personal.
   - **You can't check.** Ask the owner to confirm that the repository is private and theirs.

Don't push until this step passes.

## 2. Learn the machine

Check these yourself. Don't ask the owner for facts you can read.

- The operating system and version, the shell, and the package manager.
- The git identity and whether git can reach `origin`.
- Which agent config folders exist, for example `~/.claude` or `~/.codex`.

Check named paths only. Don't search the home folder.

## 3. Interview the owner

Ask about these topics:

1. What to call them, and what they do.
1. What they want a system assistant for. Ask for two or three real tasks.
1. How they like answers: short or detailed, and anything that annoys them.
1. What you must never do without asking, beyond the rules in `AGENTS.md`.
1. Which agents they use, so that you know where to link skills.

## 4. Offer to adopt dotfiles

Ask whether the owner wants this repository to track their existing config files, such as the shell and git configuration. For each file they choose:

1. Read the file and check it for secrets. If it contains a token, a password, or a key, stop and agree with the owner on a file outside this repository to hold the secret, such as `~/.secrets`.
1. Tell the owner the two commands you plan to run, and wait for a yes.
1. Move the file into `dotfiles/`, and create a symlink from the original path to the new location.
1. Confirm that the symlink resolves and that the shell or tool still loads the file.

If the owner wants commands in `bin/` to run by name, offer to add `bin/` to their `PATH` in the shell config.

On native Windows, symlinks need Developer Mode or the Windows Subsystem for Linux. If neither is available, skip this step and tell the owner why.

## 5. Write the first memory files

Write only what you verified or what the owner told you.

- `memory/owner-profile.md`: who the owner is and what they use you for.
- `memory/system-setup.md`: the operating system, shell, and package manager, every symlink you created with its target, and where secrets live.

Keep the owner's working preferences out of `memory/`. These are the interview answers about how they like answers and what you must never do without asking. Save them in your built-in memory. If you have no built-in memory, add them to `AGENTS.md` as rules, with the owner's yes.

## 6. Commit and report

1. Commit the changes, and push if step 1 passed.
1. Tell the owner what is set up, what you skipped, and which of their real tasks you can start on now.

## Link this repository on a new machine

When the owner clones their repository on another machine, `memory/system-setup.md` lists the symlinks to recreate. Recreate each one with the owner's approval, then record the new machine in memory.
