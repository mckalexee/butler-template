# Butler

Butler is a template for a personal system assistant that runs in a coding agent. You keep one private repository that holds your dotfiles, scripts, skills, and the agent's memory of your system. You open your agent in that folder, and it continues where the last session ended.

The template ships the layout and the rules. It ships no memory, no dotfiles, and no scripts. Your butler fills those in as you work with it.

## Get started

1. Create your own private repository from this template. Your butler stores personal details, so keep the repository private.

   ```bash
   gh repo create butler --template mckalexee/butler-template --private --clone
   ```

   You can also click **Use this template** on GitHub, choose **Private**, and clone the result.

1. Open your agent in the folder.

   ```bash
   cd butler && claude
   ```

1. Ask for anything. On the first run, the agent sees that no owner profile exists and runs a short setup: it checks that the repository is private, learns your machine, asks you a few questions, and offers to track your existing dotfiles.

To run setup again later, ask the agent to run setup again.

## How it works

`AGENTS.md` is the instruction file. It holds the working principles, the memory rules, and the folder conventions. `CLAUDE.md` imports it, so Claude Code and any agent that reads `AGENTS.md`, such as Codex, load the same rules.

The agent keeps the facts it learns about your systems, projects, and people in `memory/`, one Markdown file per topic. At the start of a task, it lists the folder and opens the files whose names match the task. Each time it learns something new, it updates memory, commits, and pushes.

Your preferences for how the agent works and writes don't go in `memory/`. They go in the agent's built-in memory, such as Claude Code's auto memory, or in `AGENTS.md` as rules.

Secrets stay out of the repository, even though it's private. Keep tokens, passwords, and keys in a file outside it, such as `~/.secrets`, and have your shell config load that file.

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

## Make it yours

- To change how your butler behaves, edit `AGENTS.md`. It loads in every session, so keep it short.
- To teach it a repeatable procedure, add a skill in `skills/`.
- To correct a fact, edit or delete the file in `memory/`.

## Platform support

Butler links files with symlinks, so it works on macOS, on Linux, and in the Windows Subsystem for Linux. On native Windows, the agent loads the instructions, but linking dotfiles and skills needs Developer Mode.

## License

MIT. See [LICENSE](LICENSE).
