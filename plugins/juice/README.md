# Juice Agent Plugin

Juice is the taste model for coding agents — packaged following the [Agent Plugins](https://agent-plugins.org/) 1.0 specification (**Skill + Stateless Streamable HTTP MCP**).

- **MCP Endpoint:** `https://api.tryjuice.ai/mcp` (Stateless Streamable HTTP + OAuth 2.1 with PKCE)
- **Docs:** https://tryjuice.ai/platform/docs/agents

## Quick Install

### One-line installer (Claude Code, Codex, Cursor, Antigravity & `~/.agent-plugins`)
```sh
curl -fsSL https://tryjuice.ai/platform/plugins/juice/install.sh | sh
```

### Manual MCP setup
- **Claude Code:** `claude mcp add --transport http juice https://api.tryjuice.ai/mcp`
- **Codex:** `codex mcp add juice --url https://api.tryjuice.ai/mcp && codex mcp login juice`
- **Cursor / Agent Plugins:** Copy this folder to `~/.cursor/plugins/local/juice` or `~/.agent-plugins/juice`.

The first time your agent calls Juice, your browser opens Juice's OAuth screen so you can sign in and authorize with one click — no API keys to copy or manage.
