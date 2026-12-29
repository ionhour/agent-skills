# Ionhour MCP tools

Every tool the hosted Ionhour MCP server exposes, by domain. **Access**: `read` tools work for any role; `write` tools need a role that may change that resource (member or admin); `api key only` tools are not granted to signed-in connector sessions. Your client only lists the tools your connection may call, and the live schemas are authoritative.


## Workspace

| Tool | Access | Purpose |
| --- | --- | --- |
| `get_workspace` | read | Workspace info: name, plan, creation date, the plan's resource limits, and current usage. |
| `whoami` | read | Who you are signed in as: workspace, user, permission level. |
| `get_workspace_summary` | read | High-level workspace snapshot: project count, monitors grouped by status (Jobs = inbound heartbeats, Checks = outbound probes), and active incident count. |
| `get_workspace_reliability` | read | Workspace-wide reliability: overall uptime (time-weighted, incident-based — each monitor weighted by how long it existed in the window), incident count, and MTTR over a time range. |
| `list_team_members` | read | List workspace team members with their roles and join dates. |
| `list_invitations` | read | List pending workspace invitations. |
| `send_invitation` | api key only | Send workspace invitations to one or more email addresses. Only member or viewer roles can be assigned via chat. |
| `revoke_invitation` | api key only | Revoke (cancel) a pending workspace invitation so its link can no longer be accepted. |
| `get_resource_audit_history` | read | Audit history for a resource or the workspace — answers "why" questions (why paused, who deleted or changed something). Returns actor, time, and source. |

