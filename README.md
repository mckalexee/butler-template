# Butler

Butler is a template repository for a personal assistant that runs in a coding agent such as Claude Code. The agent records what it learns about your machine, tools, and projects as Markdown files in `memory/`, and it reads the relevant files before each task. The repository also tracks your dotfiles, scripts, and agent skills.

The template contains the instruction file, a first-run setup procedure, and the folder layout. The `memory/`, `dotfiles/`, `scripts/`, and `skills/` folders start empty.

## Set up

1. Create a private repository from this template. Memory files hold details about you and your machine, so the repository must be private.

   ```bash
   gh repo create butler --template mckalexee/butler-template --private --clone
   ```

   Alternatively, click **Use this template** on GitHub, select **Private**, and clone the new repository.

1. Open your agent in the folder.

   ```bash
   cd butler && claude
   ```

1. Send any request. Because no owner profile exists yet, the agent follows `SETUP.md` first. It checks that the repository is private, checks your operating system, shell, and git setup, asks you a few questions, and offers to track your existing dotfiles.

To repeat setup later, ask the agent to run it again.

## Instructions

`AGENTS.md` is the instruction file. It holds the working principles, the memory rules, and the folder conventions. `CLAUDE.md` contains one line that imports `AGENTS.md`, so Claude Code and agents that read `AGENTS.md` directly, such as Codex, load the same rules.

To change how the agent behaves, edit `AGENTS.md`. The agent loads the whole file in every session, so a long file uses context in every session. To give the agent a repeatable procedure, add a skill in `skills/`.

## Memory

The agent stores facts about your systems, tools, projects, and people in `memory/`, with one Markdown file per topic. Before each task, it lists the folder and opens the files whose names match the task. When it learns a new fact, it updates the file, commits, and pushes.

Because memory is tracked in git, every session reads the same files, and you can run several sessions at the same time. If another session pushed first, the agent rebases onto that commit and pushes again.

To correct a fact, edit or delete the file in `memory/`, or ask the agent to.

Preferences for how the agent works and writes don't go in `memory/`. They go in the agent's built-in memory, such as Claude Code's auto memory, or in `AGENTS.md` as rules.

## Secrets

Don't put secrets in the repository, even though it's private. Keep tokens, passwords, and keys in a file outside the repository, such as `~/.secrets`, and load that file from your shell config.

## Layout

| Path | Purpose |
|---|---|
| `AGENTS.md` | Instructions that the agent loads in every session |
| `CLAUDE.md` | One line that imports `AGENTS.md` for Claude Code |
| `SETUP.md` | First-run setup that the agent follows |
| `memory/` | The agent's knowledge files |
| `dotfiles/` | Your real config files; symlinks in your home folder point here |
| `scripts/` | Scripts the agent writes for you |
| `bin/` | Commands on your `PATH` |
| `skills/` | Agent skills, linked into your agents' user-level folders |
| `agents/` | Subagent definitions, linked the same way |
| `output/` | Scratch space, ignored by git |

## Platform support

Butler links files with symlinks, so it works on macOS, on Linux, and in the Windows Subsystem for Linux. On native Windows, the agent loads the instructions, but linking dotfiles and skills needs Developer Mode.

## License

MIT. See [LICENSE](LICENSE).
