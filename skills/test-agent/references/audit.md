# Audit an environment

## Read the audit

If a list reaches the cap in the tool description, say that the audit is partial.

Report what blocks a launch first:

- No active rule, or no agent bound: customers get no answer.
- `bound_version` is `null`: the rule points at a version that no longer exists.
- `bound_version` is version 0 with `status: 'draft'`: customers get the draft, so each edit is live at once.
- The bound version is older than the latest version in `moveo_list_agent_versions`: tell the user which version customers get.
- A channel is not `active`, or its `status` is not `verified`. For a channel that fails, call `moveo_get_integration_health` and report `health` and `summary`.
- The agent's `last_trained` is null, or its `status` is not `available`.
- A webhook is not `enabled`, but a workflow needs it.

Then report what is stale: a rule or an agent with an old `last_used_at`, and a channel with an old `last_session_at`. List them. Do not delete them in an audit.

The `audit_environment_health` server prompt runs the audit and writes the report.

## Find who changed what

`moveo_list_audit_logs` lists changes, newest first.

- Filter with `agent_id` or `environment_id`, `target_types` (for example `agents`, `workflows`, `intents`, `rules`, `webhooks`), `verb` (`created`, `updated`, `deleted`), and `start_date` and `end_date`.
- `extra.changes` holds each changed field with its value before and after. Secrets are redacted.
- `origin.via: "mcp"` marks a change that came through these tools.
- `total` is always null. Page with `next_cursor`.
- The call needs the `audit_logs.read` permission. If it is refused, tell the user to ask an account admin.
