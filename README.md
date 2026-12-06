![NotHoly MCP security tools: recon, CVE lookup and knowledge-base search inside Claude Code, Cursor and any MCP client for pentest and bug bounty](assets/hero.svg)

# NotHoly — MCP security tools

> Give your agent read-only offensive-security tools over MCP: knowledge-base
> search, a CVE and advisory mirror, passive recon, and file analysis. Works in
> Claude Code, Cursor and any Model Context Protocol client.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/protocol-MCP-informational)](https://modelcontextprotocol.io)
[![Docs](https://img.shields.io/badge/docs-docs.notholy.com-blue)](https://docs.notholy.com)

**[What you get](#what-the-tools-do) · [Add to a client](#add-the-server-to-your-client) · [Example agent](#example-use-it-from-an-agent) · [Safety model](#safety-model) · [Cookbook](https://github.com/notholylabs/notholy-cookbook)**

---

## What the tools do

The NotHoly MCP server exposes read-only intel tools that an LLM agent can call
while it works a pentest, bug-bounty or OSINT task. The categories:

- **Knowledge base** — search curated offensive-security material (techniques,
  writeups, tool docs) — e.g. `kb_search`.
- **CVE and advisories** — look up and search a CVE mirror with KEV/EPSS context
  — e.g. `cve_lookup`, `cve_search`, `advisory_query`.
- **Passive recon** — domain, IP, ASN and port intel, and fetching public pages
  through an SSRF-protected egress — e.g. `recon_domain`, `recon_ip`,
  `recon_asn`, `recon_ports`, `read_url`.
- **File analysis** — inspect an uploaded artifact in a sandbox — e.g.
  `analyze_file`.

Tool names, counts and schemas are defined by the service and can change, so the
authoritative, current list lives at **https://docs.notholy.com** — read it
there rather than trusting a number in a README.

## Add the server to your client

The `notholy` CLI writes the config for your MCP client:

```bash
notholy mcp add        # configures Claude Code / Cursor for you
```

Prefer to do it by hand? The config is a standard MCP `mcpServers` entry. The
exact command, URL and auth are in the docs
([docs.notholy.com](https://docs.notholy.com)); the shape looks like:

```jsonc
// ~/.config/<your-client>/mcp.json  — see docs for the exact command/url
{
  "mcpServers": {
    "notholy": {
      // transport, command/url and how the key is passed are documented;
      // the key is your nh_... key, never committed to a repo.
      "env": { "NOTHOLY_API_KEY": "nh_..." }
    }
  }
}
```

## Example: use it from an agent

With the server added, the model calls the tools on its own. A bug-bounty prompt
that leans on them:

> "For `acme-staging.test` (my scope): pull recent CVEs for the stack you find,
> search the KB for test methodology, and draft a triage list. Passive only."

The agent calls `recon_domain`, `cve_search` and `kb_search`, then writes the
triage. See [`examples/agent_prompt.md`](examples/agent_prompt.md) for a longer
one and [`examples/mcp_config.jsonc`](examples/mcp_config.jsonc) for the config
skeleton.

## Safety model

- **Read-only by design.** The hosted tools gather intel. They do not scan,
  exploit or send active traffic at third-party systems.
- **Active steps run on your machine.** The `notholy` CLI runs local commands
  with your approval; the server never does.
- **Scope is yours to set.** Nothing here is authorization. Work your own
  assets, a client scope you are engaged for, or a program's stated rules.

More workflows in the [NotHoly Cookbook](https://github.com/notholylabs/notholy-cookbook).
MIT licensed.
