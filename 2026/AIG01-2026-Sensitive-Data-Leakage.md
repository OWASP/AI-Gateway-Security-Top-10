---

layout: col-sidebar
title: "AIG01:2026 - Sensitive Data Leakage"
tags: aigatewaytopten

---

# AIG01:2026 Sensitive Data Leakage

> Provider keys, master keys, virtual keys, PII or prompts leave the gateway through its database, logs, error paths or outbound requests.

**Threat actors:** **P1** (unauthenticated network attacker); **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

An AI gateway is a concentration point for secrets. It stores the upstream provider API keys of every team, the master or admin key of the proxy, the virtual keys it issues, and it sees every prompt and completion that passes through it. Many gateways also persist request and response bodies for spend tracking, debugging and analytics.

Sensitive Data Leakage occurs when any of that material reaches a party that should not have it: through injection into the gateway's own data store, through logs and spend records that keep raw headers or keys, through error messages, or through request fields that make the gateway send stored credentials to a destination the caller chooses.

## Common Weaknesses

- Caller-supplied values (for example the `Authorization` header) concatenated into database queries used during key verification.
- Request headers, including `Authorization` and `Cookie`, or unhashed virtual keys written to spend logs, traces or logging callbacks.
- Request-body parameters that select or override the credential the gateway uses, letting the caller redirect a stored secret to an endpoint they control.
- Prompts and completions stored in plaintext and readable by roles that do not own them.

## Impact

- Theft of upstream provider keys, leading to direct billing fraud and access to the organisation's provider accounts.
- Theft of the gateway master key, leading to full administrative control of the gateway.
- Disclosure of confidential prompts, completions and personal data processed by AI applications.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Provider keys are stored in the gateway database or configuration in a form the gateway process can return or log.
- [ ] Spend logs, request logs or logging callbacks contain raw request headers, virtual keys or credential-bearing parameters.
- [ ] Any request-body field can change which credential, tenant or endpoint the gateway uses for an outbound call.
- [ ] Error responses include stack traces, upstream URLs, query text or configuration values.
- [ ] Database access in authentication paths is not fully parameterised.

## How to Prevent

**Protect stored secrets**

- Keep provider and master keys in a secrets manager or vault and inject them at runtime; encrypt any key that must be stored, with the encryption key held outside the database.
- Store virtual keys only as hashes and compare hashes during authentication.

**Remove secrets from telemetry**

- Strip `Authorization`, `Cookie`, `x-api-key` and provider credential headers before anything is written to logs, spend records or callbacks.
- Redact or tokenise PII and secrets in stored prompts; offer per-team retention and zero-data-retention settings.

**Close credential-steering paths**

- Reject client-supplied credential, credential-path and endpoint parameters on inference routes by default (allowlist, not blocklist).
- Parameterise every database query, especially in authentication and error-handling code.

**Fail closed**

- Return generic error messages to callers and keep diagnostic detail in protected server-side logs.

## Example Attack Scenarios

### Scenario 1: Unauthenticated key dump through the authentication path

An attacker sends a crafted `Authorization` header to a public inference route. The value is concatenated into the query that looks up the key, and the query runs in an error-handling branch. The attacker reads rows from the gateway database, including the credentials it manages.

### Scenario 2: Header capture in spend logs

Prompt logging is enabled for debugging. The gateway stores full request headers in its spend log table. A user with read access to spend logs collects other users' bearer tokens and session cookies.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-42208 / GHSA-r75f-5x8p-qvmc](https://github.com/BerriAI/litellm/security/advisories/GHSA-r75f-5x8p-qvmc) | Critical | SQL injection in the proxy API key check. A crafted `Authorization` header sent to any LLM route reached the vulnerable query through the error-handling path, allowing unauthenticated read (and possibly modification) of the proxy database and the credentials it manages. |
| LiteLLM | [CVE-2026-147684 / GHSA-xpf6-jpp2-mm7r](https://github.com/BerriAI/litellm/security/advisories/GHSA-xpf6-jpp2-mm7r) | Medium | Request headers, including `Authorization` and `Cookie`, were stored in spend logs when prompt logging was enabled. |
| LiteLLM | [GHSA-2rwg-2wh4-7c4f](https://github.com/BerriAI/litellm/security/advisories/GHSA-2rwg-2wh4-7c4f) | High | Authenticated secret exfiltration via Azure Entra credential parameters in the request body. |

## Related Weaknesses

- [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html)
- [CWE-532: Insertion of Sensitive Information into Log File](https://cwe.mitre.org/data/definitions/532.html)
- [CWE-89: Improper Neutralization of Special Elements used in an SQL Command](https://cwe.mitre.org/data/definitions/89.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG01-2026-Sensitive-Data-Leakage.md)
