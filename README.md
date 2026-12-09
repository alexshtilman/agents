# agents

Global Claude Code setup. The `claude/` folder is linked into `~/.claude/`.

## What we did

- Moved every limit Claude Code can enforce out of the prompt into `claude/settings.json`: deny rules for secrets and hook bypasses, ask rules for commits, pushes, deploys, destructive commands, and secret-printing commands, the OS sandbox, plan mode by default, and no commit or PR attribution.
- Rewrote `claude/CLAUDE.md` in English as judgment rules only, without contradictions and without tool names, so it can become `AGENTS.md` later.
- Wrote no custom tools. Bundled git flags, wrapper scripts, and file content such as emoji are left to the commit prompt and the prompt rules.

## Setup

```sh
git clone https://github.com/alexshtilman/agents.git ~/agents
mkdir -p ~/.claude
ln -s ~/agents/claude/settings.json ~/.claude/settings.json
[ -e ~/.claude/CLAUDE.md ] || echo '@~/agents/claude/CLAUDE.md' > ~/.claude/CLAUDE.md
```

Then check `/status`, `/memory`, and `/permissions` in Claude Code. Keep `make`, `npm run`, and scripts off the allow list: an allowed wrapper runs everything inside it without a prompt.