## Projects

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_projects` | read | List projects in the workspace. Use to resolve a project name to its id before creating checks/jobs or status-page components. Paged. |
| `create_project` | write | Create a project (a container grouping related checks and jobs). Returns the new project id. |
| `update_project` | write | Rename a project or change its environment. Only the fields you pass are changed. |
| `delete_project` | write | Soft-delete a project with its checks and jobs. Restorable via restore_project, but signals and incident history are permanently purged and NOT recovered. |
| `list_deleted_projects` | read | List soft-deleted projects that can be restored with restore_project. |
| `restore_project` | write | Restore a soft-deleted project (undo delete_project). |

## Checks (outbound probes)

| Tool | Access | Purpose |
| --- | --- | --- |
| `create_check` | write | Create an outbound check: Ionhour probes a target on a schedule and alerts when it fails. |
| `update_check` | write | Update a check; only the fields you pass change. |
| `run_check_probe` | write | Run an on-demand probe for an outbound check ("test this check now"). |
| `list_checks` | read | List checks in workspace (project- or dependency-anchored), optionally filtered by project. Paged. |
| `list_checks_by_status` | read | List checks in a given status. |
| `get_check_status` | read | Get detailed check status with recent signals. Provide either checkId or token. |
| `get_check` | read | Full STORED configuration of a check: schedule, grace period, alerting (downSeverity, lateSeverity, muteNotifications) and — for outbound probes — the checkType, the human-readable target, every persisted HTTP option and |
| `list_regions` | read | List the probe regions available for outbound checks (id, display name, flag) plus the default region set. |
| `find_check_by_name` | read | Find checks by name; resolve a name to its id. |
| `get_check_uptime` | read | Uptime percentage for a check over a window, with daily buckets. |
| `get_check_response_time` | read | Response-time trend for a check. |
| `get_check_integration_guide` | read | Integration guide for a check: ping URL and code examples. Use when the user asks how to integrate, set up, or send signals to a check. |
| `pause_check` | write | Pause a check (stops monitoring). Provide either checkId or token. |
| `resume_check` | write | Resume a paused check. Provide either checkId or token. |
| `delete_check` | write | Soft-delete a check. Config and ping token are restorable via restore_check, but signals and incident history are permanently purged and NOT recovered. |
| `list_deleted_checks` | read | List soft-deleted checks that can be restored with restore_check. Restore recovers only config and token — purged signals and incidents are not recoverable. |
| `restore_check` | write | Restore a soft-deleted check (undo delete_check). |

## Jobs (inbound heartbeats)

| Tool | Access | Purpose |
| --- | --- | --- |
| `register_job` | write | Create a Job; returns its id, token and ping URL. |
| `update_job` | write | Update a Job (inbound heartbeat monitor): rename it, or change its schedule interval / grace period. |
| `list_jobs` | read | List Jobs (inbound heartbeat monitors) in the workspace, optionally filtered by project. Paged. |
| `get_job_status` | read | Get detailed Job status with recent signals. Provide either jobId or token. |
| `find_job_by_name` | read | Find Jobs by name — resolve a mentioned Job name to its ID before other tools. Returns matches with status and schedule. Paged. |
| `get_job_uptime` | read | Time-weighted, incident-based uptime percentage for a Job over a time range, with daily buckets and lastSuccessSignalAt. |
| `get_job_integration_guide` | read | Integration guide for a Job (inbound heartbeat monitor): ping URL and code examples. Use when the user asks how to send heartbeats or set up a Job. |
| `pause_job` | write | Pause a Job (stops monitoring). Provide either jobId or token. |
| `resume_job` | write | Resume a paused Job. Provide either jobId or token. |
| `delete_job` | write | Soft-delete a Job (inbound heartbeat monitor). |
| `list_deleted_jobs` | read | List soft-deleted Jobs (inbound heartbeat monitors) that can be restored with restore_job. |
| `restore_job` | write | Restore a soft-deleted Job (undo delete_job). |

## Signals

| Tool | Access | Purpose |
| --- | --- | --- |
| `send_heartbeat` | api key only | Send a heartbeat (success) signal to a check or job. |
| `send_failure_signal` | api key only | Send a failure signal to a check or job (drives it DOWN and opens an incident). |
| `list_signals` | api key only | List recent signals for a check or job. |

## Incidents

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_incidents` | read | List incidents in the workspace, optionally filtered by state. Paged. |
| `search_incidents` | read | Search incidents by state, text or period. |
| `get_incident` | read | Get details for a specific incident. |
| `get_incident_timeline` | read | Incident and signal history for a check or job. |
| `diagnose_incident` | read | Root-cause hypothesis for an incident, where the workspace has AI diagnosis enabled. Another AI model writes it: Ionhour sends the incident's details through OpenRouter to Claude by Anthropic. |
| `acknowledge_incident` | write | Acknowledge an active incident. |
| `resolve_incident` | write | Manually resolve an incident. |
| `create_incident` | write | Create a manual incident. |
| `add_incident_note` | write | Add a note to an incident. |
| `update_incident` | write | Edit an incident's title or summary. |
| `set_incident_severity` | write | Set an incident's severity. |
| `reopen_incident` | write | Reopen a resolved incident, moving it back to active. Only a resolved incident can be reopened. |
| `publish_incident_to_status_page` | write | Publish an incident to a status page as a public, incident-linked announcement. |
| `create_incident_update` | write | Post a stakeholder update to an incident. |
| `publish_incident_update` | write | Publish an incident update to its status page. |

## Dependencies

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_dependencies` | read | List external dependencies in the workspace, optionally filtered by category. |
| `get_dependency` | read | Get details of a specific dependency. |
| `create_dependency` | write | Register an external dependency. |
| `update_dependency_status` | write | Set a dependency's status. |
| `delete_dependency` | write | Soft-delete an external dependency (linked checks stop tracking it). |
| `list_deleted_dependencies` | read | List soft-deleted dependencies that can be restored with restore_dependency. |
| `restore_dependency` | write | Restore a soft-deleted dependency (undo delete_dependency). Brings back only the dependency record — its health monitors and incidents are not recovered. |

## Deployments

| Tool | Access | Purpose |
| --- | --- | --- |
| `create_deployment` | write | Start a deployment window. Can auto-pause associated checks. |
| `end_deployment` | write | End an active deployment. Resumes the checks it paused, except those that another active deployment still pauses. |
| `list_deployments` | read | List deployment windows for a project, optionally filtered by status. |

## Status pages

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_status_pages` | read | List status pages. |
| `create_status_page` | write | Create a status page. The slug forms the public URL (returned as `url`). Starts empty — add rows with add_status_page_component. |
| `create_announcement` | write | Post a status update announcement to a status page. |
| `delete_announcement` | write | Permanently delete an announcement from its status page. This action cannot be undone. |

