![NotHoly MCP security tools: recon, CVE lookup and knowledge-base search inside Claude Code, Cursor and any MCP client for pentest and bug bounty](assets/hero.svg)

# NotHoly — MCP security tools

> Give your agent offensive-security tools over MCP: knowledge-base search, a
> CVE and advisory mirror, passive recon (plus one opt-in port scan), web and
> file analysis. Hosted at `https://api.notholy.com/mcp` over Streamable HTTP,
> bearer-key auth. Works in Claude Code, Cursor and any Model Context Protocol
> client.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/protocol-MCP-informational)](https://modelcontextprotocol.io)
[![Docs](https://img.shields.io/badge/docs-docs.notholy.com-blue)](https://docs.notholy.com/en/mcp/remote)

**[What you get](#what-the-tools-do) · [Add to a client](#add-the-server-to-your-client) · [Example agent](#example-use-it-from-an-agent) · [Safety model](#safety-model) · [Cookbook](https://github.com/notholylabs/notholy-cookbook)**

---

## What the tools do

The hosted NotHoly MCP server gives an LLM agent intel tools it can call while it
works a pentest, bug-bounty or OSINT task. The families (current tool names; the
pre-November-2026 names still work in `tools/call`):

- **Knowledge base** — `cke_search`, `cke_read`: search and read a curated
  security corpus (OWASP, PayloadsAllTheThings, GTFOBins, LOLBAS, MITRE
  ATT&CK/CWE/CAPEC, nmap NSE and more); each hit carries its source licence.
- **CVE and advisories** — `vuln_lookup`, `vuln_search`, `vuln_advisories`:
  consolidated CVE records (CVSS, EPSS, CISA KEV, affected products) and OSV
  advisories for a package version.
- **Web** — `web_search`, `web_read`, `web_darkweb`, `web_onion`: search, read a
  public page as Markdown, and (where enabled) dark-web index search and Tor page
  reads.
- **OSINT and network** — `recon_ip`, `recon_domain`, `recon_asn` (passive: geo,
  ASN, DNS, WHOIS/RDAP, MX/SPF/DMARC) and `recon_ports` (the one **active** tool:
  a TCP port scan, only for hosts you may test).
- **File analysis** — `file_analyze`: static analysis of a local file (up to 4 MB).
- **Skills** — `skill_search`, `skill_get`, `skill_run`.

Results come back as JSON and are marked untrusted outside data. The
authoritative, current list and schemas live at
[docs.notholy.com/en/mcp/remote](https://docs.notholy.com/en/mcp/remote).

## Add the server to your client

Get a key at [notholy.com](https://notholy.com) (**API keys**; it starts with
`nh_live_`) and export it:

```bash
export NOTHOLY_API_KEY="nh_live_..."
```

**Remote (Streamable HTTP).** Claude Code:

```bash
claude mcp add --transport http notholy https://api.notholy.com/mcp \
  --header "Authorization: Bearer $NOTHOLY_API_KEY"
```

By configuration — `.mcp.json`, `~/.claude.json`, or `.cursor/mcp.json`:

```json
{"mcpServers": {"notholy": {"type": "http", "url": "https://api.notholy.com/mcp", "headers": {"Authorization": "Bearer ${NOTHOLY_API_KEY}"}}}}
```

**Local (stdio)** via the `notholy` CLI (bridges to the same endpoint):

```bash
claude mcp add notholy -- notholy mcp
```

See [`examples/mcp_config.jsonc`](examples/mcp_config.jsonc) for both shapes.

## Example: use it from an agent

With the server added, the model calls the tools on its own. A bug-bounty prompt
that leans on them:

> "For `acme-staging.test` (my scope): pull recent CVEs for the stack you find,
> search the knowledge base for test methodology, and draft a triage list.
> Passive only."

The agent calls `recon_domain`, `vuln_search` and `cke_search`, then writes the
triage. See [`examples/agent_prompt.md`](examples/agent_prompt.md) for more.

## Safety model

- **Passive and read-only, with one exception.** The intel tools gather data and
  do not send active traffic at third-party systems — except `recon_ports`, a TCP
  port scan you invoke deliberately, and only against hosts you may test.
- **Scope is yours to set.** Nothing here is authorization. Work your own assets,
  a client scope you are engaged for, or a program's stated rules.
- **Keys and metering.** One `nh_live_` key works for the API and the MCP server;
  calls may be metered per call against your balance. Never commit a key.

More workflows in the [NotHoly Cookbook](https://github.com/notholylabs/notholy-cookbook).
MIT licensed.
