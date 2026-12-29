# Ionhour agent skills

The Ionhour plugin for Claude: the `ionhour` skill plus the hosted Ionhour MCP server (`https://mcp.ionhour.com`, OAuth sign-in). It covers monitoring (Jobs for cron jobs and workers, Checks for websites and APIs), incidents and on-call alerting, and status pages.

## Install

Claude Code:

```bash
claude plugin marketplace add ionhour/agent-skills
claude plugin install ionhour@ionhour
```

Then run `/mcp` and sign in to `ionhour`. To use only the skill with another agent, see the [install instructions](https://docs.ionhour.com/agents/quickstart#install-the-ionhour-skill).

## Layout

| Path | What |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace `ionhour`, one plugin |
| `plugins/ionhour/.claude-plugin/plugin.json` | Plugin manifest (id `ionhour`, never rename) |
| `plugins/ionhour/.mcp.json` | Remote HTTP MCP server, fixed URL |
| `plugins/ionhour/skills/ionhour/` | The skill: `SKILL.md`, `references/recipes.md`, `references/mcp-tools.md` |

The public `ionhour/agent-skills` repository is a read-only mirror, updated by a sync from Ionhour's own repository. Issues are welcome; pull requests are not merged here.
