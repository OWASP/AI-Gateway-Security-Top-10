---

layout: col-sidebar
title: "AIG02:2026 Control Plane Exposure"
tags: aigatewaytopten

---

# AIG02:2026 Control Plane Exposure

> Admin APIs and dashboards reachable from inference traffic, missing role checks and XSS in the admin UI give an attacker control of the gateway.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Every AI gateway has two planes. The data plane serves inference requests from applications and virtual key holders. The control plane is the admin dashboard and management API, where providers, keys, users, teams, budgets and plugins are configured. In many deployments both planes run in the same process on the same port behind the same authentication middleware.

Control Plane Exposure occurs in three cases. Administrative APIs and management dashboards are reachable from the inference data plane. Management endpoints do not enforce strict role based access control (RBAC). The admin UI renders untrusted values without output encoding (XSS). The control plane governs model routing, virtual key issuance, user roles and upstream provider credentials. Each of these cases gives the attacker full control of the gateway.

## Common Weaknesses

- Management authentication that is disabled by default, which treats every caller as an administrator.
- Management routes, such as configuration update, user management and plugin registration, that check for a valid key without checking the administrator role.
- Self service update endpoints that accept the `user_role` field from the user.
- Key creation that stores the requested routes without checking them against the permissions of the creator.
- Authentication checks that derive the route from the `Host` header instead of the dispatched path.
- Admin UI, API documentation and management endpoints served on the same listener as inference.
- Admin UI pages that place external values, such as identity provider claims, MCP server metadata and model output, into HTML and script without output encoding.
- Configuration endpoints that set environment variables, file paths and code hooks.
- Cross origin resource sharing (CORS) on management APIs that reflects any `Origin` and allows credentials.
- Virtual keys and sessions that stay valid after the identity provider removes their owner.

## Impact

- Escalation from a low privilege key to gateway administrator.
- Remote code execution through configuration that registers handlers, plugins and callbacks.
- Takeover of administrator accounts and rewriting of provider credentials and routing.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] Management APIs answer requests that carry no credential.
- [ ] A virtual key issued for inference calls any management route, such as `/config`, `/user`, `/team`, `/key` and `/admins`.
- [ ] Role checks are written per handler instead of a deny by default policy on the whole management route group.
- [ ] The admin UI and management API are reachable from the same network as application traffic.
- [ ] A user changes their own role through a self service endpoint.
- [ ] A key created by a user grants routes the user does not hold.
- [ ] A delegated administrator creates an administrator with broader rights.
- [ ] The admin UI renders values from identity providers, MCP servers and models without output encoding.
- [ ] Management APIs reflect the request `Origin` in `Access-Control-Allow-Origin` and allow credentials.
- [ ] Virtual keys and sessions of a removed user still authenticate.

## How to Prevent

**Separate the planes**

- Serve management APIs and the admin UI on a separate listener that only a private network reaches.
- Enable management authentication by default. Refuse to start a network reachable management listener without it.
- Require SSO with MFA for every management user. Require mTLS for management API automation.

**Authorize by default**

- Apply a deny by default role policy to the whole management route group and open individual routes explicitly.
- Allowlist the fields each self service endpoint accepts. Never accept role fields from the user.
- Limit every grant (key routes, roles, administrator creation) to the scope of the granting user.
- Authorize on the dispatched route path and validate the `Host` header against an allowlist.
- Use SCIM deprovisioning to revoke the virtual keys and sessions of a user as soon as the identity provider removes the user.

**Harden the admin UI**

- Encode every external value for its HTML, script and URL context. Enforce a strict Content Security Policy. Set session cookies `HttpOnly`, `Secure` and `SameSite`.
- Render links from external values only when they use `https`. Block `javascript:` URLs.
- Allow only named admin origins in CORS. Never reflect the request `Origin` and never use `*` on management APIs.

**Limit what configuration can do**

- Block runtime configuration from setting arbitrary environment variables, file paths and executable code.
- Record every configuration change with actor, time and diff in an append only audit log.

