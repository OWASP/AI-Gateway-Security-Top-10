---

layout: col-sidebar
title: "AIG04:2026 Parameter Path Injection"
tags: aigatewaytopten

---

# AIG04:2026 Parameter Path Injection

> Inference fields that carry credential objects, file paths, endpoint overrides and templates lead to local file read and code execution.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Gateways accept rich request bodies and pass many fields through to provider SDKs: credential objects, endpoint overrides, region settings, prompt templates and provider specific options. Provider SDKs treat these fields as trusted configuration, because they were designed to read them from the environment of the operator.

Parameter Path Injection occurs when a caller places attacker values in request fields that carry file paths, credential objects and templates. The gateway passes these fields to provider SDKs, credential loaders and template engines that treat them as trusted configuration. That code reads local files and executes commands inside the gateway. Blocking known field names does not stop it, because SDKs accept the same field under other names and inside nested objects.

## Common Weaknesses

- Provider credential objects accepted from the request body, such as cloud `external_account` credentials with a `credential_source`.
- Callback parameters such as `gcs_path_service_account` that set a local file path from the request.
- Request body safety checks built on a blocklist that misses aliases and nested objects.
- Prompt templates rendered by a full template engine without a sandbox.
- Utility and test endpoints that build provider requests from caller input and are open to every authenticated role.

## Impact

- Read of local files such as `/proc/self/environ`, which discloses the master key and provider keys.
- Remote code execution in the gateway process, which runs as root in several default container images.
- Full gateway compromise from a viewer role.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] A credential, file path, executable and endpoint field from the request body reaches provider code.
- [ ] The request body check lists blocked keys instead of allowed keys.
- [ ] Prompt templates are rendered without a sandbox.
- [ ] Test, preview and transform utilities are available to all authenticated users.

## How to Prevent

**Allowlist request fields**

- Define the exact fields each inference route accepts and drop everything else before it reaches provider code.
- Take credential objects, file paths, executables and endpoint overrides only from server side configuration. Never take them from clients.

**Sandbox rendering**

- Render prompt templates in a sandboxed engine with no access to attributes, imports and the environment.

**Restrict utilities**

- Limit test, preview and transform endpoints to administrators and disable them in production.

## Example Attack Scenarios

### Scenario 1: Viewer role reads the master key

A user with a read only viewer role calls a request transform utility and passes a cloud credential object under an alias that the blocklist does not cover. The credential loader reads `/proc/self/environ` and sends its contents to a token URL the attacker controls.

### Scenario 2: Template code execution

An authenticated user submits a prompt template to a test endpoint. The template engine evaluates an expression that reaches Python internals and runs a shell command inside the gateway container.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-145673 / GHSA-g5ff-637f-6q2m](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m) | High | `/utils/transform_request` passed caller supplied Vertex AI credentials to the credential loader, because the `vertex_ai_credentials` alias was missing from the blocklist. Any authenticated user including `internal_user_viewer` could read local files. Command execution followed when `GOOGLE_EXTERNAL_ACCOUNT_ALLOW_EXECUTABLES=1` was set. |
| LiteLLM | [CVE-2026-145672 / GHSA-qwjr-vrvc-999g](https://github.com/advisories/GHSA-qwjr-vrvc-999g) | Critical (unreviewed) | On Enterprise licensed proxies, callback parameters such as `gcs_path_service_account` in LLM route requests set a local file path that the proxy read and sent to a URL the attacker chose. Unauthenticated attackers could exfiltrate `/proc/self/environ` with `LITELLM_MASTER_KEY` and provider keys. |
| LiteLLM | [CVE-2026-42203 / GHSA-xqmj-j6mv-4862](https://github.com/BerriAI/litellm/security/advisories/GHSA-xqmj-j6mv-4862) | High | Server side template injection in `POST /prompts/test`. Templates were rendered without a sandbox, so any authenticated user could run code in the proxy process with access to its environment. |

## Related Weaknesses

- [CWE-73: External Control of File Name and Path](https://cwe.mitre.org/data/definitions/73.html)
- [CWE-1336: Improper Neutralization of Special Elements Used in a Template Engine](https://cwe.mitre.org/data/definitions/1336.html)
- [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG04-2026-Parameter-Path-Injection.md)
