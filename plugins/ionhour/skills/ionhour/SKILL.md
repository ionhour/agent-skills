---
name: ionhour
description: Work on Ionhour uptime monitoring, incidents, on-call alerting and status pages for a human through the Ionhour MCP server. Onboard a project, connect a workspace, audit coverage, add monitoring for cron jobs, workers and scheduled tasks (Jobs, inbound heartbeats) or websites, APIs, DNS, TCP and TLS endpoints (Checks, outbound probes), investigate an incident, report uptime and reliability, change configuration, run a deployment window, route alerts to email or webhook channels through escalation policies, and post status page updates. Use when the human mentions Ionhour, a ping URL on signal.ionhour.com, a heartbeat token, asks whether their jobs or endpoints are monitored, why an incident opened, who gets alerted, or what their status page shows, or when you add a scheduled job to a repository that already reports to Ionhour.
license: MIT
metadata:
  version: "1.0.2"
  homepage: https://docs.ionhour.com/agents/quickstart
---

# Ionhour

Ionhour is an uptime monitoring and incident management platform: monitors, incidents, on-call escalation and public status pages. This skill tells you which recipe fits the human's request, which Ionhour MCP tools to call, what to ask before changing anything, and how to report the result.

The full recipes are in `references/recipes.md`. The tool list, grouped by domain, is in `references/mcp-tools.md`. The live tool schemas your client shows are authoritative when they differ from either file.

## The two kinds of monitor

| Monitor | Direction | Create with | Manage with |
| --- | --- | --- | --- |
| **Job** | Inbound heartbeat. A cron job, worker or scheduled script pings Ionhour; the Job turns late, then down, when pings stop. | `register_job` (returns the ping URL and token) | `list_jobs`, `find_job_by_name`, `get_job_status`, `get_job_uptime`, `update_job`, `pause_job` |
| **Check** | Outbound probe. Ionhour calls an HTTP URL, DNS name, TCP port or TLS certificate on a schedule. | `create_check` | `list_checks`, `find_check_by_name`, `get_check`, `get_check_status`, `get_check_uptime`, `run_check_probe`, `update_check` |

Jobs and Checks are separate entities with separate ids and separate tools. Never pass a job id to a `*_check` tool or the reverse. Projects group monitors. A monitor moves `NEW → OK → LATE → DOWN → OK` (or `PAUSED`), and an incident opens when it goes late or down, then is acknowledged and resolved.

## When to use

- The human names Ionhour, a ping URL on `signal.ionhour.com`, or the Ionhour MCP server.
- They ask whether their scheduled jobs, workers or endpoints are monitored.
- They ask why something is failing, why an incident opened, or who was alerted.
- They want to change a monitor, an alert destination, an escalation policy or a status page.
- You are adding a scheduled job or worker to a repository that already reports to Ionhour: offer to register a Job for it.

## Start with the human's request

| The human wants to… | Recipe in `references/recipes.md` | Complete when… |
| --- | --- | --- |
| Set up monitoring for a project | Onboard a project | Every approved resource is verified, or configured but unverified with the remaining step named |
| Connect Ionhour | Connect Ionhour | A read-only call succeeds against the workspace the human confirms |
| Understand current coverage | Audit monitoring | Covered, Gaps, Uncertain and Recommended next change, each with evidence |
| Monitor a workload or endpoint | Add monitoring | Ionhour observed a real heartbeat (Job) or a real probe (Check) |
| Route alerts to on-call | Connect an alert channel | The channel is enabled and on a step of the project's escalation policy |
| Understand an incident | Investigate an incident | Evidence, likely cause and next action reported; nothing changed |
| Uptime, reliability, trends | Query reliability | Numbers reported with the window and the monitors they cover |
| Modify a resource | Change configuration | The change is saved and read back; unrelated fields intact |
| Ship without false alerts | Safe deployment | Window opened, ended, and monitors healthy afterwards |
| Tell customers what is happening | Communicate on a status page | The approved announcement shows in `get_status_page_preview` |

Do only what the request needs. An audit is not an implementation, a diagnosis is not a fix, and a broad question ("what should we monitor?") does not authorize writes. Onboarding gets its authority from the human approving one proposal.

## Rules for every recipe

