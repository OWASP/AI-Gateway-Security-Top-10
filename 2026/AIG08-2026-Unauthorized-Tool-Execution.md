---

layout: col-sidebar
title: "AIG08:2026 - Unauthorized Tool Execution"
tags: aigatewaytopten

---

# AIG08:2026 Unauthorized Tool Execution

> The gateway runs MCP servers, stdio commands or tools that callers were not entitled to, turning tool brokering into command execution.

**Threat actors:** **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Modern gateways broker tool use: they register MCP servers, expose them to keys and teams, and relay tool calls from models and agents. Some support the MCP stdio transport, in which the gateway starts a local process from a configured command and arguments.

Unauthorized Tool Execution occurs when a caller can make the gateway start processes, connect to MCP servers or invoke tools outside what an administrator approved. Because stdio servers are processes on the gateway host, any path that accepts a stdio configuration from a non-admin is effectively remote command execution.

## Common Weaknesses

- Preview, test or creation endpoints that accept a full MCP server configuration, including `command`, `args` and `env`, from any authenticated user.
- Tool access checked by server name or toolset name supplied in the request instead of by the caller's grants.
- MCP servers set to pass through requests without authentication.
- Shared service tokens used for every caller, making the gateway a confused deputy.

## Impact

- Remote code execution on the gateway host with the gateway's privileges.
- Use of tools and connected systems (repositories, tickets, cloud APIs) outside the caller's authority.
- Actions in downstream systems attributed to the gateway's service identity instead of the end user.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Any non-admin route accepts stdio configuration or connects to a caller-supplied MCP server.
- [ ] Tool calls are authorised against what the request names rather than against the key's and user's grants.
- [ ] Downstream tools receive a shared gateway credential rather than the end user's delegated identity.

## How to Prevent

**Lock down stdio**

- Disable stdio MCP servers on shared gateways, or allow only administrator-registered commands from a fixed allowlist.
- Restrict MCP preview and test endpoints to administrators.

**Authorise every tool call**

- Maintain a deny-by-default allowlist of MCP servers and tools per key, team and user, enforced on every call.
- Pin approved tool schemas by hash and alert on changes.

**Propagate identity**

- Pass the end user's delegated OAuth identity to downstream tools instead of shared service tokens.

## Example Attack Scenarios

### Scenario 1: Preview endpoint runs a shell

A low-privilege user calls the MCP connection test endpoint with a stdio configuration whose command is `sh` and whose arguments download and run a script. The gateway spawns it as a subprocess.

### Scenario 2: Toolset name confusion

A key granted one MCP server sends a Responses API request that names a toolset from another server. The gateway resolves the toolset and calls tools the key was never granted.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-42271 / GHSA-v4p8-mg3p-g94g](https://github.com/BerriAI/litellm/security/advisories/GHSA-v4p8-mg3p-g94g) | High | `POST /mcp-rest/test/connection` and `POST /mcp-rest/test/tools/list` accepted stdio `command`, `args` and `env` from any holder of a valid key and spawned the command on the proxy host. |
| LiteLLM | [CVE-2026-30623 / GHSA-gw7c-8jfv-4mj2](https://github.com/advisories/GHSA-gw7c-8jfv-4mj2) | Critical | MCP server creation accepted arbitrary `command` and `args` values in JSON configuration and executed them on the host without validation. |
| Bifrost | [GHSA-86gf-xh3g-rvxq](https://github.com/maximhq/bifrost/security/advisories/GHSA-86gf-xh3g-rvxq) | Critical | Bifrost MCP stdio remote code execution. |

## Related Weaknesses

- [CWE-78: Improper Neutralization of Special Elements used in an OS Command](https://cwe.mitre.org/data/definitions/78.html)
- [CWE-306: Missing Authentication for Critical Function](https://cwe.mitre.org/data/definitions/306.html)
- [CWE-863: Incorrect Authorization](https://cwe.mitre.org/data/definitions/863.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG08-2026-Unauthorized-Tool-Execution.md)
