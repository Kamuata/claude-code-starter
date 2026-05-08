# <Project Name>

> One-line description of what this project does.

## Quick start

```bash
# Install
<your install command>

# Run in dev
<your dev command>

# Test
<your test command>

# Build
<your build command>
```

## Project structure

```
src/        # application code
tests/      # test files
scripts/    # one-off scripts
.claude/    # shared Claude Code config (agents, commands, skills, hooks)
CLAUDE.md   # project instructions for Claude Code
```

## Working with Claude Code

This project is set up for [Claude Code](https://claude.com/claude-code).

- **`CLAUDE.md`** — project-wide instructions. Loaded into every Claude Code conversation in this repo.
- **`.claude/settings.json`** — shared permissions and defaults. Committed.
- **`.claude/settings.local.json`** — your personal overrides. Gitignored.
- **`.claude/agents/`, `commands/`, `skills/`, `hooks/`** — anything you add here is shared with the team via git.

To start a session: `claude` from the repo root.

## Environment

Copy `.env.example` to `.env.local` and fill in the values. Never commit real `.env` files.

## Contributing

<!-- Replace with your contribution flow: branch naming, PR template, review expectations. -->

## License

MIT — see [LICENSE](LICENSE).