- `tool_name({...})` in the references means an MCP call, not a shell command.
- Discover before you write. Resolve names to ids with `find_job_by_name`, `find_check_by_name` and `list_projects`, and reuse what exists instead of creating duplicates.
- Ask first before creating a public status page, an announcement, an incident, an alert destination, or before any delete, pause or bulk change. Many deletes are soft and have a `restore_*` tool, but signal and incident history removed with a job or check is not recovered.
- MCP is the control plane, not the telemetry path. A Job is verified only by a heartbeat from the real runtime to its ping URL (`https://signal.ionhour.com/api/signals/ping/<token>`, plus `/fail` and `/start`). Do not ping from your own session and call the job monitored.
- The ping URL contains the job's token, which is its only credential. Put it in the runtime's environment or secret store; keep it out of chat, logs and committed files.
- Never ask the human to paste an API key, token or password into the conversation.
- The connection acts with the signed-in person's current role in one workspace, capped at admin. A `forbidden` or scope error means that role or grant does not allow the action: report it, do not work around it.
- A plan-limit error ("Your plan allows a maximum of …") is final: stop, quote it, and point the human to **Workspace → Billing**. Call `get_workspace` first before creating several resources; it returns the plan's limits and current usage.
- On HTTP 429, wait for `Retry-After` and retry once.
- List tools are paged. When a result says there are more rows, request the next `page`.
- Report one of three outcomes: `verified`, `configured but unverified`, or `blocked`. Creating a monitor is not verification.

## Connect Ionhour

1. If Ionhour tools are already available, call `whoami({})` and `get_workspace({})` and confirm the workspace name with the human before any write.
2. If not, the Ionhour connector needs to be signed in. In Claude Code, run `/mcp`, pick `ionhour` and sign in in the browser. In Claude.ai, Claude Desktop or Cowork, open the Ionhour connector and choose Connect. The human picks the workspace on the Ionhour consent page; one connection is bound to one workspace.
3. If the client cannot reach `https://mcp.ionhour.com` at all, report `blocked` and continue any repository-only work. Do not fall back to a key pasted in chat.

## On-call coverage

Alerts reach people through each project's **escalation policy**: ordered steps, each with a delay and who it pages: alert channels, people, on-call schedules or teams. Over MCP you can:

- read it with `get_escalation_policy` and the routing rules with `get_alert_routing`;
- create `email` and `webhook` channels with `create_alert_channel`, and attach them with `add_escalation_step`, `update_escalation_step` and `remove_escalation_step`;
- `acknowledge_incident`, `add_incident_note`, `resolve_incident` and `reopen_incident` during a response.

On-call schedules, teams, rotations and overrides, maintenance windows, routing-rule edits, and Slack, Discord, Microsoft Teams, Telegram, SMS or PagerDuty channels are set up by the human in the Ionhour dashboard. Say so; do not claim you can see who is on call. `list_team_members` lists workspace members and their roles, not on-call shifts.

## Status pages

A status page has rows (components), each linked to exactly one check, job, project or dependency. Create with `create_status_page`, add rows with `add_status_page_component`, and always read the public rendering with `get_status_page_preview`. Incident communication uses `publish_incident_to_status_page`, then `create_incident_update` and `publish_incident_update`; planned notices use `create_announcement`. Everything published is customer-visible: get approval for the page, the wording and the impact first. Custom domains and password protection are dashboard settings.

## Deployments pause Checks, not Jobs

`create_deployment` opens a window for a project and pauses that project's Checks; `end_deployment` resumes them. Jobs keep their schedule during the window. If a job will miss its heartbeat during the release, ask whether to `pause_job` it and `resume_job` afterwards. Never leave a window open without the human's agreement.

## Not over MCP

- Sending real heartbeats: that is the runtime's job (an HTTP request or an SDK call to the ping URL). `send_heartbeat`, `send_failure_signal` and `list_signals` are not available to signed-in connector sessions.
- Inviting or removing people.
- On-call schedules, teams, maintenance windows and the channel types listed above.

## Report the outcome

```text
Result: verified | configured but unverified | blocked
Resources reused, created or changed:
Runtime or probe integration:
Verification evidence:
Effective alert recipients:
Secrets handled:
Rollback:
Remaining human step:
```

Use `verified` only when Ionhour itself observed the path the human asked about: a heartbeat from the real runtime, or a real probe result.

## References

- `references/recipes.md`: the full recipes, with example calls.
- `references/mcp-tools.md`: every Ionhour MCP tool by domain, and whether it needs a read or write grant.
- Documentation index: https://ionhour.com/llms.txt
