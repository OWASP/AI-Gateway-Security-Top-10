# OWASP AI Gateway Security Top 10

The ten most critical security risks in AI gateways and LLM proxies, each backed by real world vulnerabilities.

**Status:** 2026 draft (v0.1), Phase 1: Drafting.

## Why

AI gateways, also called LLM proxies and LLM routers, sit between applications and model providers. A single gateway holds the upstream API keys of every team, issues virtual keys, routes requests across providers and models, enforces budgets and guardrails, caches responses and logs prompts and completions. Many gateways also broker tool calls to MCP servers.

That concentration of credentials, traffic and policy makes the gateway one of the most valuable targets in an AI stack. Through 2025 and 2026, open source and commercial gateways published a steady stream of security advisories: SQL injection in key verification, control plane endpoints without role checks, SSRF through request parameters, cache keys that leak identities across tenants, MCP stdio command execution and a supply chain compromise of a widely used gateway package.

The OWASP AI Gateway Security Top 10 identifies the ten most critical risk categories specific to AI gateways. Every category is grounded in publicly disclosed vulnerabilities. Every page gives builders, defenders and testers a concrete checklist, prevention guidance and example attack scenarios.

## The List (2026)

| ID | Risk | Threat actors |
|---|---|---|
| AIG01 | [Sensitive Data Leakage](2026/AIG01-2026-Sensitive-Data-Leakage.md) | P1, P2 |
| AIG02 | [Control Plane Exposure](2026/AIG02-2026-Control-Plane-Exposure.md) | P1, P2 |
| AIG03 | [Model Authorization Bypass](2026/AIG03-2026-Model-Authorization-Bypass.md) | P2 |
| AIG04 | [Request Parameter Injection](2026/AIG04-2026-Request-Parameter-Injection.md) | P1, P2 |
| AIG05 | [Gateway Server Side Request Forgery](2026/AIG05-2026-Gateway-SSRF.md) | P1, P2 |
| AIG06 | [Guardrail Bypass](2026/AIG06-2026-Guardrail-Bypass.md) | P2 |
| AIG07 | [Cache Key Collision](2026/AIG07-2026-Cache-Key-Collision.md) | P1, P2 |
| AIG08 | [Unauthorized Tool Execution](2026/AIG08-2026-Unauthorized-Tool-Execution.md) | P1, P2 |
| AIG09 | [Unbounded Token Consumption](2026/AIG09-2026-Unbounded-Consumption.md) | P1, P2 |
| AIG10 | [Supply Chain Compromise](2026/AIG10-2026-Supply-Chain-Compromise.md) | P0 |

Threat actor tiers: **P0** supply chain attacker, **P1** unauthenticated network attacker, **P2** authenticated low privilege user. See [Methodology](2026/methodology.md).

## Repository Layout

```
AI-Gateway-Security-Top-10/
├── index.md                 # OWASP project page
├── tab_top10.md             # Top 10 tab
├── tab_acknowledgements.md  # Leaders and contributors
├── info.md, leaders.md      # OWASP sidebar
├── project.owasp.yaml       # OWASP project metadata
├── 2026/
│   ├── methodology.md       # Scope, threat actors, selection criteria, data sources
│   └── AIG01-2026-*.md … AIG10-2026-*.md
├── assets/images/
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE.md               # CC BY-SA 4.0
```

## Each Risk Page Contains

Description, common weaknesses, impact, a vulnerability checklist, prevention guidance, example attack scenarios, verified real world precedents with advisory links, related CWEs and references.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Project Leaders

- **Anjali S** ([anjali.shukla@owasp.org](mailto:anjali.shukla@owasp.org))
- **Divyanshu S** ([divyanshu.shukla@owasp.org](mailto:divyanshu.shukla@owasp.org))

Anjali S and Divyanshu S publish their research at [peachycloudsecurity.com](https://peachycloudsecurity.com) and on [YouTube](https://www.youtube.com/@peachycloudsecurity).

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [LICENSE.md](LICENSE.md).
