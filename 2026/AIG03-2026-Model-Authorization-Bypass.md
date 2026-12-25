---

layout: col-sidebar
title: "AIG03:2026 - Model Authorization Bypass"
tags: aigatewaytopten

---

# AIG03:2026 Model Authorization Bypass

> Callers reach models, credentials or other tenants' outputs they were not granted, through aliases, wildcards, token issuers or unscoped task IDs.

**Threat actors:** **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Gateways decide which caller may use which model, provider credential and team resource. These decisions are made on names and identifiers that the gateway itself resolves: model aliases, wildcard groups, fallback chains, OAuth issuers, and IDs of asynchronous jobs such as batches, files and video generations.

Model Authorization Bypass occurs when the identifier the caller supplies is checked before it is resolved, or not checked against the caller at all. The result is use of models and upstream credentials outside the caller's grant, or access to outputs that belong to another user or tenant.

## Common Weaknesses

- Permission checks run against the alias or group name the caller sent, while routing uses the resolved model.
- A key's model list can be overridden by a field the key holder controls.
- Asynchronous task, file and batch endpoints that look up objects by ID without checking the owner.
- Trust of OAuth or JWT issuers configured by the caller, letting them mint identities for other users.

## Impact

- Use of expensive or restricted models outside the caller's budget or approval.
- Use of another user's stored upstream credentials.
- Cross-tenant disclosure of generated content (text, images, audio, video).

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Authorisation happens on the model name in the request rather than on the canonical model and deployment after alias resolution.
- [ ] Object lookups for tasks, batches, files or generations use only the object ID.
- [ ] Any per-key setting that a non-admin can edit affects which models the key may call.
- [ ] A user can configure which token issuers the gateway trusts for resources they create.

## How to Prevent

**Authorise after resolution**

- Resolve aliases, wildcards and fallbacks to canonical model and deployment IDs, then check the caller's grant against every model that may be called.
- Treat key model lists and team model lists as admin-only fields.

**Scope every object**

- Include the owner (user, team, tenant) in every lookup for asynchronous objects, and return 404 for objects the caller does not own.

**Control identity sources**

- Allow only administrator-approved OAuth and JWT issuers, and bind identities to the issuer that minted them.

## Example Attack Scenarios

### Scenario 1: Video output IDOR

A user learns another tenant's generation task ID from a shared log line and requests its content endpoint. The handler looks up the task by ID only and streams the other tenant's video.

### Scenario 2: Model list override

A non-admin user edits a configuration field on their own key that the gateway uses for routing, adding a restricted model that is not in the key's approved list.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| IBM ContextForge MCP Gateway | [CVE-2026-130568 / GHSA-vhqp-wm33-5gxm](https://github.com/advisories/GHSA-vhqp-wm33-5gxm) | High | Improper validation of which OAuth token issuers a virtual server may trust allowed an authenticated user to impersonate other users, including the platform administrator, run administrative operations and use another user's stored upstream credentials. |
| New API | [CVE-2026-30886 / GHSA-f35r-v9x5-r8mc](https://github.com/advisories/GHSA-f35r-v9x5-r8mc) | Medium | IDOR in `GET /v1/videos/:task_id/content`: the handler fetched tasks by `task_id` alone, so any authenticated user could download another user's generated video. |
| LiteLLM | [GHSA-jq5f-ffpw-xj7v](https://github.com/BerriAI/litellm/security/advisories/GHSA-jq5f-ffpw-xj7v) | Medium | Non-admin users could bypass a key's model list by setting the key's config field. |

## Related Weaknesses

- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)
- [CWE-863: Incorrect Authorization](https://cwe.mitre.org/data/definitions/863.html)
- [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG03-2026-Model-Authorization-Bypass.md)
