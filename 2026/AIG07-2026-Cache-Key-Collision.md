---

layout: col-sidebar
title: "AIG07:2026 Cache Key Collision"
tags: aigatewaytopten

---

# AIG07:2026 Cache Key Collision

> Cache keys that leave out part of the caller identity give one caller the identity and cached responses of another.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Gateways cache identity lookups (OIDC userinfo, key metadata), exact match responses and semantic matches keyed on embeddings to reduce latency and cost. A cache returns whatever is stored under a key, so the key must capture everything that makes a result specific to one caller.

Cache Key Collision occurs when two different callers produce the same cache key. Keys built from token prefixes, keys built from the prompt alone and keys without the host, tenant and permission scope let an attacker inherit a cached identity and receive responses generated for someone else.

## Common Weaknesses

- Identity caches keyed on a truncated token, where tokens share a common prefix such as the JWT header.
- Response caches keyed only on the prompt and model, without team, user and permission scope.
- Proxy caches that omit the request hostname and mix responses across virtual hosts and tenants.
- Semantic caches shared across tenants with a similarity threshold that matches unrelated prompts.

## Impact

- Authentication bypass and session takeover, including administrator identities.
- Cross tenant disclosure of completions that contain confidential data.
- Policy bypass when a response cached under a permissive scope is served under a restrictive one.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] An identity cache uses a substring of a credential as its key.
- [ ] Response cache keys leave out any of: tenant, team, user, permission scope.
- [ ] One cache serves several hosts, tenants and environments without including them in its key.

## How to Prevent

**Key on full identity**

- Use a SHA-256 hash of the full token as the identity cache key. Keep cache lifetimes shorter than token lifetimes.

**Partition response caches**

- Include tenant, team, user, host and permission scope in every response and semantic cache key. Make sharing across tenants an explicit opt in.
- Set a semantic similarity threshold that rejects unrelated prompts. Test it with prompts that are close in wording but different in meaning.

**Test for collisions**

- Add tests that send identical prompts from different tenants and assert that no cached response crosses the boundary.

## Example Attack Scenarios

### Scenario 1: Token prefix collision

JWT authentication is enabled and the userinfo cache is keyed on the first 20 characters of the token. Every token signed with the same algorithm shares that header prefix, so a forged token from the attacker hits a cached administrator entry.

### Scenario 2: Shared exact cache

Two teams ask the same question about a shared document. The second team receives the cached answer of the first team, which includes details only the first team was allowed to see.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-35030 / GHSA-jjhc-v7c2-5hh6](https://github.com/BerriAI/litellm/security/advisories/GHSA-jjhc-v7c2-5hh6) | Critical | With JWT authentication enabled, the OIDC userinfo cache used `token[:20]` as its key. Tokens from the same signing algorithm share those characters, so an unauthenticated attacker could inherit the cached identity of a legitimate user. |
| Kong Gateway Enterprise / Kong AI Gateway | [CVE-2026-92545 / GHSA-cfcv-hfxc-g2rj](https://github.com/advisories/GHSA-cfcv-hfxc-g2rj) | High | The `proxy-cache` and `proxy-cache-advanced` plugins omitted the request hostname from the cache key, so a response cached for one hostname could be served for another. |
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