## Alert channels

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_alert_channels` | read | List alert channels in the workspace, optionally filtered by type (email, slack, webhook). |
| `get_alert_routing` | read | How alerts actually route to channels: the workspace routing policies (rules match on check STATUS plus optional project/check scopes — severity is NOT a match dimension), each rule's actions, the no-match fallback (ALL |
| `create_alert_channel` | write | Create an alert channel (email or webhook). |
| `update_alert_channel` | write | Update an alert channel's name or enabled state. |
| `delete_alert_channel` | write | Soft-delete an alert channel — escalation steps using it stop firing. Restorable via restore_alert_channel with recipients intact. |
| `list_deleted_alert_channels` | read | List soft-deleted alert channels that can be restored with restore_alert_channel. A restored channel keeps its recipients and resumes dispatching. |
| `restore_alert_channel` | write | Restore a soft-deleted alert channel (undo delete_alert_channel). Recipients return intact, dispatching resumes, and escalation steps using it work again. |

## Escalation (on-call routing)

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_escalation_rules` | read | Deprecated alias; use get_escalation_policy. |
| `create_escalation_rule` | write | Deprecated alias; use add_escalation_step. |
| `update_escalation_rule` | write | Deprecated alias; use update_escalation_step. |
| `delete_escalation_rule` | write | Deprecated alias; use remove_escalation_step. |
| `get_escalation_policy` | read | Get the escalation policy a project's alert routes lead to: ordered steps with delay minutes and who each step pages (alert channel, person, on-call schedule or team), any further policy of the project, and the other projects that use it. |
| `add_escalation_step` | write | Add a step to the escalation policy that pages for a project (creates the policy and its alert route if there is none). A step has a delay and alert-channel targets. Needs a policyId when several policies page for the project. |
| `update_escalation_step` | write | Update a step in an escalation policy that pages for a project (delay or position). Applies to every project that uses the policy. |
| `remove_escalation_step` | write | Remove a step from an escalation policy that pages for a project. Removing the last step deletes the policy, and is refused while other projects use it. |

## Status pages

| Tool | Access | Purpose |
| --- | --- | --- |
| `list_status_page_components` | read | List a status page's components (rows) in display order. |
| `get_status_page_preview` | read | The RENDERED state of a status page, exactly as the public page shows it: overall status, every row with its live status and uptimePct (null = no uptime bar renders, e.g. |
| `add_status_page_component` | write | Add one row to a status page, linked to EXACTLY ONE of checkId (outbound probe), jobId (inbound heartbeat), projectId, or dependencyId. |
| `update_status_page_component` | write | Edit a status page component in place (name, description, groupName, enabled, showUptimeBar, position, projectDisplayMode). |
| `reorder_status_page_components` | write | Set a status page's component display order. Pass the FULL ordered list of component ids (position = array index); omitted ids collide. |
| `delete_status_page_component` | write | Permanently remove one row from a status page (componentId must belong to statusPageId). |
| `update_status_page` | write | Update a status page itself (not its rows). |
| `delete_status_page` | write | Delete a status page along with its components and announcements. |
| `list_deleted_status_pages` | read | List soft-deleted status pages that can be restored with restore_status_page. |
| `restore_status_page` | write | Restore a soft-deleted status page (undo delete_status_page). |
