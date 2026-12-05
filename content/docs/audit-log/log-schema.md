---
title: Schema
weight: 1
---

Audit log entries are JSON objects, one per line. This page documents the complete schema.

## Top-Level Fields

| Field | Type | Description |
|-------|------|-------------|
| `source` | string | Which request wrote the entry: `mcp` (MCP tool call, prompt get or resource read), `cli` (CLI validation endpoint), `intercept` (intercept endpoint) or `action` (action validation endpoint) |
| `method` | string | MCP method of an `mcp` entry: `tools/call`, `prompts/get` or `resources/read`. Omitted for other sources |
| `validation_started` | string | RFC3339Nano timestamp when validation began |
| `created_at` | string | RFC3339Nano timestamp when entry was written |
| `tool` | object | Tool call information. Present for `mcp` tool calls, and for `intercept` and `action` entries |
| `prompt` | object | Prompt information. Present for `prompts/get` entries |
| `resource` | object | Resource information. Present for `resources/read` entries |
| `cli` | object | Command information. Present for `cli` entries, and for request-phase `intercept` entries whose tool is a shell tool |
| `upstream_request` | object | Incoming request metadata |
| `ai` | object | AI provider info (MCP tool call entries, when AI validation is enabled) |
| `request_validation` | object | Request validation results |
| `response_validation` | object | Response validation results (MCP tool call entries, and `intercept` entries for the response phase) |
| `recommended_action` | string | What validation recommended: `allow`, `deny` or `redact`. Only MCP tool call entries have it, and it's omitted on those when `action_reason` is `fail_open` or request validation failed to complete (`downstream_error: validation`) |
| `action` | string | What actually happened: `allow`, `deny` or `redact`. `redact` means a response policy redacted the result (MCP tool call and `intercept` entries) |
| `action_reason` | string | Why action was taken (omitted for a normal allow) |
| `downstream_error` | string | Why a request that policy allowed didn't complete. See [Downstream Errors](#downstream-errors). Omitted when the request completed or was denied |
| `duration_ms` | int | Total time from start to entry written |
| `total_blocked_ms` | int | Time caller was blocked (MCP entries: validation plus the downstream call) |

## Tool Object

