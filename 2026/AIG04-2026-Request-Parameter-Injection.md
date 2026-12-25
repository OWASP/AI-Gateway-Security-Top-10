---

layout: col-sidebar
title: "AIG04:2026 Request Parameter Injection"
tags: aigatewaytopten

---

# AIG04:2026 Request Parameter Injection

> Request fields that carry credential objects, file paths, endpoint overrides and templates lead to local file read and code execution.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Gateways accept rich request bodies and pass many fields through to provider SDKs: credential objects, endpoint overrides, region settings, prompt templates and provider specific options. Provider SDKs treat these fields as trusted configuration, because they were designed to read them from the environment of the operator.

Request Parameter Injection occurs when a caller places attacker controlled values in request fields that carry file paths, credential objects and templates. The gateway passes these fields to provider SDKs, credential loaders and template engines that treat them as trusted configuration. That code then reads local files and runs commands inside the gateway. Blocking known field names does not stop it, because SDKs accept the same field under other names and inside nested objects.

## Common Weaknesses

- Provider credential objects accepted from the request body, such as cloud `external_account` credentials with a `credential_source`.
- Callback parameters, such as `gcs_path_service_account`, that set a local file path from the request.
- Request body safety checks built on a blocklist that misses aliases and nested objects.
- Prompt templates rendered by a full template engine without a sandbox.
- Utility and test endpoints that build provider requests from caller input and are open to every authenticated role.

## Impact

- Read of local files such as `/proc/self/environ`, which discloses the master key and provider keys.
- Remote code execution in the gateway process. Some default gateway images run that process as root.
- Full gateway compromise from a read only viewer role.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] A request body field reaches provider code with any of: a credential object, a file path, an executable path, an endpoint override.
- [ ] The request body check lists blocked fields instead of allowed fields.
- [ ] Prompt templates are rendered without a sandbox.
- [ ] Test, preview and transform utilities are open to every authenticated user.

## How to Prevent

**Allowlist request fields**

- Define the exact fields each inference route accepts. Drop everything else before it reaches provider code.
- Take credential objects, file paths, executables and endpoint overrides only from server side configuration. Never take them from clients.

**Render templates safely**

- Use plain variable substitution for prompt templates. Where a template engine is required, use its sandboxed mode with no access to object internals, imports and environment variables.
- Treat the sandbox as one layer only. Render templates in a process that holds no gateway secrets, because template sandboxes have been escaped in practice (CVE-2026-90970).

**Restrict utilities**

- Limit test, preview and transform endpoints to administrators. Disable them in production.

## Example Attack Scenarios

### Scenario 1: Viewer role reads the master key

A user with a read only viewer role calls a request transform utility and passes a cloud credential object under an alias that the blocklist does not cover. The credential loader reads `/proc/self/environ` and sends its contents to a token URL the attacker controls.

### Scenario 2: Template code execution

An authenticated user submits a prompt template to a test endpoint. The template engine evaluates an expression that reaches Python internals and runs a shell command inside the gateway container.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-145673 / GHSA-g5ff-637f-6q2m](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m) | High | `/utils/transform_request` passed caller supplied Vertex AI credentials to the credential loader, because the `vertex_ai_credentials` alias was missing from the blocklist. Any authenticated user, including `internal_user_viewer`, could read local files. Command execution followed when `GOOGLE_EXTERNAL_ACCOUNT_ALLOW_EXECUTABLES=1` was set. |
| LiteLLM | [CVE-2026-145672 / GHSA-qwjr-vrvc-999g](https://github.com/advisories/GHSA-qwjr-vrvc-999g) | Critical (unreviewed) | On Enterprise licensed proxies, callback parameters such as `gcs_path_service_account` in LLM route requests set a local file path. The proxy read that file and sent it to a URL the attacker chose. Unauthenticated attackers could exfiltrate `/proc/self/environ` with `LITELLM_MASTER_KEY` and provider keys. |
| LiteLLM | [CVE-2026-42203 / GHSA-xqmj-j6mv-4862](https://github.com/BerriAI/litellm/security/advisories/GHSA-xqmj-j6mv-4862) | High | Server side template injection in `POST /prompts/test`. Templates were rendered without a sandbox, so any authenticated user could run code in the proxy process with access to its environment. |
| GitLab AI Gateway | [CVE-2026-90970 / GHSA-5295-vp56-jghq](https://github.com/advisories/GHSA-5295-vp56-jghq) | Critical (unreviewed) | A crafted custom flow configuration escaped the prompt template sandbox. An authenticated user with Duo Agent Platform access could run arbitrary commands on the AI Gateway. Fixed in 19.2.4, 19.3.2 and 19.4.1. See the [GitLab patch release](https://docs.gitlab.com/releases/patches/other-patches/patch-release-gitlab-ai-gateway-19-4-1-released/). |

## Related Weaknesses

- [CWE-73: External Control of File Name and Path](https://cwe.mitre.org/data/definitions/73.html)
- [CWE-1336: Improper Neutralization of Special Elements Used in a Template Engine](https://cwe.mitre.org/data/definitions/1336.html)
- [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG04-2026-Request-Parameter-Injection.md)
