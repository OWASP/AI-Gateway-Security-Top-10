---

layout: col-sidebar
title: "AIG02:2026 - Control Plane Exposure"
tags: aigatewaytopten

---

# AIG02:2026 Control Plane Exposure

> Configuration, user and RBAC management endpoints are reachable from inference traffic or miss role checks, enabling escalation to gateway administrator.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Every AI gateway has two planes. The data plane serves inference requests from applications and virtual-key holders. The control plane manages configuration, providers, keys, users, teams, budgets and plugins. In many deployments both planes are served by the same process, on the same port, behind the same authentication middleware.

Control Plane Exposure occurs when management functions are reachable by callers who should only use the data plane, or when individual management routes do not enforce the administrator role. Because the control plane can change routing, register code and rewrite credentials, a single missing check usually leads to full compromise.

## Common Weaknesses

- Management routes (configuration update, user and admin management, plugin registration) that only check for a valid key and not for the administrator role.
- Delegated administrators who can grant themselves or others more privilege than they hold.
- Admin UI, API documentation (Swagger/OpenAPI) and management endpoints exposed on the same listener as inference.
- Configuration endpoints that can set environment variables, file paths or code hooks.

## Impact

- Escalation from a low-privilege key to gateway administrator.
- Remote code execution through configuration that registers handlers, plugins or callbacks.
- Takeover of administrator accounts and rewriting of provider credentials and routing.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] A virtual key issued for inference can call any `/config`, `/user`, `/team`, `/admins` or plugin route successfully.
- [ ] Role checks are implemented per handler instead of by a deny-by-default policy on the whole management route group.
- [ ] The admin UI and management API are reachable from the same network path as application traffic.
- [ ] A delegated administrator can create or modify another administrator with broader rights.

## How to Prevent

**Separate the planes**

- Serve management APIs and the admin UI on a separate listener or host that is only reachable from a private network, VPN or bastion.
- Require strong authentication (SSO with MFA, or mTLS) for every management call.

**Authorise by default**

- Apply a deny-by-default role policy to the whole management route group; open individual routes explicitly.
- Prevent privilege grants above the granting administrator's own scope.

**Limit what configuration can do**

- Do not allow runtime configuration to set arbitrary environment variables, file paths or executable code.
- Record every configuration change with actor, time and diff in an append-only audit log.

## Example Attack Scenarios

### Scenario 1: Configuration rewrite with a user key

A user with an ordinary key calls the configuration update route, which only verifies that the key is valid. The user registers a pass-through handler that points to their own code and overwrites the admin UI credentials.

### Scenario 2: Delegated admin escalation

A team administrator with write access to the admin management API creates a new administrator account and assigns it the super-admin role, which the API does not prevent.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-35029 / GHSA-53mr-6c8q-9789](https://github.com/BerriAI/litellm/security/advisories/GHSA-53mr-6c8q-9789) | High | `/config/update` did not enforce the admin role. Any authenticated user could modify configuration and environment variables, register pass-through handlers pointing to attacker code (remote code execution), read server files and take over privileged accounts. |
| Kong Gateway Enterprise / Kong AI Gateway | [CVE-2026-125019 / GHSA-2wxh-3x34-mphr](https://github.com/advisories/GHSA-2wxh-3x34-mphr) | High | Improper privilege management in the Admins API allowed a delegated, non-super-admin administrator with write access to `/admins` to obtain full Admin API access when RBAC is enforced. |

## Related Weaknesses

- [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html)
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [CWE-306: Missing Authentication for Critical Function](https://cwe.mitre.org/data/definitions/306.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG02-2026-Control-Plane-Exposure.md)
