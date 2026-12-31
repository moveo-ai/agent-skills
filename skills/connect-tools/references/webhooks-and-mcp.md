# Webhooks and MCP servers

## Webhook types

| `type` | Runs |
|---|---|
| `action` | In a workflow, from a `webhook` action |
| `pre_message`, `post_message`, `first_message`, `log_message` | Automatically, at that point of each conversation |
| `auth_validation` | In an authentication step, to validate an answer of the customer |
| `auth_pre_enter` | In an authentication step, before the step starts |

A workflow write fails if an authentication step names a webhook of another type.

## Voice interruption

`interruption_mode` on a webhook, and in the `tool_settings` of an MCP tool, applies to voice calls only:

- `allow`: the caller can talk over the call.
- `disable_during_tool`: the caller cannot interrupt while the call runs.
- `disable_during_tool_and_turn`: the caller also cannot interrupt the reply that follows. Use it for a call that changes data.

`pre_tool_speech` in `tool_settings` decides if the agent speaks before an MCP tool call.

```json
{
  "agent_id": "<agent id>",
  "mcp_id": "<mcp id>",
  "tool_settings": {
    "get_balance": { "require_authentication": true },
    "cancel_order": { "require_authentication": true, "interruption_mode": "disable_during_tool_and_turn", "pre_tool_speech": "force" }
  }
}
```

## Rotate a header or a token

- Webhook `headers` replace the whole list, values too. To change one header, read the webhook with `include_secrets: true` and send every header again.
- MCP `headers` change only the names that you send, and `remove_headers` deletes one. Never send the stored values again.
- `headers` cannot change on an MCP server that signs in with OAuth. Use the Moveo.AI dashboard.

## Delete

- A delete cannot be undone.
- A webhook that a workflow uses cannot be deleted. Remove the workflow step first.
- An MCP server that the agent used in the last 7 days cannot be deleted here.

## MCP tool list

- `moveo_get_agent_mcp` lists only the tools that are on.
- `enabled_tools` cannot go in the same call as `url`, `headers` or `remove_headers`. It can go with `is_active`.
- `moveo_sync_agent_mcp` with `force: true` makes Moveo.AI verify the server again.
