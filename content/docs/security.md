---
title: Security
weight: 50
---

Let's be clear about what Maybe Don't is and isn't, so you can deploy it with appropriate expectations.

## What Maybe Don't Is

Maybe Don't is an **opt-in MCP gateway** for users who want:

- **Visibility** - See exactly what tool calls AI agents are making
- **Guardrails** - Define policies that block dangerous operations
- **Audit trails** - Maintain a record of all actions for compliance

Think of it as a speed bump and a dashcam, not a fortress.

## What Maybe Don't Isn't

Maybe Don't is **not a security enforcement boundary**. Users can bypass it by connecting directly to downstream MCP servers. If you're trying to prevent a malicious actor from accessing your systems, this isn't the tool for that.

The value proposition is for users who **want** the safety and guardrails - developers who appreciate having a second set of eyes on their AI's actions.

## Deployment Expectations

### Network Position

Maybe Don't is expected to run **behind a firewall** or in a private network. It doesn't implement its own authentication at the gateway level.

### Authentication

Maybe Don't uses **pass-through authentication**. Credentials flow from the connecting client through to downstream servers:

- The gateway doesn't authenticate incoming clients
- The gateway doesn't store credentials
- Each request carries its own credentials to the downstream server

This means access control is handled by your downstream MCP servers, not by Maybe Don't.

### Future Authentication

We're exploring options for gateway-level authentication. If this is important to you, let us know.

## Prompts and Resources

Request and response policies only check tool calls. Prompt gets (`prompts/get`) and resource reads (`resources/read`, including resource templates) from downstream servers pass through the gateway without a policy check, so even a rule that denies everything doesn't stop them. They are written to the audit log, with `method` set to `prompts/get` or `resources/read`.

If you rely on policy to control what an agent can read, turn off prompts or resources for each server that doesn't need them:

```yaml
downstream_mcp_servers:
  github:
    type: http
    url: "https://api.githubcopilot.com/mcp/"
    expose_prompts: false     # default: true
    expose_resources: false   # default: true
```

The environment variables are `MAYBE_DONT_DOWNSTREAM_MCP_SERVERS_<NAME>_EXPOSE_PROMPTS` and `MAYBE_DONT_DOWNSTREAM_MCP_SERVERS_<NAME>_EXPOSE_RESOURCES`. See [Downstream Servers](/docs/mcp-gateway/downstream-servers/#prompts-and-resources).

## Telemetry

Maybe Don't sends no telemetry.

## Data Handling

### Tool Call Parameters

Tool call parameters are logged to your audit log (which you control) but are **never** sent anywhere outside your environment.

### AI Validation

When AI validation is enabled, tool call information is sent to your configured AI provider (OpenAI, Anthropic, etc.) for evaluation. Review your AI provider's privacy policy for how they handle this data.

### Errors

AI provider and downstream errors are redacted before they reach the gateway log, the audit log, `maybedont__generate_audit_report` results and test runner reports. Credentials in URLs, Authorization values, tokens, `key=value` pairs, and the configured AI `api_key`, `validation.ai.headers` values and `query_params` values are replaced with `[REDACTED]`. AI provider error bodies are cut to 200 bytes.

### Credentials in Config

We recommend using environment variable substitution (`${VAR}`) for secrets rather than hardcoding them in config files. This keeps credentials out of your config directory.

## Responsible Use

Maybe Don't is a tool for **defensive security** - helping well-intentioned users avoid accidents. It's not designed for:

- Preventing malicious actors who control the client
- Enforcing access control (use your downstream servers for that)
- Replacing proper security architecture

Use it as one layer in a defense-in-depth approach, not as your only protection.
