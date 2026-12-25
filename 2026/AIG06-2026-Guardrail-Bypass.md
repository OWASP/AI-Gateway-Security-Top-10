---

layout: col-sidebar
title: "AIG06:2026 Guardrail Bypass"
tags: aigatewaytopten

---

# AIG06:2026 Guardrail Bypass

> Opt outs, misread verdicts, fail open timeouts and weak custom code sandboxes let callers skip guardrails and turn them into an execution surface.

**Threat actors:** **P2** (authenticated low privilege user holding a valid key). See [Methodology](methodology.md#threat-actors).

## Description

Gateways enforce content safety, prompt injection filtering, PII detection and organizational policy because every request passes through them. Guardrails run as built in filters, third party moderation integrations and custom code that operators upload.

Guardrail Bypass occurs in four cases. A caller avoids a guardrail that applies to them. The gateway misreads the verdict of a guardrail. The gateway passes requests unchecked when a guardrail times out and when it samples traffic. The guardrail mechanism runs untrusted code inside the gateway process.

## Common Weaknesses

- Per key and per request flags that let users without the admin role opt out of guardrails enabled by default.
- Integration code that ignores a flagged verdict under certain configurations.
- Custom guardrail code executed in process inside a custom Python sandbox.
- Guardrails that inspect only the first message of a conversation.
- Guardrails that skip streamed responses.
- Guardrails that pass the request on when the guardrail provider times out (fail open).
- Sampling rates below 100 percent, which leave a share of requests unchecked.

## Impact

- Harmful, non compliant and data leaking content passes to and from models despite policy.
- Remote code execution in the gateway when guardrail code escapes its sandbox.
- Loss of the compliance controls that depend on gateway enforcement.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] A setting that users without the admin role control disables a guardrail that the administrator enabled by default.
- [ ] Guardrail integrations are not tested against the actual verdict format of the provider for every threshold configuration.
- [ ] Custom guardrail code runs in the gateway process with access to its environment.
- [ ] Streaming responses, tool outputs and later messages of a conversation skip guardrails that apply to the first message.
- [ ] A guardrail provider timeout lets the request reach the model.
- [ ] Guardrails check less than 100 percent of requests on routes that carry sensitive data.

## How to Prevent

**Make policy mandatory**

- Allow only administrators to disable guardrails and change their scope. Ignore opt out fields from keys and requests.
- Lock system prompts injected by the gateway so callers cannot override them.

**Fail closed on verdicts**

- Treat every flagged, unknown, error and timeout verdict as a block. Test every integration against each threshold configuration.
- Check every request on routes that carry sensitive data. Do not sample them.

**Isolate custom code**

- Run custom guardrails out of process (separate container, Wasm, gRPC sandbox) with no access to gateway secrets. Disable runtime code test endpoints in production.

## Example Attack Scenarios

### Scenario 1: Self service opt out

A user discovers that their key accepts a field listing global guardrails to skip. They add the PII filter of the organization to it. Requests with customer data now reach the model unfiltered.

### Scenario 2: Sandbox escape through a custom guardrail

An attacker escalates a valid key to `proxy_admin`. They create a custom code guardrail whose Python escapes the in process sandbox and runs commands as the proxy process.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [CVE-2026-40217 / GHSA-wxxx-gvqv-xp7p](https://github.com/BerriAI/litellm/security/advisories/GHSA-wxxx-gvqv-xp7p) | Medium | `POST /guardrails/test_custom_code` ran user supplied Python in a custom sandbox that bytecode level techniques escaped. This gave code execution in the proxy process (root in the default Docker image). A proxy admin credential was required by default. |
| LiteLLM | [GHSA-w3rf-r5cc-8jcg](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg) | High | Any valid key could reach `proxy_admin` through spend log query injection. It could then create a `custom_code` guardrail whose code escaped its sandbox and ran commands as the proxy process. |
| LiteLLM | [GHSA-hhhc-pw35-9c3m](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m) | Medium | Users without the admin role could opt their keys out of guardrails enabled by default through `opted_out_global_guardrails`. |
| LiteLLM | [GHSA-88j6-m55w-9whj](https://github.com/BerriAI/litellm/security/advisories/GHSA-88j6-m55w-9whj) | Low | The Lakera guardrail ignored the flagged verdict of Lakera when category thresholds were set. |

## Related Weaknesses

- [CWE-693: Protection Mechanism Failure](https://cwe.mitre.org/data/definitions/693.html)
- [CWE-913: Improper Control of Dynamically Managed Code Resources](https://cwe.mitre.org/data/definitions/913.html)
- [CWE-284: Improper Access Control](https://cwe.mitre.org/data/definitions/284.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG06-2026-Guardrail-Bypass.md)
