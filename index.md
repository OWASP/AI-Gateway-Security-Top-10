---

layout: col-sidebar
title: OWASP AI Gateway Security Top 10
tags: aigatewaytopten
level: 2
type: documentation
pitch: The ten most critical security risks in AI gateways and LLM proxies, each backed by real-world vulnerabilities.

---

## About the AI Gateway Security Top 10

AI gateways, also called LLM proxies or LLM routers, sit between applications and model providers. A single gateway typically holds the upstream API keys of every team, issues virtual keys, routes requests across providers and models, enforces budgets and guardrails, caches responses, logs prompts and completions, and increasingly brokers tool calls to MCP servers.

That concentration of credentials, traffic and policy makes the gateway one of the most valuable targets in an AI stack. In 2026, open-source and commercial gateways published a steady stream of security advisories: SQL injection in key verification, control-plane endpoints without role checks, SSRF through request parameters, cache keys that leak identities across tenants, MCP stdio command execution, and a supply chain compromise of a widely used gateway package.

The OWASP AI Gateway Security Top 10 identifies the ten most critical risk categories specific to AI gateways. Every category is grounded in publicly disclosed vulnerabilities, and every page gives builders, defenders and testers a concrete checklist, prevention guidance and example attack scenarios.

## Who This Is For

- **Builders** of gateways and LLM proxies, to design controls in from the start.
- **Platform and security teams** that deploy a gateway, to configure and assess it.
- **Penetration testers and researchers**, to structure gateway assessments.

## Top 10 (2026)

* AIG01:2026 - [Sensitive Data Leakage](2026/AIG01-2026-Sensitive-Data-Leakage)
* AIG02:2026 - [Control Plane Exposure](2026/AIG02-2026-Control-Plane-Exposure)
* AIG03:2026 - [Model Authorization Bypass](2026/AIG03-2026-Model-Authorization-Bypass)
* AIG04:2026 - [Parameter Path Injection](2026/AIG04-2026-Parameter-Path-Injection)
* AIG05:2026 - [Gateway Server-Side Request Forgery](2026/AIG05-2026-Gateway-SSRF)
* AIG06:2026 - [Guardrail Bypass](2026/AIG06-2026-Guardrail-Bypass)
* AIG07:2026 - [Cache Key Collision](2026/AIG07-2026-Cache-Key-Collision)
* AIG08:2026 - [Unauthorized Tool Execution](2026/AIG08-2026-Unauthorized-Tool-Execution)
* AIG09:2026 - [Unbounded Token Consumption](2026/AIG09-2026-Unbounded-Consumption)
* AIG10:2026 - [Supply Chain Compromise](2026/AIG10-2026-Supply-Chain-Compromise)

### Overview

| ID | Risk | Threat actors | Description |
|---|---|---|---|
| AIG01 | [Sensitive Data Leakage](2026/AIG01-2026-Sensitive-Data-Leakage) | P1, P2 | Provider keys, master keys, virtual keys, PII or prompts leave the gateway through its database, logs, error paths or outbound requests. |
| AIG02 | [Control Plane Exposure](2026/AIG02-2026-Control-Plane-Exposure) | P1, P2 | Configuration, user and RBAC management endpoints are reachable from inference traffic or miss role checks, enabling escalation to gateway administrator. |
| AIG03 | [Model Authorization Bypass](2026/AIG03-2026-Model-Authorization-Bypass) | P2 | Callers reach models, credentials or other tenants' outputs they were not granted, through aliases, wildcards, token issuers or unscoped task IDs. |
| AIG04 | [Parameter Path Injection](2026/AIG04-2026-Parameter-Path-Injection) | P2 | Inference payload fields that carry credential paths, file references, endpoint overrides or templates lead to local file read or code execution. |
| AIG05 | [Gateway Server-Side Request Forgery](2026/AIG05-2026-Gateway-SSRF) | P2 | The gateway's outbound HTTP client is steered to internal services or cloud metadata through endpoint overrides, media URLs, webhooks or MCP server URLs. |
| AIG06 | [Guardrail Bypass](2026/AIG06-2026-Guardrail-Bypass) | P2 | Safety and policy guardrails are skipped, ignored or turned into an execution surface through opt-outs, verdict handling or custom-code sandboxes. |
| AIG07 | [Cache Key Collision](2026/AIG07-2026-Cache-Key-Collision) | P1, P2 | Flawed construction of session, identity or response cache keys lets one caller receive another caller's identity or cached responses. |
| AIG08 | [Unauthorized Tool Execution](2026/AIG08-2026-Unauthorized-Tool-Execution) | P2 | The gateway runs MCP servers, stdio commands or tools that callers were not entitled to, turning tool brokering into command execution. |
| AIG09 | [Unbounded Token Consumption](2026/AIG09-2026-Unbounded-Consumption) | P2 | Quota races, billing arithmetic errors, unauthenticated spend writes or missing execution limits enable denial of wallet and service exhaustion. |
| AIG10 | [Supply Chain Compromise](2026/AIG10-2026-Supply-Chain-Compromise) | P0 | Tampered packages, images or build pipelines deploy a malicious gateway that harvests the credentials it is trusted to hold. |

## Threat Actors

Each risk is tagged with the attacker tiers it applies to:

- **P0:** supply chain attacker who tampers with the gateway's packages, images or build pipeline.
- **P1:** unauthenticated network attacker who can reach the gateway.
- **P2:** authenticated low-privilege user or virtual-key holder.

Selection criteria and data sources are described in the [Methodology](2026/methodology).

## Road Map

- **Phase 1: Drafting** (current). Initial list, risk pages and verified real-world precedents.
- **Phase 2: Community review.** Public review of categories, ranking and precedents through GitHub issues and pull requests.
- **Phase 3: Release candidate.** Incorporate feedback and pilot the checklists in real gateway assessments.
- **Phase 4: Release.** Publish the first stable version.
- **Phase 5: Continuous improvement.** Periodic updates as new advisories and attack techniques appear.

## Contributing

Contributions are welcome. Read the [contribution guidelines](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/CONTRIBUTING.md) before opening an issue or pull request.

## Licensing

The OWASP AI Gateway Security Top 10 is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). See [LICENSE.md](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/LICENSE.md).

## Project Leaders

- [Anjali S](mailto:anjali.shukla@owasp.org)
- [Divyanshu S](mailto:divyanshu.shukla@owasp.org)
