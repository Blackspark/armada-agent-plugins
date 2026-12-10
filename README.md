# Blackspark Armada — agent plugins

The packages that plug **Armada** into an AI agent: the agent workflows and
the MCP connection each one carries, installable into Claude Code, Claude Desktop,
claude.ai and Codex from this one repository.

| Plugin | What it is |
|---|---|
| [`armada-t1`](plugins/armada-t1) | Agent workflows for Canadian T1 tax files — the `gather` intake skill, with its MCP connection to Armada T1. |

Earlier versions came as two plugins, the second holding the connection. From
4.6.0 the connection is part of `armada-t1`; if the connection plugin is still
installed from before, remove it.

## Install

```sh
# Claude Code
/plugin marketplace add Blackspark/armada-agent-plugins
/plugin install armada-t1@armada

# Codex
codex plugin marketplace add https://github.com/Blackspark/armada-agent-plugins.git
codex plugin add armada-t1@armada
```

You need an Armada T1 account, granted by your firm's Armada administrator.
A firm not yet on Armada requests access at <https://www.blacksparkcorp.com>.
On first use you sign in at Armada ID with your own account; the plugins ship
no credentials. Each plugin's README describes exactly what it runs, sends and
connects to.

## Any MCP client

The plugins are a convenience, not a requirement. Any agent with an HTTP MCP
client and OAuth 2.1 support can connect to Armada T1 directly:

- Server: `https://t1.blacksparkcorp.com/mcp/` (Streamable HTTP).
- Sign-in: OAuth 2.1 at Armada ID, with dynamic client registration and PKCE.
  There is no API key or client secret, and you sign in as yourself.
- Check the connection with the `whoami` tool, which names the deployment.
- The `gather` skill text in `plugins/armada-t1/skills/gather/` is optional.
  Without it the agent has the tools' summaries but not the intake rules or
  the full tool contracts.

Step-by-step setup: <https://id.blacksparkcorp.com/help/armada-t1/mcp>.

## Updates

This repository is generated from Blackspark's release pipeline — one commit
per Armada release. Claude Code and Codex pick up a new version with
`claude plugin update armada-t1@armada` / `codex plugin update armada-t1@armada`;
the Claude directory serves it automatically.

## Links

- Blackspark: <https://www.blacksparkcorp.com>
- Privacy policy: <https://id.blacksparkcorp.com/privacy>
- Terms: <https://id.blacksparkcorp.com/terms>
- Documentation: <https://id.blacksparkcorp.com/help/armada-t1> — setup for Claude, Codex and any other MCP client
- Request access (a firm not yet on Armada): <https://www.blacksparkcorp.com>
- Support: <support@blacksparkcorp.com>
