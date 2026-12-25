---

layout: col-sidebar
title: "AIG09:2026 - Unbounded Token Consumption"
tags: aigatewaytopten

---

# AIG09:2026 Unbounded Token Consumption

> Quota races, billing arithmetic errors, unauthenticated spend writes or missing execution limits enable denial of wallet and service exhaustion.

**Threat actors:** **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Gateways enforce budgets, rate limits and quotas on behalf of the organisation that pays the provider bill. They meter tokens, requests, images and seconds of media, and they deduct balances that are often cached for speed.

Unbounded Token Consumption occurs when a caller can consume more than their allowance, credit their own balance, corrupt the spend ledger, or exhaust gateway resources. Typical causes are non-atomic quota updates, unchecked arithmetic on user-controlled quantities, missing limits on code or stream execution, and spend data accepted from untrusted input.

## Common Weaknesses

- Quota deductions that race with other writes to the same cached balance.
- User-controlled multipliers (image count, duration, `n`) used in billing arithmetic without bounds or overflow-safe conversion.
- Spend or cost values accepted from request metadata.
- Code execution features (for example tool-orchestration scripts) without CPU and memory limits.

## Impact

- Financial loss through provider charges far above approved budgets.
- Self-crediting balances and corrupted billing records.
- Denial of service for every tenant that shares the gateway.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Quota and budget updates are not atomic with respect to other writes to the same record.
- [ ] Quantity parameters have no upper bound before they enter billing calculations.
- [ ] Any unauthenticated or caller-supplied field can add or change spend.
- [ ] Request-level, key-level and team-level limits do not all apply to every model route, including streaming and asynchronous jobs.

## How to Prevent

**Make accounting atomic**

- Apply quota deductions with atomic operations (for example Redis Lua scripts or database transactions) and never overwrite balances from stale snapshots.

**Bound every input**

- Validate upper bounds on all quantity parameters at ingress and use saturating, overflow-safe arithmetic in billing code.
- Compute spend only from server-side metering, never from request metadata.

**Limit everything that runs**

- Enforce RPM, TPM and hard `max_tokens` caps per key and team, and apply CPU, memory and time limits to any user-influenced code or stream.

## Example Attack Scenarios

### Scenario 1: Balance race

A user sends many inference requests while repeatedly saving a profile setting. Each save rewrites the cached user record, including the quota field, erasing concurrent deductions. The user keeps calling models far beyond the paid balance.

### Scenario 2: Negative charge

A user requests an image generation with a huge `n`. The billing code multiplies the quota by `n`, overflows to a large negative number at settlement, and credits the user's balance.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| New API | [CVE-2026-64865 / GHSA-j6gc-4893-qwmp](https://github.com/advisories/GHSA-j6gc-4893-qwmp) | Medium | Repeated `PUT /api/user/self` calls rewrote the cached user record, overwriting concurrent `HINCRBY` quota deductions and allowing calls far beyond the paid quota. |
| New API | [CVE-2026-71479 / GHSA-8r8v-xf7q-rcpr](https://github.com/advisories/GHSA-8r8v-xf7q-rcpr) | Critical | Integer overflow in quota billing on user-controlled quantities produced negative charges that credited the user's balance. The vendor confirmed exploitation in the wild. |
| LiteLLM | [GHSA-9wxp-g93x-vmcv](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv) | High | Unauthenticated requests could add arbitrary spend to the proxy's ledger through a guardrail cost in request metadata. |
| Bifrost | [GHSA-384j-jcc5-7f2g](https://github.com/maximhq/bifrost/security/advisories/GHSA-384j-jcc5-7f2g) | Medium | Code Mode (Starlark) executed user-influenced code without CPU or memory limits (denial of service). |

## Related Weaknesses

- [CWE-362: Concurrent Execution using Shared Resource with Improper Synchronization](https://cwe.mitre.org/data/definitions/362.html)
- [CWE-190: Integer Overflow or Wraparound](https://cwe.mitre.org/data/definitions/190.html)
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG09-2026-Unbounded-Consumption.md)
