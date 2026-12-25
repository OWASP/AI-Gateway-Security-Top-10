---

layout: col-sidebar
title: "AIG08:2026 Unauthorized Tool Execution"
tags: aigatewaytopten

---

# AIG08:2026 Unauthorized Tool Execution

> The gateway runs MCP servers, stdio commands and tools that callers were never entitled to, which turns tool brokering into command execution.

**Threat actors:** **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Modern gateways broker tool use. They register MCP servers, expose them to keys and teams and relay tool calls from models and agents. Some support the MCP stdio transport, in which the gateway starts a local process from a configured command and arguments.

Unauthorized Tool Execution occurs when a caller makes the gateway start processes, connect to MCP servers and invoke tools outside what an administrator approved. Stdio servers are processes on the gateway host, so every path that accepts a stdio configuration from a user without the admin role is remote command execution.

## Common Weaknesses

- Preview, test and creation endpoints that accept a full MCP server configuration including `command`, `args` and `env` from any authenticated user.
- Tool access checked against the server name and toolset name in the request instead of the grants of the caller.
- MCP servers that pass requests through without authentication.
- One shared service token used for every caller, which makes the gateway a confused deputy.

## Impact

- Remote code execution on the gateway host with the privileges of the gateway.
- Use of tools and connected systems (repositories, tickets, cloud APIs) outside the authority of the caller.
- Actions in downstream systems attributed to the service identity of the gateway instead of the end user.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] A route open to users without the admin role accepts stdio configuration.
- [ ] A route open to users without the admin role connects to an MCP server the caller supplies.
- [ ] Tool calls are authorised against what the request names instead of the grants of the key and user.
- [ ] Downstream tools receive a shared gateway credential instead of the delegated identity of the end user.

## How to Prevent

**Lock down stdio**

- Disable stdio MCP servers on shared gateways. Where stdio is required, allow only commands from a fixed allowlist that an administrator registers.
- Restrict MCP preview and test endpoints to administrators.

**Authorise every tool call**

- Keep a deny by default allowlist of MCP servers and tools per key, team and user, enforced on every call.
- Pin approved tool schemas by hash and alert on changes.

**Propagate identity**

- Pass the delegated OAuth identity of the end user to downstream tools instead of shared service tokens.

## Example Attack Scenarios

### Scenario 1: Preview endpoint runs a shell

A low privilege user calls the MCP connection test endpoint with a stdio configuration whose command is `sh` and whose arguments download and run a script. The gateway spawns it as a subprocess.

### Scenario 2: Toolset name confusion

A key granted one MCP server sends a Responses API request that names a toolset from another server. The gateway resolves the toolset and calls tools the key was never granted.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-42271 / GHSA-v4p8-mg3p-g94g](https://github.com/BerriAI/litellm/security/advisories/GHSA-v4p8-mg3p-g94g) | High | `POST /mcp-rest/test/connection` and `POST /mcp-rest/test/tools/list` accepted stdio `command`, `args` and `env` from any holder of a valid key and spawned the command on the proxy host. |
| LiteLLM | [CVE-2026-30623 / GHSA-gw7c-8jfv-4mj2](https://github.com/advisories/GHSA-gw7c-8jfv-4mj2) | Critical | MCP server creation accepted arbitrary `command` and `args` values in JSON configuration and executed them on the host without validation. |
| Bifrost | [GHSA-86gf-xh3g-rvxq](https://github.com/maximhq/bifrost/security/advisories/GHSA-86gf-xh3g-rvxq) | Critical | Bifrost MCP stdio remote code execution. |

## Related Weaknesses

- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html)
- [CWE-306: Missing Authentication for Critical Function](https://cwe.mitre.org/data/definitions/306.html)
- [CWE-863: Incorrect Authorization](https://cwe.mitre.org/data/definitions/863.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG08-2026-Unauthorized-Tool-Execution.md)
