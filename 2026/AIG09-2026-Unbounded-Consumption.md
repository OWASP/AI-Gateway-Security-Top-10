---

layout: col-sidebar
title: "AIG09:2026 Unbounded Token Consumption"
tags: aigatewaytopten

---

# AIG09:2026 Unbounded Token Consumption

> Quota races, billing arithmetic errors, unauthenticated spend writes, inference without a key and missing execution limits cause denial of wallet and service exhaustion.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Gateways enforce budgets, rate limits and quotas for the organization that pays the provider bill. They meter tokens, requests, images and seconds of media. They deduct balances that are cached for speed.

Unbounded Token Consumption occurs in four cases. A caller consumes more than their allowance. A caller credits their own balance. A caller corrupts the spend ledger. A caller exhausts resources shared by every tenant.

## Common Weaknesses

- Quota deductions that race with other writes to the same cached balance.
- Quantities the user controls (image count, duration, `n`) used in billing arithmetic without bounds and without overflow safe conversion.
- Spend and cost values accepted from request metadata.
- Code execution features without CPU and memory limits.
- Inference routes that accept requests without a key while the admin dashboard requires a login.

## Impact

- Financial loss through provider charges far above approved budgets.
- Self credited balances and corrupted billing records.
- Denial of service for every tenant that shares the gateway.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] Quota and budget updates are not atomic with respect to other writes to the same record.
- [ ] Quantity parameters have no upper bound before they enter billing calculations.
- [ ] An unauthenticated caller adds spend through a request field.
- [ ] Rate, key and team limits skip some model routes, such as streaming and asynchronous jobs.
- [ ] Inference routes answer requests that carry no key.

## How to Prevent

**Make accounting atomic**

- Apply quota deductions with atomic operations (Redis Lua scripts, database transactions). Never overwrite balances from stale snapshots.

**Bound every input**

- Validate upper bounds on all quantity parameters at ingress. Use saturating, overflow safe arithmetic in billing code.
- Compute spend only from server side metering. Never compute it from request metadata.

**Authenticate and limit every route**

- Require a key on every inference route. Dashboard authentication does not protect inference.
- Enforce RPM, TPM and hard `max_tokens` caps per key and team. Apply CPU, memory and time limits to all code and streams that users influence.

## Example Attack Scenarios

### Scenario 1: Balance race

A user sends many inference requests while saving a profile setting again and again. Each save rewrites the cached user record with its quota field. This erases concurrent deductions. The user keeps calling models far beyond the paid balance.

### Scenario 2: Negative charge

A user requests an image generation with a huge `n`. The billing code multiplies the per image cost by `n`, overflows to a large negative number at settlement and credits the balance of the user.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| New API | [CVE-2026-64865 / GHSA-j6gc-4893-qwmp](https://github.com/advisories/GHSA-j6gc-4893-qwmp) | Medium | Repeated `PUT /api/user/self` calls rewrote the cached user record and overwrote concurrent `HINCRBY` quota deductions, which allowed calls far beyond the paid quota. |
| New API | [CVE-2026-71479 / GHSA-8r8v-xf7q-rcpr](https://github.com/advisories/GHSA-8r8v-xf7q-rcpr) | Critical | Integer overflow in quota billing on quantities the user controls produced negative charges that credited the balance of the user. The vendor confirmed exploitation in the wild. |
| LiteLLM | [GHSA-9wxp-g93x-vmcv](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv) | High | Unauthenticated requests could add arbitrary spend to the proxy ledger through a guardrail cost in request metadata. Once a proxy wide `max_budget` was exceeded, the proxy rejected model requests from every key, including the master key. |
| Bifrost | [GHSA-384j-jcc5-7f2g](https://github.com/maximhq/bifrost/security/advisories/GHSA-384j-jcc5-7f2g) | Medium | Code Mode (Starlark) executed code that users influence without CPU and memory limits (denial of service). |

## Related Weaknesses

- [CWE-362: Race Condition](https://cwe.mitre.org/data/definitions/362.html)
- [CWE-190: Integer Overflow](https://cwe.mitre.org/data/definitions/190.html)
- [CWE-770: Allocation of Resources Without Limits and Throttling](https://cwe.mitre.org/data/definitions/770.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG09-2026-Unbounded-Consumption.md)
