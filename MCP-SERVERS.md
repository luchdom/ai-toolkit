# MCP Servers

Use this document to configure Model Context Protocol (MCP) servers for a selected agent environment. [External Tools](EXTERNAL-TOOLS.md) covers companion executables. The [external skill guide](EXTERNAL-SKILLS.md) covers pinned skill imports.

Toolkit and external skill sync do not register MCP servers, change agent configuration, run login flows, or initialize a memory store. Configure only the servers needed for the current environment. Keep credentials in the environment or the agent's supported credential store, never in this repository.

## Setup and Verification

1. Follow [platform support](docs/platform-support.md), then install the required runtime or binary.
2. Inspect the linked official documentation and existing agent registration before adding a server. Plugin-managed servers should stay managed by that plugin.
3. Apply the chosen agent's configuration and complete its authentication flow when needed.
4. Restart the agent session when required, verify the server registration, and exercise a read-only operation through its actual tools. A skill file or a configured URL alone does not prove connectivity.

These examples document manual setup. A shared MCP setup script is intentionally deferred until repeated configuration steps justify one; credentials, login, indexing, and mining remain explicit operations.

## Servers

### CodeGraph

Install the [CodeGraph CLI](EXTERNAL-TOOLS.md#codegraph) and initialize only the selected repository. Print its Codex configuration for review:

```text
codegraph install --print-config codex
```

Apply the reviewed configuration using the [upstream instructions](https://github.com/colbymchenry/codegraph). Keep `.codegraph/` indexes outside tracked source. Existing toolkit instruction markers preserve unrelated content, but configuration or instruction changes still require the selected setup scope.

### Playwright

Link:

- [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

Use when:

- You explicitly want MCP-based browser automation rather than Playwright CLI skills.

Official examples:

```powershell
claude mcp add playwright npx @playwright/mcp@latest
codex mcp add playwright npx "@playwright/mcp@latest"
```

Codex config alternative from the repository README:

```toml
[mcp_servers.playwright]
command = "npx"
args = ["@playwright/mcp@latest"]
```

### PostHog

Use the [PostHog MCP server](https://posthog.com/docs/model-context-protocol) for remote product tools and the official agent skills. Follow the client setup guide for [Codex](https://posthog.com/docs/model-context-protocol/codex) or [Claude Code](https://posthog.com/docs/model-context-protocol/claude-code), or use the [PostHog AI plugin](https://github.com/PostHog/ai-plugin) to connect. Prefer the [CLI](EXTERNAL-TOOLS.md#posthog-cli) for local command workflows.

Toolkit sync installs the [PostHog skill](src/skills/posthog/SKILL.md) in Codex and Claude Code. It searches with `learn -s "<task keywords>"` and loads the matching `posthog:` skill from the server. The [official catalog](https://github.com/PostHog/posthog/releases/tag/agent-skills-latest) covers product guidance such as event tracking, feature flags, experiments, dashboards, and AI observability.

The [PostHog Skills Store](https://posthog.com/docs/skills) also hosts versioned team skills and bundled files. Load project skills from the `project:` catalog and manage them with the `skill-*` tools when requested.

For a self-hosted instance, configure the MCP server URL in the client. The Claude Code plugin reads `POSTHOG_MCP_URL` from the environment. Windows PowerShell:

```powershell
$env:POSTHOG_MCP_URL = "https://mcp.your-posthog-instance.com/mcp"
```

macOS / zsh:

```sh
export POSTHOG_MCP_URL="https://mcp.your-posthog-instance.com/mcp"
```

For Codex, use the self-hosted URL in its local MCP configuration. Use the official authentication flow. Keep credentials in the client's authentication storage.

### Linear

Link:

- [Linear MCP server docs](https://linear.app/docs/mcp)

Recommended for:

- issue intake and status updates in repos that use Linear as the autonomous work queue

Official Codex setup from the Linear docs:

```powershell
codex mcp add linear --url https://mcp.linear.app/mcp
codex mcp login linear
```

The Linear docs also note that some Codex versions require the remote MCP feature to be enabled in `~/.codex/config.toml`.

Verify the registration after login:

```text
codex mcp get linear
```

Before adding a server in Claude Code or Codex, look for Linear access that already exists, in this order:

1. Linear MCP tools in the current session, from a direct registration or a connector.
2. The `linear` app in Executor. Its tools appear as `tools.linear.mcp.*` in `executor search "linear"`.
3. A Linear CLI on `PATH`, when one is installed.

Register a separate server only when none of these is available. For Claude Code, use user scope so every project can reach it, then run `/mcp`, select `linear`, and complete the browser login:

```text
claude mcp add --transport http --scope user linear https://mcp.linear.app/mcp
claude mcp get linear
```

The imported `linear` skill's own setup step shows only the Codex commands. Follow the order above instead.

The Linear entry in the [import manifest](external-skills.toml) provides workflow instructions for Codex and Claude Code. The server supplies issue access. Older installed skill instructions may mention `rmcp_client` or `codex --enable rmcp_client`. Treat those as version-specific guidance and check the current agent documentation before changing feature settings.

## Recovery

If a server fails, inspect its configured command or URL, required environment variable names, local runtime version, and authentication status. Preserve unrelated server registrations. Remove or restore only the exact registration changed by the selected setup, using the agent or plugin's supported command. Do not delete the whole agent configuration or copy cached credentials between machines.
