# Ionhour plugin

Ionhour is uptime monitoring and incident management: heartbeat monitoring for cron jobs and workers, outbound checks for websites and APIs, incidents with on-call escalation, and public status pages. This plugin adds two things to Claude:

- **The `ionhour` skill**: recipes that tell Claude how to onboard a project, audit coverage, add monitoring, investigate incidents, report uptime, route alerts to on-call, run a deployment window and post status page updates, and what to ask you before changing anything.
- **The Ionhour MCP server** at `https://mcp.ionhour.com`, a remote server. Nothing runs on your machine and no API key is stored in the plugin.

## Install

In Claude Code:

```text
/plugin install ionhour --marketplace ionhour/agent-skills
```

## Connect

After installing, sign in with your Ionhour account. In Claude Code run `/mcp`, select `ionhour` and finish the browser sign-in. In Claude.ai, Claude Desktop or Cowork open the Ionhour connector and choose Connect. On the consent page you pick one workspace; Claude acts with your role there, capped at admin.

## Privacy and support

Ionhour handles data under its privacy policy (https://ionhour.com/privacy) and terms (https://ionhour.com/terms). Documentation: https://docs.ionhour.com/agents/quickstart. Support: https://ionhour.com/contact.
