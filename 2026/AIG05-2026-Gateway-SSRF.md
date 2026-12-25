---

layout: col-sidebar
title: "AIG05:2026 - Gateway Server-Side Request Forgery"
tags: aigatewaytopten

---

# AIG05:2026 Gateway Server-Side Request Forgery

> The gateway's outbound HTTP client is steered to internal services or cloud metadata through endpoint overrides, media URLs, webhooks or MCP server URLs.

**Threat actors:** **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Making outbound HTTP requests is the core function of an AI gateway. It calls provider APIs, fetches images and documents referenced in prompts, downloads generated media, delivers webhooks and callbacks, and connects to MCP servers. Each of these takes a URL or host that may come, directly or indirectly, from a caller.

Gateway SSRF occurs when a caller can make the gateway send a request to a destination of their choosing, such as `169.254.169.254`, `127.0.0.1` or an internal service. Because the gateway usually runs with cloud credentials and broad network reach, SSRF from a gateway commonly leads to credential theft and lateral movement.

## Common Weaknesses

- Endpoint overrides (`api_base`, `base_url`, provider-specific host fields) accepted from the request body, including nested objects that bypass top-level checks.
- URL fetchers for images, files and generated media that do not validate the resolved IP address.
- Host checks performed at validation time but not at connection time (DNS rebinding), or not re-applied to redirects.
- Incomplete IP deny-lists that miss ranges such as CGNAT, IPv6 transition addresses or site-local addresses.

## Impact

- Theft of cloud instance credentials from metadata services.
- Access to internal APIs, databases, admin panels and internal MCP servers.
- Exfiltration of provider credentials sent along with redirected requests.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Any client-supplied field can change the host of an outbound request.
- [ ] Media, file or webhook URLs are fetched without resolving and checking the destination IP at connect time.
- [ ] Redirects are followed without re-validating the destination.
- [ ] The gateway host can reach the cloud metadata service and internal networks without egress controls.

## How to Prevent

**Remove client control of destinations**

- Take provider endpoints only from administrator configuration; reject endpoint fields in client requests.

**Validate at the socket**

- Use one shared outbound client for every fetch path that resolves DNS, blocks loopback, private, link-local, CGNAT and metadata ranges at connect time, and re-checks every redirect.
- Pin the resolved address for the lifetime of the connection.

**Constrain the network**

- Enforce egress allowlists to approved provider domains at the network layer.
- Require IMDSv2 (or the cloud equivalent) and block metadata access from gateway workloads that do not need it.

## Example Attack Scenarios

### Scenario 1: Nested endpoint override

The gateway blocks `api_base` at the top level of the request body, but builds its outbound router from a nested `user_config` object. An authenticated user places `api_base` inside `user_config` and the gateway sends the request to an internal host.

### Scenario 2: DNS rebinding against an MCP URL

A user registers an MCP server URL whose hostname first resolves to a public address and then to an internal one. The gateway validates the first answer and connects using the second, listing and invoking tools on an internal MCP server.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-59823 / GHSA-hx8v-g79f-8w5f](https://github.com/BerriAI/litellm/security/advisories/GHSA-hx8v-g79f-8w5f) | Medium | An authenticated caller could smuggle `api_base` inside `user_config`, which the request-body guard did not inspect, redirecting the proxy's outbound request to an arbitrary host. |
| IBM ContextForge MCP Gateway | [CVE-2026-136657 / GHSA-53pm-5288-63jw](https://github.com/advisories/GHSA-53pm-5288-63jw) | Medium | Improper pinning of resolved addresses for user-supplied MCP server URLs allowed SSRF to list and invoke tools on internal MCP servers reachable from the gateway. |
| MLflow AI Gateway | [CVE-2026-142248 / GHSA-qf5j-83rp-56x3](https://github.com/advisories/GHSA-qf5j-83rp-56x3) | Low | Gateway users could set `aws_bedrock_runtime_endpoint` in request payloads to loopback or private addresses, making the server send provider requests to internal hosts. |

## Related Weaknesses

- [CWE-918: Server-Side Request Forgery (SSRF)](https://cwe.mitre.org/data/definitions/918.html)
- [CWE-441: Unintended Proxy or Intermediary ('Confused Deputy')](https://cwe.mitre.org/data/definitions/441.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG05-2026-Gateway-SSRF.md)
