---

layout: col-sidebar
title: "AIG03:2026 Model Authorization Bypass"
tags: aigatewaytopten

---

# AIG03:2026 Model Authorization Bypass

> Callers reach models, upstream credentials and outputs that they were never granted, through model aliases, token issuers and task IDs without owner checks.

## Description

Gateways decide which models, provider credentials and team resources each caller uses. They make these decisions on names that the gateway resolves itself: model aliases, wildcard groups, fallback chains, OAuth issuers and the IDs of asynchronous jobs such as batches, files and video generations.

Model Authorization Bypass occurs in two cases. The gateway checks the identifier the caller sent before resolving it. The gateway does not check the identifier against the caller at all. Both cases give the caller models, upstream credentials and outputs outside their grant.

## Common Weaknesses

- Permission checks that run against the alias the caller sent while routing uses the resolved model.
- Shared credential lookups that use a model identifier without checking the caller's tenant permissions.
- A field that the key holder controls and that overrides the model list of the key.
- Asynchronous task, file and batch endpoints that look up objects by ID without checking the owner.
- Trust in OAuth and JWT issuers that the caller configured, which lets the caller mint identities for other users.

## Impact

- Use of expensive and restricted models outside the budget and approval of the caller.
- Use of the stored upstream credentials of another user.
- Cross tenant disclosure of generated text, images, audio and video.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] Authorization runs on the model name in the request instead of the canonical model and deployment after alias resolution.
- [ ] The gateway retrieves upstream credentials from a shared store before confirming that the caller's tenant has permission to use them for the resolved model.
- [ ] Lookups for tasks, batches, files and generations use only the object ID.
- [ ] A user without the admin role edits a setting on their own key that changes which models the key reaches.
- [ ] A user configures which token issuers the gateway trusts for resources they create.

## How to Prevent

**Authorize after resolution**

- Resolve aliases, wildcards and fallbacks to canonical model and deployment IDs. Then check the grant of the caller against every model in the chain.
- Before retrieving upstream credentials, verify that the caller's tenant is authorized to use those credentials for the resolved model. Deny the request if the gateway cannot verify that grant.
- Treat key model lists and team model lists as admin only fields.

**Scope every object**

- Include the owner (user, team, tenant) in every lookup for asynchronous objects. Return 404 for objects the caller does not own.

**Control identity sources**

- Accept only OAuth and JWT issuers approved by an administrator. Bind every identity to the issuer that minted it.

## Example Attack Scenarios

### Scenario 1: Video output IDOR

A user learns the generation task ID of another tenant from a shared log line and requests its content endpoint. The handler looks up the task by ID only and streams the video of the other tenant.

### Scenario 2: Model list override

A user without the admin role edits a configuration field on their own key that the gateway uses for routing. The field adds a restricted model that is not in the approved list of the key.

## Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| Red Hat OpenShift AI | [CVE-2026-117574](https://access.redhat.com/security/cve/CVE-2026-117574) / [GHSA-4c29-j43w-vg8g](https://github.com/advisories/GHSA-4c29-j43w-vg8g) | Important (Red Hat) | The `ai-gateway-payload-processing` component retrieved credentials from a shared store without checking the authenticated caller's tenant permissions. This let the caller make unauthorized requests using another tenant's provider credentials and consume that tenant's LLM quota. |
| IBM ContextForge MCP Gateway | [CVE-2026-130568 / GHSA-vhqp-wm33-5gxm](https://github.com/advisories/GHSA-vhqp-wm33-5gxm) | High | Improper validation of the OAuth token issuers a virtual server trusts. An authenticated user could impersonate other users, including the platform administrator, run administrative operations and use the stored upstream credentials of another user. |
| New API | [CVE-2026-30886 / GHSA-f35r-v9x5-r8mc](https://github.com/advisories/GHSA-f35r-v9x5-r8mc) | Medium | IDOR in `GET /v1/videos/:task_id/content`. The handler fetched tasks by `task_id` alone, so any authenticated user could download the generated video of another user. |
| LiteLLM | [GHSA-jq5f-ffpw-xj7v](https://github.com/BerriAI/litellm/security/advisories/GHSA-jq5f-ffpw-xj7v) | Medium | Users without the admin role could bypass the model list of a key by setting the config field of the key. |
| LiteLLM | [CVE-2026-136538 / GHSA-mgxv-x66r-gh74](https://github.com/advisories/GHSA-mgxv-x66r-gh74) | Medium (unreviewed) | Incorrect authorization in the handling of virtual key model aliases let an authenticated user reach resources protected from them (ZDI-26-1083). |

## Related Weaknesses

- [CWE-639: Authorization Bypass Through User Controlled Key](https://cwe.mitre.org/data/definitions/639.html)
- [CWE-863: Incorrect Authorization](https://cwe.mitre.org/data/definitions/863.html)
- [CWE-287: Improper Authentication](https://cwe.mitre.org/data/definitions/287.html)

## References

- [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [OWASP API5:2023 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/)
- [OWASP MCP07:2025 Insufficient Authentication and Authorization](https://owasp.org/www-project-mcp-top-10/2025/MCP07-2025%E2%80%93Insufficient-Authentication%26Authorization)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG03-2026-Model-Authorization-Bypass.md)