```json
{
  "tool": {
    "name": "delete_file",
    "client": "github",
    "prefixed_name": "github__delete_file",
    "params": { "path": "/tmp/test.txt" },
    "duration_ms": 234
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Original tool name |
| `client` | string | Downstream MCP server name (MCP entries) |
| `prefixed_name` | string | Full prefixed name (`client__name`) |
| `params` | object | Tool call parameters. With `audit.include_argument_values: false`, MCP entries keep the parameter names with each value set to `"[redacted]"`, and intercept and action entries omit `params` |
| `duration_ms` | int | Downstream call duration in ms (MCP entries; omitted if the call was denied) |

## Prompt Object

Prompt gets aren't checked by policy, so these entries have `action: allow` and no `recommended_action`, `action_reason`, `request_validation` or `response_validation`.

```json
{
  "source": "mcp",
  "method": "prompts/get",
  "prompt": {
    "name": "github__summarize_issue",
    "client": "github",
    "arguments": { "issue": "42" }
  },
  "action": "allow"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Prefixed prompt name, as the agent sent it |
| `client` | string | Downstream MCP server name |
| `arguments` | object | Prompt arguments. With `audit.include_argument_values: false`, the argument names are kept with each value set to `"[redacted]"` |

## Resource Object

Resource reads, including reads of resource templates, aren't checked by policy either, and their entries have the same fields as prompt entries.

```json
{
  "source": "mcp",
  "method": "resources/read",
  "resource": {
    "uri": "github__repo://my-org/my-repo/README.md",
    "client": "github"
  },
  "action": "allow"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `uri` | string | Prefixed URI, as the agent sent it. With `audit.include_argument_values: false`, the query string, fragment and userinfo are removed, including a password that contains `/`, `?` or `#`. An `@` that starts a path segment, as in `npm://registry/@scope/pkg`, is kept. Any other `@` after a `/`, `?` or `#` could end userinfo, so only the host after it is kept: `mail://box/user@example.com` is recorded as `mail://example.com`. A URI with no `//` that contains `@` is cut down to its scheme |
| `client` | string | Downstream MCP server name |

## CLI Object

```json
{
  "cli": {
    "command": "gh",
    "arguments": ["repo", "delete", "my-org/my-repo"],
    "working_directory": "/home/dev/project",
    "client_info": { "hostname": "dev-laptop", "username": "dev", "os": "linux" }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `command` | string | Command name |
| `arguments` | array | Command arguments. With `audit.include_argument_values: false`, values are masked as described below |
| `working_directory` | string | Working directory the client reported (may be omitted) |
| `client_info` | object | `hostname`, `username` and `os` the client reported (may be omitted) |

With `audit.include_argument_values: false`, `command` and `arguments` are masked by position:

- The command, up to three leading lowercase subcommand words (such as `pr merge` in `gh pr merge`) and flag names are kept. Keeping stops after a credential word (`login`, `token`, `password`, `passwd`, `secret`, `authtoken`, `unlock`), so `vault login <token>` records `login [value]`. A word of 16 or more characters that contains a digit is never kept, since it may be a key.
- A whole command line sent in `command` (for example `"command": "vault login s3cr3t"`) is parsed as a shell command and masked the same way.
- Every other word becomes `[value]`. `--flag=value` becomes `--flag=[value]` and `-pvalue` becomes `-p[value]`. The word after a flag such as `-p` or `--token` is always masked, even if it starts with a dash.
- Leading `NAME=value` environment assignments become `[env]` at the start of `arguments`, so `command` is always the command word.
- An intercepted shell command that isn't a single simple command (pipes, `&&` lists, `$(...)` substitutions, subshells, heredocs, `export`) records only its first command word, with empty `arguments`.
- A command word that can't be trusted to be a command name, for example part of a quoted value in a command that couldn't be parsed, is recorded as `[command]`.

For example, `GITHUB_TOKEN=abc gh pr merge 42 --body "done"` is recorded as command `gh` with arguments `["[env]", "pr", "merge", "[value]", "--body", "[value]"]`.

The `reason` text from AI rules can quote the command and isn't masked.

## Upstream Request Object

```json
{
  "upstream_request": {
    "id": "req-abc123",
    "session_id": "sess-xyz789",
    "client_ip": "192.168.1.100",
    "user_agent": "claude-code/1.0"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Request ID. Ends in `-async` on the follow-up entry described under [Action Reasons](#action-reasons) |
| `external_id` | string | Caller-supplied correlation ID (intercept and action entries, when sent) |
| `client_id` | string | Caller identifier from the `X-Maybe-Dont-Client-ID` header (CLI, intercept and action entries). Without the header, action entries use the request's `actor` and intercept entries use `context.principal.id` |
| `session_id` | string | Session identifier (MCP session, or the one an intercept request sends) |
| `client_ip` | string | Client IP address |
| `user_agent` | string | User-Agent header |

Fields with no value are omitted.

## AI Provider Object

Present when AI validation is enabled:

```json
{
  "ai": {
    "provider": "openai",
    "model": "gpt-5",
    "endpoint_host": "api.openai.com",
    "endpoint_path": "/v1/chat/completions"
  }
}
```

## Validation Objects

Both `request_validation` and `response_validation` share the same structure. Each contains a `cel` and/or `ai` object with per-engine results:

```json
{
  "request_validation": {
    "cel": {},
    "ai": {}
  }
}
```

### CEL Results

```json
{
  "cel": {
    "action": "deny",
    "blocked_ms": 2,
    "evaluation_ms": 2,
    "deciding_rule": "deny-delete-file",
    "reason": "File deletion is not allowed",
    "results": [
      {
        "rule": "deny-repo-delete",
        "action": "deny",
        "mode": "audit_only",
        "result": "allow",
        "evaluation_ms": 1
      },
      {
        "rule": "deny-delete-file",
        "action": "deny",
        "result": "deny",
        "evaluation_ms": 1
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `action` | string | Final CEL decision: `allow`, `deny`, or `redact` (response rules). Rules in `audit_only` mode don't change it |
| `blocked_ms` | int | Time this phase blocked the request |
| `evaluation_ms` | int | Total evaluation time |
| `deciding_rule` | string | Enforced rule that caused a deny (omitted if none) |
| `reason` | string | Message from deciding rule |
| `results` | array | Per-rule results, in evaluation order |

CEL rules run in file order and stop at the first enforced rule that denies or errors, so rules after it don't appear in `results`. Rules with no expression for the request type (for example a rule with only a `cli_expression`, on an MCP call) are skipped and don't appear either.

### Per-Rule Result

The same fields appear in CEL and AI `results` arrays.

| Field | Type | Description |
|-------|------|-------------|
| `rule` | string | Rule name |
| `action` | string | Rule's configured action: `allow`, `deny`, or `redact` |
| `mode` | string | `audit_only` when the rule ran in audit-only mode, either set on the rule or inherited from the phase. Omitted for enforced rules |
| `result` | string | What the rule decided: `allow`, `deny`, `redact`, or `error` |
| `evaluation_ms` | int | Time for this rule |
| `error` | string | Present when `result` is `error`. Usually prefixed with a category such as `eval_error:` or `timeout:` |

For a CEL rule, `result` is the rule's `action` when the expression matches. When it doesn't match, a `deny` or `redact` rule's result is `allow` and an `allow` rule's result is `deny`. For an AI rule, it's what the model decided.

### AI Results

```json
{
  "ai": {
    "action": "deny",
    "blocked_ms": 1500,
    "evaluation_ms": 2300,
    "deciding_rule": "check-mass-deletion",
    "reason": "Wildcard deletion blocked",
    "request_id": "chatcmpl-abc123",
    "results": [
      {
        "rule": "check-mass-deletion",
        "action": "deny",
        "result": "deny",
        "evaluation_ms": 1500
      },
      {
        "rule": "check-system-dirs",
        "action": "deny",
        "result": "allow",
        "evaluation_ms": 800
      }
    ]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `action` | string | Final AI decision: `allow`, `deny`, or `redact` (response rules) |
| `blocked_ms` | int | Time request was blocked |
| `evaluation_ms` | int | Total evaluation time |
| `deciding_rule` | string | Enforced rule that caused a deny (omitted if none) |
| `reason` | string | AI's explanation |
| `request_id` | string | Provider request ID (for debugging) |
| `results` | array | Per-rule results, in the order rules finished |

AI rules run in parallel, so `results` lists them in the order they finished. A rule that's still running when the phase reaches its decision can be missing from `results`.

## Action Reasons

The `action_reason` field explains why the final action was taken:

| Value | Meaning |
|-------|---------|
| `request_policy` | Request validation denied |
| `response_policy` | Response validation denied, or redacted the result (`action: redact`) |
| `audit_mode` | A rule in `audit_only` mode would have denied or redacted, so the request was allowed unchanged. On MCP tool call entries, `recommended_action` says which |
| `fail_open` | An enforced rule couldn't reach a decision and no other rule denied, so the request was allowed. Takes precedence over `audit_mode`. See below |
| `async_completion` | Follow-up entry with AI results that finished after the response was sent (`cli`, `intercept` and `action` entries) |
| *(omitted)* | Normal allow, no special circumstances |

### Fail-open

An enforced rule that fails at runtime is logged and can't deny anything, and the other rules still run. If another enforced rule denies, the request is denied as usual. If nothing denies, the request is allowed, `action_reason` is `fail_open` and `recommended_action` is omitted, because the gateway doesn't know what the failed rule would have decided. When an `audit_only` rule would also have denied, `action_reason` is still `fail_open`. Errors from rules in `audit_only` mode are recorded in `results` but don't trigger fail-open.

- A CEL rule fails when it errors while evaluating (for example a missing key, `no such key`) or doesn't return a boolean. The gateway skips that rule and evaluates the rest, so a later `deny` rule still blocks the request. This applies to MCP tool calls, CLI commands and response rules. An expression that doesn't compile stops the gateway at startup instead.
- An AI rule fails when the provider call errors, the response can't be parsed, or the rule runs longer than `validation.max_rule_evaluation_ms`. Other AI rules still run, and an enforced deny from any of them still blocks the request.
- AI validation also fails open when waiting for enforced rules uses up `validation.max_blocking_ms`. No rule gets an `error` result in this case. The request goes ahead without waiting, and the rules still running are left out of `results`, unless the phase also has `audit_only` rules, in which case they're recorded with their eventual result. The gateway logs a warning.

A rule that fails has `result: "error"` and an `error` message in its per-rule result. Evaluation errors from CEL rules and errors from AI rules are also written to the application log at error level; a CEL rule that returns a non-boolean is only recorded in the audit entry.

On MCP tool call entries, `action_reason` covers both request and response validation. A redact always sets `action: redact` and `action_reason: response_policy`. Otherwise a `fail_open` in either phase takes precedence over `audit_mode` in either phase.

MCP entries don't need a follow-up: when `audit_only` AI rules are still running, the gateway waits for them before it writes the single entry. If those rules would have denied and nothing else changed the outcome, the entry has `recommended_action: deny` and `action_reason: audit_mode`.

## Downstream Errors

An MCP entry has `downstream_error` when policy allowed the request but it didn't complete. The field holds one of these classes, never the error text, which can contain URLs, credentials or addresses. Check the gateway log for the cause.

| Value | Meaning |
|-------|---------|
| `validation` | Request validation itself failed, so the call was never sent downstream. `recommended_action` is omitted |
| `session_expired` | The agent's gateway session was missing or had expired |
| `not_connected` | The gateway didn't try to connect: no downstream server has that name, or a pass-through server hasn't been connected for this session |
| `connect` | The gateway couldn't connect to the downstream server for this session |
| `call` | The downstream server was called and the call failed, in transport or with a JSON-RPC error |

These entries have `action: allow`. Tool calls, prompt gets and resource reads all record downstream errors. Failures in the checks the gateway runs before policy aren't logged: a session ID the gateway doesn't know (for example after a restart), and a failed connect to a [pass-through](/docs/mcp-gateway/downstream-servers/#pass-through-authentication) server for a session that does exist. The gateway connects pass-through servers at that point, before policy runs.

## Complete Example

```json
{
  "source": "mcp",
  "validation_started": "2025-02-04T15:30:00.000000000Z",
  "created_at": "2025-02-04T15:30:02.345678000Z",
  "tool": {
    "name": "delete_file",
    "client": "github",
    "prefixed_name": "github__delete_file",
    "params": {
      "path": "/tmp/*.txt"
    }
  },
  "upstream_request": {
    "id": "req-abc123",
    "session_id": "sess-xyz789",
    "client_ip": "192.168.1.100",
    "user_agent": "claude-code/1.0"
  },
  "ai": {
    "provider": "openai",
    "model": "gpt-5",
    "endpoint_host": "api.openai.com"
  },
  "request_validation": {
    "cel": {
      "action": "deny",
      "blocked_ms": 1,
      "evaluation_ms": 1,
      "deciding_rule": "deny-delete-file",
      "reason": "File deletion is not allowed",
      "results": [
        {
          "rule": "deny-delete-file",
          "action": "deny",
          "result": "deny",
          "evaluation_ms": 1
        }
      ]
    },
    "ai": {
      "action": "deny",
      "blocked_ms": 0,
      "evaluation_ms": 1200,
      "deciding_rule": "check-mass-deletion",
      "reason": "Wildcard deletion blocked",
      "results": [
        {
          "rule": "check-mass-deletion",
          "action": "deny",
          "result": "deny",
          "evaluation_ms": 1200
        }
      ]
    }
  },
  "recommended_action": "deny",
  "action": "deny",
  "action_reason": "request_policy",
  "duration_ms": 2345,
  "total_blocked_ms": 1
}
```

## Parsing Tips

Since entries are newline-delimited JSON, you can use standard tools:

```bash
# Count denies
cat audit.log | jq -r 'select(.action == "deny")' | wc -l

# Find calls that policy allowed but that failed downstream
cat audit.log | jq -c 'select(.downstream_error != null)'

# Find slow validations
cat audit.log | jq -r 'select(.duration_ms > 5000)'

# Extract tool names
cat audit.log | jq -r '.tool.prefixed_name' | sort | uniq -c
```
