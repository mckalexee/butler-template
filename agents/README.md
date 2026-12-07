# agents

This folder holds subagent definitions: one Markdown file per subagent, with frontmatter that names it and says when to use it.

## Add a subagent

1. Create `agents/<name>.md` in the format that the owner's agent expects.
1. Symlink the file into the agent's user-level agents folder. For Claude Code, that folder is `~/.claude/agents/`.
1. Record the symlink in `memory/system-setup.md`.

## Conventions

- Keep the source here, and link it at user level so that the subagent is available in every project.
- If the owner runs more than one agent config folder, link the file into each one.
