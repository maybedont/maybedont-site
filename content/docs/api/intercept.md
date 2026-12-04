---
title: Intercept
weight: 3
---

The intercept endpoint is the integration point for agent hook scripts — [Claude Code hooks](https://docs.anthropic.com/en/docs/claude-code/hooks), Gemini CLI hooks, and any agent framework that supports pre/post-execution interceptors. It accepts a tool call event, evaluates it against the same policy engines used by the MCP gateway, and returns a structured verdict the hook script can act on. This aligns with [SEP-1763](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1763) and the [experimental-ext-interceptors](https://github.com/modelcontextprotocol/experimental-ext-interceptors) proposal for standardized tool-call interception.

## Endpoint

```
POST /api/v1/intercept
```

This endpoint is available when the gateway is running in `http` or `sse` mode and `intercept.enabled` is `true` (the default). It uses the same [CEL](/docs/policies/cel-policies/) and [AI](/docs/policies/ai-policies/) policy engines as the [MCP gateway](/docs/mcp-gateway/).

## Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Content-Type` | Yes | Must be `application/json` |
| `X-Maybe-Dont-Client-ID` | No | Client identifier for audit attribution |
| `X-Request-ID` | No | Per-request tracing ID (generated if missing) |

## Request Body

```json
{
  "event": "tools/call",
  "phase": "request",
  "payload": {
    "name": "Bash",
    "arguments": {
      "command": "rm -rf /"
    }
  },
  "context": {
    "sessionId": "session-abc123",
    "traceId": "trace-def456",
    "principal": {
      "type": "agent",
      "id": "claude-code-v1"
    }
  }
}
```

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `event` | Yes | string | The event type. Only `tools/call` is supported |
| `phase` | Yes | string | `request` to validate before execution, `response` to validate after |
| `payload.name` | Yes | string | Name of the tool being called (e.g., `Bash`, `Read`, `Write`) |
| `payload.arguments` | No | object | Structured arguments passed to the tool. For a shell tool, the command line is read from `arguments.command` |
| `payload.result` | Response phase | object | Tool output, as `{"content": [{"type": "text", "text": "..."}]}`. Required when `phase` is `response`. Only `text` items are validated |
| `context.sessionId` | No | string | Session identifier, recorded as `upstream_request.session_id` in the audit log |
| `context.traceId` | No | string | Trace identifier, recorded as `upstream_request.external_id` in the audit log |
| `context.principal` | No | object | Identity of the actor, with `type` and `id` fields. `id` is recorded as `upstream_request.client_id` when the `X-Maybe-Dont-Client-ID` header isn't sent |
| `config.working_directory` | No | string | Working directory of a shell command. Recorded as `cli.working_directory` in the audit log |

### Shell Tools

When `payload.name` is one of the configured [`shell_tool_names`](#configuration), the gateway splits `arguments.command` on whitespace into a command and arguments and evaluates it against both `cli_expression` and `mcp_expression` in your CEL rules, along with your AI rules. If either evaluation denies, the tool call is denied. Any other tool name is evaluated as an MCP tool call only. Shell quoting isn't interpreted during evaluation, so `gh pr create --title "Feature X"` is evaluated with the arguments `pr`, `create`, `--title`, `"Feature` and `X"`.

### Response Phase

When validating after execution (`"phase": "response"`), include the tool's output in `payload.result`. The response phase runs your [response validation](/docs/policies/#request-vs-response-validation) rules, which are disabled by default:

```json
{
  "event": "tools/call",
  "phase": "response",
  "payload": {
    "name": "Bash",
    "arguments": {
      "command": "cat config.env"
    },
    "result": {
      "content": [
        {"type": "text", "text": "API_KEY=example-not-a-real-key\n..."}
      ]
    }
  }
}
```

## Response: Valid

```json
{
  "interceptor": "maybe-dont",
  "type": "validation",
  "phase": "request",
  "valid": true,
  "severity": "info",
  "messages": [],
  "durationMs": 12,
  "info": {
    "request_id": "req-abc123",
    "server_version": "1.9.0",
    "results": []
  }
}
```

## Response: Invalid

```json
{
  "interceptor": "maybe-dont",
  "type": "validation",
  "phase": "request",
  "valid": false,
  "severity": "error",
  "messages": [
    {
      "message": "Repository deletion is not permitted",
      "severity": "error"
    }
  ],
  "durationMs": 3,
  "info": {
    "request_id": "req-abc123",
    "server_version": "1.9.0",
    "results": [
      {
        "policy_name": "no-repo-delete",
        "policy_type": "cel",
        "action": "deny",
        "message": "Repository deletion is not permitted"
      }
    ]
  }
}
```

## Response: Audit-Only Deny

When a rule in `audit_only` mode would have denied, the tool call is still valid but `severity` is `warn` and `messages` explains what happened:

```json
{
  "interceptor": "maybe-dont",
  "type": "validation",
  "phase": "request",
  "valid": true,
  "severity": "warn",
  "messages": [
    {
      "message": "Tool call approved by policy",
      "severity": "warn"
    }
  ],
  "durationMs": 4,
  "info": {
    "request_id": "req-abc123",
    "server_version": "1.9.0",
    "results": [
      {
        "policy_name": "no-repo-delete",
        "policy_type": "cel",
        "action": "deny",
        "message": "Repository deletion is not permitted"
      }
    ]
  }
}
```

## Response: Redacted

In the response phase, a redact rule returns `"type": "mutation"` with `"modified": true` and the redacted output in `payload`. The hook script should pass `payload.result` to the agent in place of the original output. The returned `content` holds a single `text` item: the redacted first `text` item of the original output. Any other content items are dropped.

```json
{
  "interceptor": "maybe-dont",
  "type": "mutation",
  "phase": "response",
  "valid": true,
  "severity": "info",
  "messages": [],
  "modified": true,
  "payload": {
    "name": "Bash",
    "arguments": {
      "command": "cat config.env"
    },
    "result": {
      "content": [
        {"type": "text", "text": "API_KEY=[REDACTED]\n..."}
      ]
    }
  },
  "durationMs": 9,
  "info": {
    "request_id": "req-abc123",
    "server_version": "1.9.0",
    "results": [
      {
        "policy_name": "redact-api-keys",
        "policy_type": "cel",
        "action": "redact"
      }
    ]
  }
}
```

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `interceptor` | string | Always `"maybe-dont"`. Identifies the interceptor to the calling agent |
| `type` | string | `"validation"`, or `"mutation"` when a response-phase rule redacted the output |
| `phase` | string | Echoes the request phase (`request` or `response`) |
| `valid` | boolean | `false` when an enforced rule denied the tool call. `true` otherwise, including redacts and `audit_only` denies |
| `severity` | string | Overall severity. See [Severity](#severity) |
| `messages` | array | Empty when `severity` is `info`. Otherwise one message, with `message` and `severity` |
| `modified` | boolean | `true` when the output was redacted. Omitted otherwise |
| `payload` | object | The tool call with the redacted output in `result`. Only present when `modified` is `true` |
| `durationMs` | integer | Total evaluation time in milliseconds |
| `info.request_id` | string | Request identifier, from `X-Request-ID` or generated. Matches `upstream_request.id` in the audit log |
| `info.server_version` | string | Gateway version |
| `info.results` | array | Per-policy results, each with `policy_name`, `policy_type` (`cel` or `ai`), `action` (`allow`, `deny` or `redact`) and an optional `message` |

### Severity

| Value | Returned when |
|-------|---------------|
| `info` | The tool call is allowed and no `audit_only` rule would have blocked it. Also returned for a redact |
| `warn` | The tool call is allowed because the rule that would have denied it is in `audit_only` mode. In the response phase this also covers an `audit_only` CEL rule that would have redacted, in which case the output is returned unchanged |
| `error` | An enforced rule denied the tool call. `valid` is `false` |

When every AI rule in a phase is `audit_only`, the gateway doesn't wait for them before responding, so an AI rule that would have denied doesn't produce `warn`. Its result is written to the audit log afterwards as a follow-up entry with `action_reason: async_completion`.

If validation [fails open](/docs/audit-log/log-schema/#fail-open), for example because an enforced rule errors or a response validation handler fails, the tool call is allowed with `valid: true` and `severity: info`, or `warn` if an `audit_only` rule would also have denied. The audit entry records `action_reason: fail_open` either way.

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `intercept_disabled` | 400 | Intercept endpoint not enabled in gateway config |
| `invalid_request` | 400 | Malformed request body |
| `missing_event` | 400 | Required `event` field is empty |
| `missing_phase` | 400 | Required `phase` field is empty |
| `unsupported_event` | 400 | Event type is not supported (only `tools/call`) |
| `invalid_phase` | 400 | Phase must be `request` or `response` |
| `missing_payload_name` | 400 | Required `payload.name` field is empty |
| `response_phase_missing_result` | 400 | `payload.result` is required for response phase |
| `invalid_content_type` | 415 | Wrong Content-Type header |

### Error Response Format

```json
{
  "error": "invalid_request",
  "message": "Invalid JSON: unexpected EOF"
}
```

## Example: curl

```bash
curl -X POST http://localhost:8080/api/v1/intercept \
  -H "Content-Type: application/json" \
  -H "X-Maybe-Dont-Client-ID: developer@example.com" \
  -d '{
    "event": "tools/call",
    "phase": "request",
    "payload": {
      "name": "Bash",
      "arguments": {"command": "gh pr create --title \"Feature X\""}
    },
    "context": {
      "sessionId": "session-abc123",
      "principal": {"type": "user", "id": "developer@example.com"}
    }
  }'
```

## Configuration

The intercept endpoint is enabled by default. To disable it:

```yaml
intercept:
  enabled: false
```

Or via environment variable:

```bash
MAYBE_DONT_INTERCEPT_ENABLED=false
```

The `shell_tool_names` list tells the gateway which tool names contain CLI commands in their arguments (e.g., `Bash`, `execute_command`). When the gateway receives one of these tools, it extracts the command string and evaluates it against CLI policies. Override the defaults to match the tool names used by your agent:

```yaml
intercept:
  shell_tool_names:
    - Bash
    - shell
    - run_terminal_command
```

## Audit Integration

Every intercept request writes an entry to the [audit log](/docs/audit-log/) with `"source": "intercept"`. Request-phase results are in `request_validation` and response-phase results in `response_validation`. A shell tool's request-phase entry also has a `cli` section with the parsed command. See the [log schema](/docs/audit-log/log-schema/) for every field.

This is the entry for a denied `gh repo delete` sent through the `Bash` tool:

```json
{
  "source": "intercept",
  "validation_started": "2026-01-15T10:30:00.000000000Z",
  "created_at": "2026-01-15T10:30:00.003000000Z",
  "tool": {
    "name": "Bash",
    "client": "",
    "prefixed_name": "Bash",
    "params": {"command": "gh repo delete example-org/example-repo --yes"}
  },
  "cli": {
    "command": "gh",
    "arguments": ["repo", "delete", "example-org/example-repo", "--yes"],
    "working_directory": "/home/dev/project"
  },
  "upstream_request": {
    "id": "req-abc123",
    "external_id": "trace-def456",
    "client_id": "developer@example.com",
    "session_id": "session-abc123",
    "client_ip": "127.0.0.1:54012",
    "user_agent": "curl/8.7.1"
  },
  "request_validation": {
    "cel": {
      "action": "deny",
      "blocked_ms": 0,
      "evaluation_ms": 1,
      "deciding_rule": "no-repo-delete",
      "reason": "Repository deletion is not permitted",
      "results": [
        {
          "rule": "no-repo-delete",
          "action": "deny",
          "result": "deny",
          "evaluation_ms": 1
        }
      ]
    }
  },
  "action": "deny",
  "action_reason": "request_policy",
  "duration_ms": 3,
  "total_blocked_ms": 0
}
```

A few things differ from MCP entries:

- `action` is `allow`, `deny` or `redact`. `redact` only happens in the response phase, and always has `action_reason: response_policy`.
- `action_reason` is `request_policy` or `response_policy` for a deny, `audit_mode` when an `audit_only` rule would have denied or redacted, `fail_open` when validation failed open, and is omitted for a normal allow.
- Intercept entries don't include `recommended_action`, `ai` or `downstream_error`, and `tool.client` is empty.
- `params` and the `cli` arguments follow `audit.include_argument_values`. When it's `false`, `params` is omitted and the command is masked as described in the [log schema](/docs/audit-log/log-schema/#cli-object).
- `context.principal.type`, `context.spanId` and `context.timestamp` are accepted but not recorded.
- When AI rules finish after the response was sent, the gateway writes a second entry with the same `tool`, `action_reason: async_completion`, only the AI results, and an `upstream_request.id` ending in `-async`.

{{< callout type="info" >}}
This endpoint is designed for agent hook scripts that intercept tool calls before or after execution. For MCP-native integrations, the [MCP gateway](/docs/mcp-gateway/) handles interception automatically. For non-hook CLI wrappers, see [CLI Validate](/docs/api/cli-validate/).
{{< /callout >}}
