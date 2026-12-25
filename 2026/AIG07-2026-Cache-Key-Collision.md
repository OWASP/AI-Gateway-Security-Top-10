---

layout: col-sidebar
title: "AIG07:2026 - Cache Key Collision"
tags: aigatewaytopten

---

# AIG07:2026 Cache Key Collision

> Flawed construction of session, identity or response cache keys lets one caller receive another caller's identity or cached responses.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Gateways cache aggressively to reduce latency and cost: identity lookups (OIDC userinfo, key metadata), exact-match response caches, and semantic caches keyed on embeddings. A cache returns whatever is stored under a key, so the key must capture everything that makes a result specific to one caller.

Cache Key Collision occurs when two different callers or contexts produce the same cache key. Keys built from token prefixes, from the prompt alone, or without the host, tenant or permission scope let an attacker inherit a cached identity or receive responses generated for someone else.

## Common Weaknesses

- Identity caches keyed on a truncated token, where tokens share a common prefix (for example JWT headers).
- Response caches keyed only on the prompt and model, without team, user or permission scope.
- Proxy caches that omit the request hostname, mixing responses across virtual hosts or tenants.
- Semantic caches shared across tenants with a similarity threshold that matches unrelated prompts.

## Impact

- Authentication bypass and session takeover, including of administrator identities.
- Cross-tenant disclosure of completions that contain confidential data.
- Policy bypass when a cached response generated under a permissive scope is served under a restrictive one.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Any identity cache uses a substring or prefix of a credential as its key.
- [ ] Response cache keys do not include tenant, team, user and the permission scope that affected the response.
- [ ] Caches are shared between hosts, tenants or environments.

## How to Prevent

**Key on full identity**

- Use a cryptographic hash (for example SHA-256) of the full token as the identity cache key, and keep cache lifetimes shorter than token lifetimes.

**Partition response caches**

- Include tenant, team, user, host and permission scope in every response and semantic cache key, and make cross-tenant sharing an explicit opt-in.

**Test for collisions**

- Add tests that issue identical prompts from different tenants and assert that no cached response crosses the boundary.

## Example Attack Scenarios

### Scenario 1: Token prefix collision

JWT authentication is enabled and the userinfo cache is keyed on the first 20 characters of the token. Because every token signed with the same algorithm shares that header prefix, an attacker's forged token hits a cached administrator entry.

### Scenario 2: Shared exact cache

Two teams ask the same question about a shared document. The second team receives the first team's cached answer, which includes details only the first team was allowed to see.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-35030 / GHSA-jjhc-v7c2-5hh6](https://github.com/BerriAI/litellm/security/advisories/GHSA-jjhc-v7c2-5hh6) | Critical | With JWT authentication enabled, the OIDC userinfo cache used `token[:20]` as its key. Tokens from the same signing algorithm share those characters, so an unauthenticated attacker could inherit a legitimate user's cached identity. |
| Kong Gateway Enterprise / Kong AI Gateway | [CVE-2026-92545 / GHSA-cfcv-hfxc-g2rj](https://github.com/advisories/GHSA-cfcv-hfxc-g2rj) | High | The proxy-cache and proxy-cache-advanced plugins omitted the request hostname from the cache key, so a response cached for one hostname could be served for another. |
| LiteLLM | [GHSA-9g9p-q4rr-2ch5](https://github.com/BerriAI/litellm/security/advisories/GHSA-9g9p-q4rr-2ch5) | Medium | The exact response cache returned cached responses to callers on other teams. |

## Related Weaknesses

- [CWE-524: Use of Cache Containing Sensitive Information](https://cwe.mitre.org/data/definitions/524.html)
- [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html)
- [CWE-668: Exposure of Resource to Wrong Sphere](https://cwe.mitre.org/data/definitions/668.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG07-2026-Cache-Key-Collision.md)
