---

layout: col-sidebar
title: "AIG05:2026 Gateway Server Side Request Forgery"
tags: aigatewaytopten

---

# AIG05:2026 Gateway Server Side Request Forgery

> Endpoint overrides, media URLs, webhooks and MCP server URLs steer the outbound HTTP client of the gateway to internal services and cloud metadata.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Making outbound HTTP requests is the core function of an AI gateway. It calls provider APIs, fetches images and documents referenced in prompts, downloads generated media, delivers webhooks and connects to MCP servers. Each of these takes a URL that a caller controls directly through the request and indirectly through content the gateway reads.

Gateway SSRF occurs when a caller makes the gateway send a request to a destination of their choosing, such as `169.254.169.254`, `127.0.0.1` and internal services. The gateway runs with cloud credentials and broad network reach, so SSRF from a gateway leads to credential theft and lateral movement.

## Common Weaknesses

- Endpoint overrides such as `api_base`, `base_url` and provider host fields accepted from the request body, including nested objects that bypass top level checks.
- URL fetchers for images, files and generated media that do not validate the resolved IP address.
- Hostname checks that skip DNS resolution.
- Checks done at validation time without a second check at connection time (DNS rebinding).
- Redirects followed without a new check.
- OAuth endpoints taken from the discovery document of an MCP server without validation.
- IP deny lists that miss ranges such as CGNAT, IPv6 transition addresses and `0.0.0.0`.

## Impact

- Theft of cloud instance credentials from metadata services.
- Access to internal APIs, databases, admin panels and internal MCP servers.
- Exfiltration of provider credentials sent along with redirected requests.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] A client supplied field changes the host of an outbound request.
- [ ] Media, file and webhook URLs are fetched without resolving and checking the destination IP at connect time.
- [ ] Redirects are followed without validating the new destination.
- [ ] OAuth endpoints from MCP discovery documents are used without validation.
- [ ] The gateway host reaches the cloud metadata service and internal networks without egress controls.

## How to Prevent

**Remove client control of destinations**

- Take provider endpoints only from administrator configuration and reject endpoint fields in client requests.
- Set the OAuth endpoints of MCP servers explicitly instead of taking them from discovery.

**Validate at the socket**

- Route every fetch path through one shared outbound client. It resolves DNS, blocks loopback, private, link local, CGNAT and metadata ranges at connect time and checks every redirect again.
- Pin the resolved address for the lifetime of the connection.

**Constrain the network**

- Enforce egress allowlists to approved provider domains at the network layer.
- Require IMDSv2 and block metadata access from gateway workloads that do not need it.

## Example Attack Scenarios

### Scenario 1: Nested endpoint override

The gateway blocks `api_base` at the top level of the request body but builds its outbound router from a nested `user_config` object. An authenticated user places `api_base` inside `user_config` and the gateway sends the request to an internal host.

### Scenario 2: DNS rebinding against an MCP URL

A user registers an MCP server URL whose hostname first resolves to a public address and then to an internal one. The gateway validates the first answer and connects with the second. It then lists and invokes tools on an internal MCP server.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-59823 / GHSA-hx8v-g79f-8w5f](https://github.com/BerriAI/litellm/security/advisories/GHSA-hx8v-g79f-8w5f) | Medium | The request body guard did not inspect `user_config`. An authenticated caller could place `api_base` inside it and redirect the outbound request of the proxy to an arbitrary host. |
| LiteLLM | [GHSA-p8hg-wgxh-3m7x](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x) | High | Token and registration endpoints from the discovery document of an OAuth MCP server were used without checks. Unauthenticated OAuth routes then sent requests to internal and metadata addresses named by that server and returned the responses. The attack needs an OAuth MCP server that relies on discovery and that the attacker controls. |
| New API | [CVE-2025-59146 / GHSA-xxv6-m6fx-vfhh](https://github.com/advisories/GHSA-xxv6-m6fx-vfhh) | High | A feature that fetched user submitted URLs did not validate them. Any registered user could make the server request internal services and cloud metadata endpoints. |
| New API | [CVE-2026-33655 / GHSA-6qcr-qxgr-m7fv](https://github.com/advisories/GHSA-6qcr-qxgr-m7fv) | High | With `ApplyIPFilterForDomain` disabled by default, hostnames in Webhook, Bark and Gotify notification URLs were not resolved and checked. Authenticated users could point them at internal and metadata addresses. |
| IBM ContextForge MCP Gateway | [CVE-2026-136657 / GHSA-53pm-5288-63jw](https://github.com/advisories/GHSA-53pm-5288-63jw) | Medium | The gateway did not pin resolved addresses for user supplied MCP server URLs. This allowed SSRF that listed and invoked tools on internal MCP servers reachable from the gateway. |
| MLflow AI Gateway | [CVE-2026-142248 / GHSA-qf5j-83rp-56x3](https://github.com/advisories/GHSA-qf5j-83rp-56x3) | Low | Gateway users could set `aws_bedrock_runtime_endpoint` in request payloads to loopback and private addresses, which made the server send provider requests to internal hosts. |

## Related Weaknesses

- [CWE-918: Server Side Request Forgery (SSRF)](https://cwe.mitre.org/data/definitions/918.html)
- [CWE-441: Unintended Proxy and Intermediary (Confused Deputy)](https://cwe.mitre.org/data/definitions/441.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG05-2026-Gateway-SSRF.md)
