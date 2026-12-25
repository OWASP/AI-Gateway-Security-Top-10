<p align="center">
  <img src="assets/images/logo.png" alt="OWASP AI Gateway Security Top 10" width="640">
</p>

# OWASP AI Gateway Security Top 10

The ten most critical security risks in AI gateways and LLM proxies. Every risk is backed by a publicly disclosed vulnerability in a popular AI gateway, with a checklist, prevention guidance and attack scenarios.

> **Status:** 2026 draft (v0.1), Phase 1: Drafting.

## Why

AI gateways, also called LLM proxies and LLM routers, sit between applications and model providers. A single gateway holds the upstream API keys of every team, issues virtual keys, routes requests across providers and models, enforces budgets and guardrails, caches responses and logs prompts and completions. Many gateways also broker tool calls to MCP servers.

This makes the gateway a high value target. In 2025 and 2026, gateway vendors published advisories for SQL injection, control plane endpoints without role checks, SSRF, cross tenant cache leaks, MCP command execution and a supply chain compromise.

The OWASP AI Gateway Top 10 identifies the ten most critical risk categories specific to AI gateways. Every category is grounded in publicly disclosed vulnerabilities. Every page gives builders, defenders and testers a concrete checklist, prevention guidance and example attack scenarios.

## The List (2026)

> Selection criteria and data sources are described in the [Methodology](2026/methodology.md).

| ID | Risk |
|---|---|
| AIG01 | [Sensitive Data Leakage](2026/AIG01-2026-Sensitive-Data-Leakage.md) |
| AIG02 | [Control Plane Exposure](2026/AIG02-2026-Control-Plane-Exposure.md) |
| AIG03 | [Model Authorization Bypass](2026/AIG03-2026-Model-Authorization-Bypass.md) |
| AIG04 | [Request Parameter Injection](2026/AIG04-2026-Request-Parameter-Injection.md) |
| AIG05 | [Gateway Server Side Request Forgery](2026/AIG05-2026-Gateway-SSRF.md) |
| AIG06 | [Guardrail Bypass](2026/AIG06-2026-Guardrail-Bypass.md) |
| AIG07 | [Cache Key Collision](2026/AIG07-2026-Cache-Key-Collision.md) |
| AIG08 | [Unauthorized Tool Execution](2026/AIG08-2026-Unauthorized-Tool-Execution.md) |
| AIG09 | [Unbounded Token Consumption](2026/AIG09-2026-Unbounded-Consumption.md) |
| AIG10 | [Supply Chain Compromise](2026/AIG10-2026-Supply-Chain-Compromise.md) |



## Each Risk Page Contains

Description, common weaknesses, impact, a vulnerability checklist, prevention guidance, example attack scenarios, verified precedents with advisory links, related CWEs and references.

## Contributing

Issues and pull requests are welcome. 
- See [CONTRIBUTING.md](CONTRIBUTING.md).
- Discussion happens in [#project-ai-gateway-top-10](https://owasp.slack.com/archives/C0D0C15S6KW) on OWASP Slack.
- Join the project on owasp.org: [owasp.org/projects/ai-gateway-security-top-10](https://owasp.org/projects/ai-gateway-security-top-10?join=1).

## Project Leaders

- **Anjali S** ([Email](mailto:anjali.shukla@owasp.org) | [LinkedIn](https://www.linkedin.com/in/peachycloudsecurity/) | [Instagram](https://www.instagram.com/peachycloudsecurity/) | [YouTube](https://www.youtube.com/@peachycloudsecurity) | [Topmate](https://topmate.io/peachycloudsecurity))
- **Divyanshu S** ([Email](mailto:divyanshu.shukla@owasp.org) | [LinkedIn](https://www.linkedin.com/in/iamdivyanshu/) | [Instagram](https://www.instagram.com/peachycloudsecurity/) | [YouTube](https://www.youtube.com/@peachycloudsecurity) | [Topmate](https://topmate.io/peachycloudsecurity))

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [LICENSE.md](LICENSE.md).
