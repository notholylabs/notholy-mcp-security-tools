# Example agent prompts (MCP tools enabled)

Paste these into an MCP-enabled client (Claude Code, Cursor) after adding the
NotHoly server. They use passive, read-only tools against a scope you own.

## Bug-bounty triage

> Scope: `acme-staging.test` (mine). Run passive recon on the domain, pull
> recent CVEs for any stack you identify, search the knowledge base for test
> methodology on the top finding, and give me a triaged list with a one-line
> CVSS rationale each. Passive only — no active traffic.

## CVE-driven review

> Look up `CVE-2024-XXXXX`, summarize the bug class and affected versions, pull
> the advisory and KEV/EPSS context, and tell me what to check in a codebase I
> own that uses that library.

## RE assist

> I will paste a decompiled function. Search the KB for the matching bug
> pattern, name the vulnerability class, and outline a safe PoC on my own build.

Every one of these ends in a human decision. The model gathers and drafts; you
run anything active, on your scope.