## Example Attack Scenarios

### Scenario 1: Configuration rewrite with a user key

A user with an ordinary key calls the configuration update route, which only verifies that the key is valid. The user registers a pass through handler that points to their own code and overwrites the admin UI credentials.

### Scenario 2: Role change through self service

A user calls the self service profile update endpoint and sets `user_role` to `proxy_admin`. The endpoint restricts the user to their own account without restricting the fields. The user becomes a gateway administrator.

### Scenario 3: Admin session theft through the dashboard

An attacker sets their identity provider display name to a script payload and completes the SSO flow. They send the resulting callback URL to a logged in administrator. The script runs in the gateway origin with the session of the administrator.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-35029 / GHSA-53mr-6c8q-9789](https://github.com/BerriAI/litellm/security/advisories/GHSA-53mr-6c8q-9789) | High | `/config/update` did not enforce the admin role. Any authenticated user could modify configuration and environment variables, register pass through handlers pointing to attacker code (remote code execution), read server files and take over privileged accounts. |
| LiteLLM | [CVE-2026-49468 / GHSA-4xpc-pv4p-pm3w](https://github.com/advisories/GHSA-4xpc-pv4p-pm3w) | Critical | The authentication layer derived the route from a URL rebuilt from the `Host` header. A crafted `Host` made it evaluate a different route than the one dispatched. This gave unauthenticated access to protected management routes. Deployments behind a layer that validates `Host` were not affected. |
| LiteLLM | [CVE-2026-47102 / GHSA-wpfp-gwwc-vwq6](https://github.com/advisories/GHSA-wpfp-gwwc-vwq6) | High | `/user/update` limited users to their own account without limiting the fields they change. A user could set their own `user_role` to `proxy_admin`. |
| LiteLLM | [CVE-2026-47101 / GHSA-qrc4-49gv-mv9m](https://github.com/advisories/GHSA-qrc4-49gv-mv9m) | High | An `internal_user` could create a key whose `allowed_routes` included admin only routes, because the field was not checked against the permissions of the creator. This escalated the user to `proxy_admin`. |
| LiteLLM | [GHSA-pr9m-xfj5-j534](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534) | Critical | Unauthenticated path to the spend log query injection of GHSA-w3rf-r5cc-8jcg. A request that failed authentication could create a `proxy_admin` user. |
| LiteLLM | [CVE-2026-136539 / GHSA-hq8p-44jw-2jhm](https://github.com/advisories/GHSA-hq8p-44jw-2jhm) | High (unreviewed) | Code supplied through `pass_through_endpoints` configuration ran through module import without validation. The attack requires high privileges. |
| LiteLLM | [GHSA-hhww-mrg2-969h](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhww-mrg2-969h) | Medium | `/sso/debug/callback` placed identity provider fields into an inline `<script>` block with `json.dumps`, which does not escape `</script>`. The route needed no authentication. A callback URL sent to a logged in admin ran attacker JavaScript in the proxy origin. The impact reaches full admin account takeover. |
| New API | [CVE-2026-25802 / GHSA-299v-8pq9-5gjq](https://github.com/advisories/GHSA-299v-8pq9-5gjq) | High | The playground rendered model generated HTML with `dangerouslySetInnerHTML`. A `<script>` tag in model output ran in the browser of the user viewing the playground. The chat record was stored, so the script ran again each time the page was opened. |
| Kong Gateway Enterprise / Kong AI Gateway | [CVE-2026-125019 / GHSA-2wxh-3x34-mphr](https://github.com/advisories/GHSA-2wxh-3x34-mphr) | High | Improper privilege management in the Admins API. With RBAC enforced, a delegated administrator without super admin rights and with write access to `/admins` could obtain full Admin API access. |

## Related Weaknesses

- [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html)
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [CWE-306: Missing Authentication for Critical Function](https://cwe.mitre.org/data/definitions/306.html)
- [CWE-79: Cross Site Scripting](https://cwe.mitre.org/data/definitions/79.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG02-2026-Control-Plane-Exposure.md)
