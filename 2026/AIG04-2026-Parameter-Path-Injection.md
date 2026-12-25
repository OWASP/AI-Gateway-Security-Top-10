---

layout: col-sidebar
title: "AIG04:2026 - Parameter Path Injection"
tags: aigatewaytopten

---

# AIG04:2026 Parameter Path Injection

> Inference payload fields that carry credential paths, file references, endpoint overrides or templates lead to local file read or code execution.

**Threat actors:** **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Gateways accept rich request bodies and pass many fields through to provider SDKs: credential objects, endpoint overrides, region settings, prompt templates and provider-specific options. Provider SDKs often treat these fields as trusted configuration, because they were designed to read them from the operator's own environment.

Parameter Path Injection occurs when a caller can supply such a field in an inference or utility request and the gateway hands it to an SDK, template engine or loader that reads files, runs commands or evaluates code. Blocklists of 'dangerous' parameters are a common and fragile defence, because SDKs accept aliases and nested forms.

## Common Weaknesses

- Provider credential objects accepted from the request body (for example cloud `external_account` credentials with a `credential_source`).
- Request-body safety checks based on a blocklist that misses aliases or nested objects.
- Prompt templates rendered by a full template engine without a sandbox.
- Utility or test endpoints that build provider requests from caller input and are open to every authenticated role.

## Impact

- Read of local files such as `/proc/self/environ`, disclosing the master key and provider keys.
- Remote code execution in the gateway process, which often runs as root in default container images.
- Full gateway compromise from a low-privilege or viewer role.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Any credential, file path, executable or endpoint field from the request body reaches a provider SDK or loader.
- [ ] The request-body check is a list of blocked keys rather than a list of allowed keys.
- [ ] Prompt templates are rendered with a non-sandboxed engine.
- [ ] Test, preview and transform utilities are available to all authenticated users.

## How to Prevent

**Allowlist request fields**

- Define the exact set of fields accepted on each inference route and drop everything else before it reaches provider code.
- Never accept credential objects, file paths, executables or endpoint overrides from clients; take them only from server-side configuration.

**Sandbox rendering**

- Render prompt templates in a sandboxed engine with no access to attributes, imports or the environment.

**Restrict utilities**

- Limit test, preview and transform endpoints to administrators, and disable them in production where possible.

## Example Attack Scenarios

### Scenario 1: Viewer role reads the master key

A user with a read-only viewer role calls a request-transform utility and passes a cloud credential object under an alias that the blocklist does not cover. The credential loader reads `/proc/self/environ` and sends its contents to a token URL the attacker controls.

### Scenario 2: Template code execution

An authenticated user submits a prompt template to a test endpoint. The template engine evaluates an expression that reaches Python internals and runs a shell command inside the gateway container.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-145673 / GHSA-g5ff-637f-6q2m](https://github.com/BerriAI/litellm/security/advisories/GHSA-g5ff-637f-6q2m) | High | `/utils/transform_request` passed caller-supplied Vertex AI credentials (`vertex_ai_credentials` alias missed by the blocklist) to the credential loader. Any authenticated user, including `internal_user_viewer`, could read local files; command execution was possible when `GOOGLE_EXTERNAL_ACCOUNT_ALLOW_EXECUTABLES=1` was set. |
| LiteLLM | [CVE-2026-42203 / GHSA-xqmj-j6mv-4862](https://github.com/BerriAI/litellm/security/advisories/GHSA-xqmj-j6mv-4862) | High | Server-side template injection in `POST /prompts/test`: templates were rendered without a sandbox, so any authenticated user could run code in the proxy process and expose environment secrets. |

## Related Weaknesses

- [CWE-73: External Control of File Name or Path](https://cwe.mitre.org/data/definitions/73.html)
- [CWE-1336: Improper Neutralization of Special Elements Used in a Template Engine](https://cwe.mitre.org/data/definitions/1336.html)
- [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG04-2026-Parameter-Path-Injection.md)
