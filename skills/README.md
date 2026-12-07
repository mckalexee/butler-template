# skills

This folder holds agent skills. A skill is a folder with a `SKILL.md` file that starts with `name` and `description` frontmatter, plus any scripts and references the skill needs. The agent loads a skill when a task matches its description.

## Add a skill

1. Create `skills/<name>/SKILL.md`.
1. Symlink the skill folder into the user-level skills folder of each agent the owner uses. The skill then loads in every project, not only in this repository.

   | Agent | User-level skills folder |
   |---|---|
   | Claude Code | `~/.claude/skills/<name>` |
   | Codex | `~/.agents/skills/<name>` |

1. Record the symlink in `memory/system-setup.md`.

## Conventions

- Keep the source here. Don't copy a skill into a project-level skills folder in this repository, because the agent would then load it twice.
- Write the description so that it says when to use the skill, not only what the skill does.
