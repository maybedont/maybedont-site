---
title: Reference
weight: 100
---

Complete reference for `maybe-dont.yaml`. Every option is shown with its environment variable equivalent, default value, and available choices. The values shown are the defaults, or what the bootstrapped `maybe-dont.yaml` sets where there's no built-in default. The `downstream_mcp_servers` entries at the end are examples; replace them with your own servers before you use this file.

## Configuration Precedence

Values are resolved in this order, later overrides earlier:

1. **Default values** — built-in defaults
2. **Config file** — `maybe-dont.yaml`
3. **Environment variables** — `MAYBE_DONT_*`

## Config and Log Directories

The gateway follows the [XDG Base Directory](https://specifications.freedesktop.org/basedir-spec/latest/) specification:

| Directory | Resolution Order |
|-----------|-----------------|
| **Config** | `--config-dir` flag / `MAYBE_DONT_CONFIG_DIR` > `$XDG_CONFIG_HOME/maybe-dont` > `~/.config/maybe-dont` |
| **Logs** | `--log-dir` flag / `MAYBE_DONT_LOG_DIR` > `$XDG_STATE_HOME/maybe-dont` > `~/.local/state/maybe-dont` |

Run `maybe-dont gateway config info` to see the resolved paths on your system.

## Full Configuration

```yaml
# =============================================================================
# Server
# =============================================================================

server:
  # Server transport mode
  # Env: MAYBE_DONT_SERVER_TYPE
  # Options: http, stdio, sse (deprecated — use http instead)
  # Default: http
  type: http

  # Listen address for http and sse modes (any host:port combination)
  # Env: MAYBE_DONT_SERVER_LISTEN_ADDR
  # Default: 127.0.0.1:8080
  listen_addr: "127.0.0.1:8080"

  # Idle session timeout in minutes; 0 to disable
  # Env: MAYBE_DONT_SERVER_SESSION_TIMEOUT_MINUTES
  # Default: 30
  session_timeout_minutes: 30

  # Trusted proxy CIDR blocks for X-Forwarded-For resolution.
  # When configured, the gateway uses the rightmost untrusted IP in the
  # X-Forwarded-For chain — the most secure strategy, since proxies you
  # trust cannot spoof it. When empty, the leftmost (first) IP is used.
  # Env: MAYBE_DONT_SERVER_TRUSTED_PROXIES
  # Default: (none)
  # Example: ["10.0.0.0/8", "172.16.0.0/12", "192.168.0.0/16"]
  trusted_proxies: []

# =============================================================================
# Validation
# =============================================================================

validation:
  # Max cumulative time (ms) a request waits for policy decisions.
  # If the budget runs out, the request goes ahead without waiting for the
  # AI rules still running (fail-open, logged as action_reason: fail_open).
  # Env: MAYBE_DONT_VALIDATION_MAX_BLOCKING_MS
  # Range: 0-120000
  # Default: 90000
  max_blocking_ms: 90000

  # Max time (ms) for a single rule evaluation. An enforced AI rule that runs
  # longer counts as an error and the request fails open.
  # Env: MAYBE_DONT_VALIDATION_MAX_RULE_EVALUATION_MS
  # Range: 0-120000
  # Default: 45000
  max_rule_evaluation_ms: 45000

  # AI provider configuration, shared by AI request validation, AI response
  # validation and the audit report tool. When any of those is enabled, the
  # gateway won't start without model and api_key.
  ai:
    # AI provider
    # Env: MAYBE_DONT_VALIDATION_AI_PROVIDER
    # Options: openai, anthropic, openai_compatible
    # Default: openai (leaving it unset prints a deprecation warning)
    provider: openai

    # API endpoint
    # Env: MAYBE_DONT_VALIDATION_AI_ENDPOINT
    # Default: provider-specific (openai: https://api.openai.com/v1/chat/completions,
    #   anthropic: https://api.anthropic.com/v1/messages)
    # Required for openai_compatible — set to your provider's chat completions URL
    # Must be an http or https URL with a host; anything else (ws://, ftp://,
    # or a value with no scheme) fails config validation at startup. Checked
    # only when AI request or response validation or the audit report is on.
    endpoint: "https://api.openai.com/v1/chat/completions"

    # Model name. No built-in default; the bootstrapped config sets gpt-5.
    # Env: MAYBE_DONT_VALIDATION_AI_MODEL
    # Examples: gpt-5.1, gpt-5, claude-sonnet-4-5-20250929
    model: "gpt-5"

    # API key — supports ${ENV_VAR} syntax. No built-in default; the
    # bootstrapped config reads OPENAI_API_KEY.
    # Env: MAYBE_DONT_VALIDATION_AI_API_KEY
    api_key: "${OPENAI_API_KEY}"

    # Provider-specific parameters (e.g., max_tokens, temperature)
    # Passed in the request body to the AI provider
    parameters: {}

    # URL query parameters appended to the endpoint
    # Example: { "api-version": "2024-02-01" } for Azure OpenAI
    query_params: {}

    # Additional HTTP headers for the AI endpoint
    headers: {}

# =============================================================================
# Request Validation
# =============================================================================

request_validation:
  # CEL request validation
  cel:
    # Enable CEL request validation
    # Env: MAYBE_DONT_REQUEST_VALIDATION_CEL_ENABLED
    # Default: true
    enabled: true

    # Validation mode
    # Env: MAYBE_DONT_REQUEST_VALIDATION_CEL_MODE
    # Options: audit_only, enforce
    # Default: audit_only
    mode: audit_only

    # Rules file, relative to the directory that holds maybe-dont.yaml.
    # Absolute paths and paths containing .. are rejected. Required when
    # enabled; no built-in default (the bootstrapped config sets this name).
    # Env: MAYBE_DONT_REQUEST_VALIDATION_CEL_RULES_FILE
    rules_file: "cel_request_rules.yaml"

  # AI request validation
  ai:
    # Enable AI request validation
    # Env: MAYBE_DONT_REQUEST_VALIDATION_AI_ENABLED
    # Default: true
    enabled: true

    # Validation mode
    # Env: MAYBE_DONT_REQUEST_VALIDATION_AI_MODE
    # Options: audit_only, enforce
    # Default: audit_only
    mode: audit_only

    # Rules file, relative to the directory that holds maybe-dont.yaml.
    # Absolute paths and paths containing .. are rejected. Required when
    # enabled; no built-in default (the bootstrapped config sets this name).
    # Env: MAYBE_DONT_REQUEST_VALIDATION_AI_RULES_FILE
    rules_file: "ai_request_rules.yaml"

# =============================================================================
# Response Validation
# =============================================================================

response_validation:
  # CEL response validation
  cel:
    # Enable CEL response validation
    # Env: MAYBE_DONT_RESPONSE_VALIDATION_CEL_ENABLED
    # Default: false
    enabled: false

    # Validation mode
    # Env: MAYBE_DONT_RESPONSE_VALIDATION_CEL_MODE
    # Options: audit_only, enforce
    # Default: audit_only
    mode: audit_only

    # Rules file, relative to the directory that holds maybe-dont.yaml.
    # Absolute paths and paths containing .. are rejected. Required when
    # enabled; no built-in default (the bootstrapped config sets this name).
    # Env: MAYBE_DONT_RESPONSE_VALIDATION_CEL_RULES_FILE
    rules_file: "cel_response_rules.yaml"

  # AI response validation
  ai:
    # Enable AI response validation
    # Env: MAYBE_DONT_RESPONSE_VALIDATION_AI_ENABLED
    # Default: false
    enabled: false

    # Validation mode
    # Env: MAYBE_DONT_RESPONSE_VALIDATION_AI_MODE
    # Options: audit_only, enforce
    # Default: audit_only
    mode: audit_only

    # Rules file, relative to the directory that holds maybe-dont.yaml.
    # Absolute paths and paths containing .. are rejected. Required when
    # enabled; no built-in default (the bootstrapped config sets this name).
    # Env: MAYBE_DONT_RESPONSE_VALIDATION_AI_RULES_FILE
    rules_file: "ai_response_rules.yaml"

# =============================================================================
# CLI Request Validation
# =============================================================================

cli_request_validation:
  # Enable CLI command validation (requires http or sse mode)
  # Env: MAYBE_DONT_CLI_REQUEST_VALIDATION_ENABLED
  # Default: false
  enabled: false

  # Commands to validate — others pass through without evaluation.
  # Use ["*"] to validate every command. Must not be empty when enabled.
  # Env: MAYBE_DONT_CLI_REQUEST_VALIDATION_VALIDATE_COMMANDS (comma-separated)
  # Default: (none)
  validate_commands: []

# =============================================================================
# Intercept Endpoint
# =============================================================================

intercept:
  # Enable the /api/v1/intercept endpoint used by agent hook scripts.
  # When false, the endpoint returns 400.
  # Env: MAYBE_DONT_INTERCEPT_ENABLED
  # Default: true
  enabled: true

  # Tool names that run shell commands. When an intercepted tool has one of
  # these names, the gateway parses its command string and evaluates both
  # cli_expression and mcp_expression rules.
  # Env: MAYBE_DONT_INTERCEPT_SHELL_TOOL_NAMES (comma-separated)
  # Default: Bash, execute_command, shell, run_terminal_command, run_command
  shell_tool_names:
    - "Bash"
    - "execute_command"
    - "shell"
    - "run_terminal_command"
    - "run_command"

# =============================================================================
# Audit Log
# =============================================================================

audit:
  # Output destination: stdout, stderr, or a filename. A filename is a
  # relative path inside the log directory; absolute paths and paths
  # containing .. are rejected. maybedont__get_audit_log reads this file and
  # doesn't work with stdout or stderr.
  # Env: MAYBE_DONT_AUDIT_PATH
  # Default: maybedont-audit.log
  path: maybedont-audit.log

  # Filter which entries are logged
  # Env: MAYBE_DONT_AUDIT_FILTER
  # Options: all, deny_only
  # Default: all
  filter: all

  # Include argument values in audit log entries.
  # When false:
  # - MCP tool calls keep parameter names with each value replaced by
  #   "[redacted]". Prompt gets do the same for prompt arguments.
  # - Resource reads record the URI without its query string, fragment or
  #   userinfo. When an "@" past the host could end userinfo, only the
  #   host after it is kept ("mail://box/user@example.com" records
  #   "mail://example.com"). An "@" starting a path segment ("@scope/pkg")
  #   is kept.
  # - CLI commands keep only the command, up to 3 lowercase subcommand words
  #   (e.g. "gh pr merge", stopping after a credential word such as "login"
  #   or "password") and flag names. Every other word becomes "[value]"
  #   ("--token=[value]", "-p[value]"), and leading NAME=value env
  #   assignments become "[env]".
  # - An intercepted shell command that isn't a single simple command (pipes,
  #   &&, $(...), heredocs, export) records only its first command word. A
  #   command word that can't be trusted is recorded as "[command]".
  # AI rule reasons in the audit log can quote the command and aren't masked.
  # This protects sensitive data (tokens, passwords, file contents) from
  # appearing in audit logs.
  # Env: MAYBE_DONT_AUDIT_INCLUDE_ARGUMENT_VALUES
  # Default: true
  include_argument_values: true

  # Log rotation settings (applies when path is a file)
  rotation:
    # Max file size in MB before rotation
    # Env: MAYBE_DONT_AUDIT_ROTATION_MAX_SIZE_MB
    # Default: 100
    max_size_mb: 100

    # Number of rotated files to keep
    # Env: MAYBE_DONT_AUDIT_ROTATION_MAX_BACKUPS
    # Default: 5
    max_backups: 5

    # Max age of rotated files in days
    # Env: MAYBE_DONT_AUDIT_ROTATION_MAX_AGE_DAYS
    # Default: 180
    max_age_days: 180

    # Gzip compress rotated files
    # Env: MAYBE_DONT_AUDIT_ROTATION_COMPRESS
    # Default: true
    compress: true

# =============================================================================
# Application Logger
# =============================================================================

logger:
  # Log level
  # Env: MAYBE_DONT_LOGGER_LEVEL
  # Options: debug, info, warn, error
  # Default: info
  level: info

  # Output destination: stdout, stderr, or a filename. A filename is a
  # relative path inside the log directory; absolute paths and paths
  # containing .. are rejected.
  # Env: MAYBE_DONT_LOGGER_PATH
  # Default: stderr
  path: stderr

  # Log rotation settings (applies when path is a file)
  rotation:
    # Max file size in MB before rotation
    # Env: MAYBE_DONT_LOGGER_ROTATION_MAX_SIZE_MB
    # Default: 100
    max_size_mb: 100

    # Number of rotated files to keep
    # Env: MAYBE_DONT_LOGGER_ROTATION_MAX_BACKUPS
    # Default: 5
    max_backups: 5

    # Max age of rotated files in days
    # Env: MAYBE_DONT_LOGGER_ROTATION_MAX_AGE_DAYS
    # Default: 180
    max_age_days: 180

    # Gzip compress rotated files
    # Env: MAYBE_DONT_LOGGER_ROTATION_COMPRESS
    # Default: true
    compress: true

# =============================================================================
# Native Tools (experimental — subject to change or removal)
# =============================================================================

native_tools:
  audit_log:
    # Enable the audit log query tool
    # Env: MAYBE_DONT_NATIVE_TOOLS_AUDIT_LOG_ENABLED
    # Default: true
    enabled: true

    # Max entries returned per query (10-500)
    # Env: MAYBE_DONT_NATIVE_TOOLS_AUDIT_LOG_MAX_ENTRIES
    # Default: 100
    max_entries: 100

  audit_report:
    # Enable the AI-powered audit report tool
    # Env: MAYBE_DONT_NATIVE_TOOLS_AUDIT_REPORT_ENABLED
    # Default: true
    enabled: true

    # Max entries included in report (10-2000)
    # Env: MAYBE_DONT_NATIVE_TOOLS_AUDIT_REPORT_MAX_ENTRIES
    # Default: 1000
    max_entries: 1000

    # AI API timeout in seconds (30-300)
    # Env: MAYBE_DONT_NATIVE_TOOLS_AUDIT_REPORT_TIMEOUT_SECONDS
    # Default: 180
    timeout_seconds: 180

    # Custom system prompt for AI-powered audit report generation.
    # Overrides the built-in prompt. Leave empty to use the default.
    # Env: MAYBE_DONT_NATIVE_TOOLS_AUDIT_REPORT_SYSTEM_PROMPT
    system_prompt: ""

  list_servers:
    # Enable the list downstream servers tool
    # Env: MAYBE_DONT_NATIVE_TOOLS_LIST_SERVERS_ENABLED
    # Default: true
    enabled: true

  list_sessions:
    # Enable the list sessions tool
    # Env: MAYBE_DONT_NATIVE_TOOLS_LIST_SESSIONS_ENABLED
    # Default: true
    enabled: true

# =============================================================================
# Downstream MCP Servers
# =============================================================================

# Each key is a server name used as the tool name prefix (e.g., "github" means
# tools are exposed as github__<tool_name>).
# For http and sse servers, url must be an http or https URL with a host;
# anything else (ws://, wss://, ftp://, or a value with no scheme) fails config
# validation at startup.
downstream_mcp_servers:

  # Example: stdio transport (launches a subprocess). This runs the MCP
  # reference test server, which needs Node.js but no credentials.
  example_stdio:
    # Transport type
    # Options: stdio, http, sse
    type: stdio

    # Command to launch
    command: "npx"

    # Command arguments
    args: ["-y", "@modelcontextprotocol/server-everything"]

    # Environment variables for the subprocess. It inherits only PATH, HOME,
    # USER, LOGNAME, SHELL, TERM, TMPDIR, LANG and LC_ALL from the gateway;
    # use ${VAR} to pass another gateway variable through. stdio only.
    # Env: MAYBE_DONT_DOWNSTREAM_MCP_SERVERS_<NAME>_ENV_<VAR>
    env:
      NODE_ENV: "production"
      GITHUB_TOKEN: "${GITHUB_TOKEN}"

    # Startup timeout in ms (default: 30000)
    startup_timeout_ms: 30000

    # MCP initialization retries (default: 5)
    initialization_retries: 5

    # Delay between retries in ms (default: 100)
    retry_delay_ms: 100

    # Delay before capability discovery in ms (default: 1000 for stdio, 0 for http and sse)
    capability_discovery_delay_ms: 1000

    # Capability discovery retries (default: 3)
    capability_discovery_retries: 3

    # Delay between discovery retries in ms (default: 500)
    capability_retry_delay_ms: 500

    # Offer this server's prompts to agents. Prompt gets are written to the
    # audit log but aren't checked by request or response policy. When false,
    # prompts are left out of prompts/list and a direct get fails as unknown.
    # An env var value that isn't a boolean fails config load.
    # Env: MAYBE_DONT_DOWNSTREAM_MCP_SERVERS_<NAME>_EXPOSE_PROMPTS
    # Default: true
    expose_prompts: true

    # Offer this server's resources and resource templates to agents. Same
    # rules as expose_prompts, for resources/list and resources/read.
    # Env: MAYBE_DONT_DOWNSTREAM_MCP_SERVERS_<NAME>_EXPOSE_RESOURCES
    # Default: true
    expose_resources: true

  # Example: http transport with static auth header
  example_http:
    type: http
    url: "https://example.com/mcp"
    http:
      headers:
        Authorization: "Bearer ${TOKEN}"
    # Follow redirects to a different host, port, or scheme (http and sse only).
    # By default only same-host redirects and http to https upgrades are
    # followed. See MCP Gateway > Downstream Servers > Redirects.
    allow_cross_origin_redirects: false
    # SSE transport also supports sse.headers (same format) but SSE is
    # deprecated in the MCP spec — prefer http transport for new servers.

  # Example: http transport with pass-through authentication
  example_passthrough:
    type: http
    url: "https://api.githubcopilot.com/mcp/"
    auth:
      pass_through:
        enabled: true
        headers:
          - source_header: "X-GitHub-Token"
            target_header: "Authorization"
            format: "Bearer {value}"
```

## Environment Variable Naming

Environment variables follow the pattern `MAYBE_DONT_<YAML_PATH>` where dots and nesting become underscores, converted to uppercase:

- `server.type` &rarr; `MAYBE_DONT_SERVER_TYPE`
- `audit.rotation.max_size_mb` &rarr; `MAYBE_DONT_AUDIT_ROTATION_MAX_SIZE_MB`

Environment variables support `${VAR}` substitution syntax, just like config file values.

### Exceptions

Some environment variables don't follow the YAML path convention:

| Variable | Purpose |
|----------|---------|
| `MAYBE_DONT_CONFIG_DIR` | Override the config directory |
| `MAYBE_DONT_LOG_DIR` | Override the log directory |
| `MAYBE_DONT_CONFIG_FILE_NAME` | Override the config filename (default: `maybe-dont.yaml`) |
| `MAYBE_DONT_CLIENT_ID` | Client identifier for CLI audit attribution |
