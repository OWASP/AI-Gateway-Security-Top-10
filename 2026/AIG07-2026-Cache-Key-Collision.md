---

layout: col-sidebar
title: "AIG07:2026 Cache Key Collision"
tags: aigatewaytopten

---

# AIG07:2026 Cache Key Collision

> Cache keys that leave out part of the caller identity give one caller the identity and cached responses of another.

## Description

Gateways cache identity lookups (OIDC userinfo, key metadata), exact match responses and semantic matches keyed on embeddings to reduce latency and cost. A cache returns whatever is stored under a key, so the key must capture everything that makes a result specific to one caller.

Cache Key Collision occurs when a cache returns a stored result to a caller for whom it was not produced. This happens when the key leaves out an input that changes the result or the caller's right to it, such as the tenant, the host, the permission scope, or context the gateway adds on the server side (user identity, retrieved documents, tool results).

## Common Weaknesses

- Identity caches keyed on a truncated token, where tokens share a common prefix such as the JWT header.
- Response caches keyed only on the prompt and model, without team, user and permission scope.
- Proxy caches that omit the request hostname and mix responses across virtual hosts and tenants.
- Semantic caches shared across tenants with a similarity threshold that matches unrelated prompts.
- Tenant scope read from a metadata field that some routes store under a different name, so on those routes the scope is empty and tenants share entries.
- Keys built by concatenating fields without a separator, so different field values produce the same key.
- A cache lookup placed before authorization, model allow-list or quota checks, or a response stored before response guardrails scan it, so every hit skips those controls.

## Impact

- Authentication bypass and session takeover, including administrator identities.
- Cross tenant disclosure of completions that contain confidential data.
- Policy bypass when a response cached under a permissive scope is served under a restrictive one.

## Is Your Gateway Vulnerable?

List everything that can change a cached result: the request body, and everything the gateway adds or decides on the server side, such as tenant, team, user identity, permission scope, retrieved documents, tool results, and the model and provider credential it selects. Compare that list with the cache key.

Your gateway is exposed if any of the following is true:

- [ ] An identity cache uses a substring of a credential as its key.
- [ ] An item on that list changes the result but is not in the key.
- [ ] One cache serves several hosts, tenants and environments without including them in its key.
- [ ] Key fields are joined without a separator before hashing.
- [ ] A route reads or writes the cache when the tenant scope of the caller is missing.
- [ ] A cache hit is returned before authorization, allow-list, quota or response guardrails run.

An exact match cache that leaves out the user is not exposed when nothing outside the request body changes the result: a second caller who sends the same body receives the same answer without the cache. Confirm the cache is enabled in the deployed configuration before rating it.

## How to Prevent

**Key on full identity**

- Use a SHA-256 hash of the full token as the identity cache key. Keep cache lifetimes shorter than token lifetimes.

**Partition response caches**

- Include tenant, team, user, host and permission scope in every response and semantic cache key. Make sharing across tenants an explicit opt in.
- Take the scope from the authenticated key on every route. When the scope is missing, skip the cache.
- Set a semantic similarity threshold that rejects unrelated prompts. Test it with prompts that are close in wording but different in meaning.
- Run authorization, allow-list and quota checks before the cache lookup, store only responses that passed guardrails, and separate key fields with a fixed delimiter before hashing.

**Test for collisions**

- Send identical requests from callers that differ in one item of the list at a time (tenant, team, user, permission scope) and assert that no cached result crosses to a caller who would have received a different result.

## Example Attack Scenarios

### Scenario 1: Token prefix collision

JWT authentication is enabled and the userinfo cache is keyed on the first 20 characters of the token. Every token signed with the same algorithm shares that header prefix, so a forged token from the attacker hits a cached administrator entry.

### Scenario 2: Shared exact cache

Both requests carry the same prompt, but the gateway adds each team's retrieved documents on the server side and leaves them out of the cache key. The second team receives the answer built from the first team's documents.

## Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-35030 / GHSA-jjhc-v7c2-5hh6](https://github.com/BerriAI/litellm/security/advisories/GHSA-jjhc-v7c2-5hh6) | Critical | With JWT authentication enabled, the OIDC userinfo cache used `token[:20]` as its key. Tokens from the same signing algorithm share those characters, so an unauthenticated attacker could inherit the cached identity of a legitimate user. |
| Kong Gateway Enterprise / Kong AI Gateway | [CVE-2026-92545 / GHSA-cfcv-hfxc-g2rj](https://github.com/advisories/GHSA-cfcv-hfxc-g2rj) | High | The `proxy-cache` and `proxy-cache-advanced` plugins omitted the request hostname from the cache key, so a response cached for one hostname could be served for another. |
| LiteLLM | [CVE-2026-89032 / GHSA-237m-2qxv-ww7c](https://github.com/advisories/GHSA-237m-2qxv-ww7c) | High | A metadata key mismatch broke tenant isolation in the semantic cache on routes such as `/v1/responses` and `/bedrock/*`. A caller with a valid virtual key could send a similar prompt and read cached responses of other tenants. Cached tool calls could also be returned to a different caller, whose agent could execute them. |
| LiteLLM | [GHSA-9g9p-q4rr-2ch5](https://github.com/BerriAI/litellm/security/advisories/GHSA-9g9p-q4rr-2ch5) | Medium | The exact response cache returned cached responses to callers on other teams. |

## Related Weaknesses

- [CWE-524: Use of Cache Containing Sensitive Information](https://cwe.mitre.org/data/definitions/524.html)
- [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html)
- [CWE-668: Exposure of Resource to Wrong Sphere](https://cwe.mitre.org/data/definitions/668.html)

## References

- [OWASP LLM02:2025 Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG07-2026-Cache-Key-Collision.md)
