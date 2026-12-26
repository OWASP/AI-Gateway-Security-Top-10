---

layout: col-sidebar
title: "AIG01:2026 Sensitive Data Leakage"
tags: aigatewaytopten

---

# AIG01:2026 Sensitive Data Leakage

> Provider keys, master keys, virtual keys, PII and prompts leave the gateway through its database, logs, error messages, caches and outbound requests.

## Description

An AI gateway concentrates secrets. It stores the upstream provider API keys of every team, the master key of the proxy and the virtual keys it issues. It sees every prompt and completion that passes through it. Many gateways also store request and response bodies for spend tracking, debugging and analytics.

Sensitive Data Leakage occurs when this material reaches a party that should not have it. It happens through five paths. Injection exposes the gateway database. Logs and spend records keep raw headers and keys. Error messages return internal values. Request fields make the gateway send stored credentials to a destination the caller chooses. Caching and fallback routing send prompts to models and providers outside the approved data boundary.

## Common Weaknesses

- Caller supplied values, such as the `Authorization` header, concatenated into database queries during key verification.
- Request headers, including `Authorization` and `Cookie`, written to spend logs, traces and logging callbacks.
- Virtual keys stored in the database without hashing.
- Request body parameters that select which credential the gateway uses. The caller then makes the gateway send a stored secret to an endpoint the caller controls.
- API responses that serialize the credential fields of user records.
- Prompts and completions stored in plaintext and readable by roles that do not own them.
- Authentication and the route handler parsing the same request body with different code. The checks then run on a different body than the one the handler uses.
- Semantic caches that send the prompt to an embedding model before input redaction runs.
- Fallback routes that send requests to providers and regions outside the approved list for the data they carry.

## Impact

- Theft of upstream provider keys leads to billing fraud and access to the provider accounts of the organization.
- Theft of the gateway master key gives full administrative control of the gateway.
- Disclosure of confidential prompts, completions and personal data processed by AI applications.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] Provider keys appear in any of: API responses, logs, logging callbacks.
- [ ] Raw request headers, virtual keys and credential parameters appear in any of: spend logs, request logs, logging callbacks.
- [ ] Redaction covers message text but skips tool call arguments and tool results.
- [ ] A request body field controls any of: the credential, the tenant, the destination of an outbound call.
- [ ] Error responses include any of: stack traces, upstream URLs, query text, configuration values.
- [ ] Authentication code builds database queries by string concatenation.
- [ ] User management APIs return the access tokens and keys of other users.
- [ ] Authentication and the route handler parse the request body with different code.
- [ ] The semantic cache embeds prompts before input redaction runs.
- [ ] A fallback route sends data to a provider that is not approved for that data class, including an approved provider in an unapproved region.

## How to Prevent

**Protect stored secrets**

- Keep provider keys and master keys in a secrets manager and inject them at runtime. Encrypt every key that must be stored and hold the encryption key outside the database.
- Store virtual keys only as hashes and compare hashes during authentication.

**Remove secrets from telemetry**

- Strip `Authorization`, `Cookie`, `x-api-key` and provider credential headers before anything is written to logs, spend records and callbacks.
- Redact PII and secrets in stored prompts, completions, tool call arguments and tool results.
- Set retention limits per team and support zero data retention. Apply the same limits to gateway logs and backups, because provider zero data retention does not cover data the gateway stores.
- Allow only administrators to reveal redacted values.

**Keep data inside approved boundaries**

- Run input redaction before the semantic cache embeds a prompt. Use an embedding model that is approved for raw prompts.
- Define the eligible providers and regions for each data class and enforce the list on every fallback route.

**Close credential steering paths**

- Reject client supplied credential, credential path and endpoint parameters on inference routes by default. Use an allowlist instead of a blocklist.
- Parameterize every database query, especially in authentication and error handling code.
- Exclude credential fields from every API response model.
- Parse the request body once and pass the parsed result to authentication and the route handler. Reject `Content-Type` values the gateway does not recognize.

**Hide internal detail in errors**

- Return generic error messages to callers. Keep diagnostic detail in protected server side logs.

## Example Attack Scenarios

### Scenario 1: Unauthenticated key dump through the authentication path

An attacker sends a crafted `Authorization` header to a public inference route. The value is concatenated into the key lookup query that runs in an error handling branch. The attacker reads rows from the gateway database, including the credentials it manages.

### Scenario 2: Header capture in spend logs

Prompt logging is enabled for debugging. The gateway stores full request headers in its spend log table. A user with read access to spend logs collects the bearer tokens and session cookies of other users.

## Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-42208 / GHSA-r75f-5x8p-qvmc](https://github.com/BerriAI/litellm/security/advisories/GHSA-r75f-5x8p-qvmc) | Critical | SQL injection in the proxy API key check. A crafted `Authorization` header sent to any LLM route reached the vulnerable query through the error handling path. This gave unauthenticated read access to the proxy database and the credentials it manages. |
| LiteLLM | [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv) | Critical | Authentication and the route handler parsed a mixed case form `Content-Type` differently, so request body checks ran against an empty body. A caller with any virtual key received the configured provider key at an address of their choosing and read the environment variables of the proxy, including the master key. |
| New API | [CVE-2026-64859 / GHSA-6x2c-phff-wx57](https://github.com/advisories/GHSA-6x2c-phff-wx57) | Critical | Admin user list and lookup APIs returned the `access_token` of every user, including root. An admin could use the root token to reach configuration APIs reserved for root. |
| LiteLLM | [CVE-2026-147684 / GHSA-xpf6-jpp2-mm7r](https://github.com/BerriAI/litellm/security/advisories/GHSA-xpf6-jpp2-mm7r) | Medium | Request headers, including `Authorization` and `Cookie`, were stored in spend logs when prompt logging was enabled. |
| LiteLLM | [GHSA-2rwg-2wh4-7c4f](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f) | High | An authenticated caller could exfiltrate secrets through Azure Entra credential parameters in the request body. |

## Related Weaknesses

- [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html)
- [CWE-532: Insertion of Sensitive Information into Log File](https://cwe.mitre.org/data/definitions/532.html)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)

## References

- [OWASP LLM02:2025 Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)
- [OWASP API3:2023 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- [OWASP MCP01:2025 Token Mismanagement and Secret Exposure](https://owasp.org/www-project-mcp-top-10/2025/MCP01-2025-Token-Mismanagement-and-Secret-Exposure)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG01-2026-Sensitive-Data-Leakage.md)
