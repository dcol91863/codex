# Configuration

For basic configuration instructions, see [this documentation](https://developers.openai.com/codex/config-basic).

For advanced configuration instructions, see [this documentation](https://developers.openai.com/codex/config-advanced).

For a full configuration reference, see [this documentation](https://developers.openai.com/codex/config-reference).

## Connecting to MCP servers

Codex can connect to MCP servers configured in `~/.codex/config.toml`. See the configuration reference for the latest MCP server options:

- https://developers.openai.com/codex/config-reference

### MCP environment variables

When configuring `mcp_servers`, use MCP environment fields instead of shell-style
expansion in `args`.

- `args` are passed as literal argv entries (no `$VAR` / `${VAR}` expansion).
- For stdio servers, pass secrets via `env_vars` (copy from parent environment)
  or `env` (set explicit key/value pairs).
- For streamable HTTP servers, use `bearer_token_env_var` and/or
  `env_http_headers`.

Example (stdio):

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp", "--api-key", "$API_KEY_CONTEXT7_MCP"]
env_vars = ["API_KEY_CONTEXT7_MCP"]
```

For flags that need a secret value, set that value in `env` or rely on server-
specific env vars from `env_vars`. Do not expect `"$API_KEY_CONTEXT7_MCP"` in
`args` to be expanded.

Example (streamable HTTP):

```toml
[mcp_servers.internal]
url = "https://mcp.example.com"
bearer_token_env_var = "INTERNAL_MCP_TOKEN"

[mcp_servers.internal.env_http_headers]
"X-Api-Key" = "INTERNAL_MCP_API_KEY"
```

Environment variable values are resolved when the MCP client/server process is
initialized.

Note: `shell_environment_policy` controls shell tool execution, not MCP server
environment wiring. MCP environment values come from `env`, `env_vars`,
`bearer_token_env_var`, and `env_http_headers`.

## Apps (Connectors)

Use `$` in the composer to insert a ChatGPT connector; the popover lists accessible
apps. The `/apps` command lists available and installed apps. Connected apps appear first
and are labeled as connected; others are marked as can be installed.

## Notify

Codex can run a notification hook when the agent finishes a turn. See the configuration reference for the latest notification settings:

- https://developers.openai.com/codex/config-reference

## JSON Schema

The generated JSON Schema for `config.toml` lives at `codex-rs/core/config.schema.json`.

## Notices

Codex stores "do not show again" flags for some UI prompts under the `[notice]` table.

Ctrl+C/Ctrl+D quitting uses a ~1 second double-press hint (`ctrl + c again to quit`).
