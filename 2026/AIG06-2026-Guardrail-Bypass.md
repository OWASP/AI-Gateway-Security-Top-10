---

layout: col-sidebar
title: "AIG06:2026 - Guardrail Bypass"
tags: aigatewaytopten

---

# AIG06:2026 Guardrail Bypass

> Safety and policy guardrails are skipped, ignored or turned into an execution surface through opt-outs, verdict handling or custom-code sandboxes.

**Threat actors:** **P2** (authenticated low-privilege user or virtual-key holder). See [Methodology](methodology.md#threat-actors).

## Description

Gateways are a natural place to enforce content safety, prompt-injection filtering, PII detection and organisational policy, because every request passes through them. Guardrails are implemented as built-in filters, third-party moderation integrations, or custom code that operators upload.

Guardrail Bypass occurs when a caller can avoid a guardrail that should apply to them, when the gateway misreads the guardrail's verdict, or when the guardrail mechanism itself executes untrusted code inside the gateway process.

## Common Weaknesses

- Per-key or per-request flags that let non-admins opt out of default-on guardrails.
- Integration code that ignores a 'flagged' verdict under certain configurations.
- Custom guardrail code executed in-process inside a hand-rolled Python sandbox.
- Guardrails that inspect only part of the request (for example the first message) or only non-streamed responses.

## Impact

- Harmful, non-compliant or data-leaking content passes to or from models despite policy.
- Remote code execution in the gateway when guardrail code escapes its sandbox.
- Loss of trust in compliance controls that depend on gateway enforcement.

## Is Your Gateway Vulnerable?

Your gateway is likely exposed if any of the following is true:

- [ ] Any non-admin setting can disable or narrow a guardrail that the administrator made default-on.
- [ ] Guardrail integrations are not tested against the provider's actual verdict format for every threshold configuration.
- [ ] Custom guardrail code runs in the gateway process with access to its environment.
- [ ] Streaming responses, tool outputs and all messages in a conversation are not covered by the same guardrails.

## How to Prevent

**Make policy non-negotiable**

- Allow only administrators to disable or scope guardrails; ignore opt-out fields from keys and requests.
- Lock gateway-injected system prompts so callers cannot override them.

**Fail closed on verdicts**

- Treat any 'flagged', unknown or error verdict as a block, and test every integration against each threshold configuration.

**Isolate custom code**

- Run custom guardrails out of process (separate container, Wasm or gRPC sandbox) with no access to gateway secrets, and disable runtime code-test endpoints in production.

## Example Attack Scenarios

### Scenario 1: Self-service opt-out

A user discovers that their key accepts a field listing global guardrails to skip, and adds the organisation's PII filter to it. Requests with customer data now reach the model unfiltered.

### Scenario 2: Sandbox escape through a test endpoint

An administrator account is phished. The attacker uses the custom-code guardrail test endpoint to run Python that escapes the in-process sandbox and executes commands as root in the gateway container.

## Real-World Precedents

Each entry links to the public advisory. Severity is as published by the vendor or advisory database.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-40217 / GHSA-wxxx-gvqv-xp7p](https://github.com/BerriAI/litellm/security/advisories/GHSA-wxxx-gvqv-xp7p) | Medium | `POST /guardrails/test_custom_code` ran user-supplied Python in a hand-rolled sandbox that could be escaped with bytecode-level techniques, giving code execution in the proxy process (root in the default Docker image). A proxy-admin credential was required by default. |
| LiteLLM | [GHSA-hhhc-pw35-9c3m](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m) | Medium | Non-admin users could opt their keys out of default-on guardrails with `opted_out_global_guardrails`. |
| LiteLLM | [GHSA-88j6-m55w-9whj](https://github.com/BerriAI/litellm/security/advisories/GHSA-88j6-m55w-9whj) | Low | The Lakera guardrail ignored Lakera's flagged verdict when category thresholds were set. |

## Related Weaknesses

- [CWE-693: Protection Mechanism Failure](https://cwe.mitre.org/data/definitions/693.html)
- [CWE-913: Improper Control of Dynamically-Managed Code Resources](https://cwe.mitre.org/data/definitions/913.html)
- [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG06-2026-Guardrail-Bypass.md)
