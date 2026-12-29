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

## Try it

- "What is down right now?"
- "What was the uptime of our checks over the last 30 days?"
- "Who gets alerted if the API check goes down?"
- "Look at this repository and tell me which jobs have no monitoring."

## What Claude can do in your name

Once you sign in, the server's tools act on the workspace you picked, within your role there. Viewers get read-only access. Besides reading your monitors, incidents and status pages, the tools can:

- **Send.** Creating, reopening or resolving an incident, or changing its severity, can alert your team through the channels in your workspace, such as email, Slack, SMS or phone calls. Announcements on a public status page are emailed to its subscribers.
- **Ask another AI model.** The `diagnose_incident` tool is not answered by the Claude you are talking to. Where your workspace has AI diagnosis enabled, Ionhour sends the details of the incident and of related past incidents to OpenRouter, which passes them to Claude, a model by Anthropic. That model writes the diagnosis you read.
- **Publish.** Create and change status pages, make them public or private, and post announcements and incident updates that anyone can read.
- **Delete.** Projects, jobs, checks, dependencies, alert channels and status pages can be deleted, and restored later. Deleting a job or check, or a project that contains them, erases their signal history for good. Deleted announcements, status page rows and escalation steps cannot be restored.
- **Change monitoring and who gets alerted.** Add, edit, pause and resume jobs and checks, start a deployment window that pauses checks, and add, edit or delete alert channels and escalation steps.

With this sign-in, the tools cannot make payments, change your plan, invite or remove people, or change anyone's role. You can revoke Claude's access at any time in the Ionhour dashboard, under Workspace settings.

## Privacy and support

Ionhour handles data under its privacy policy (https://ionhour.com/privacy) and terms (https://ionhour.com/terms). Documentation: https://docs.ionhour.com/agents/quickstart. Support: https://ionhour.com/contact.
