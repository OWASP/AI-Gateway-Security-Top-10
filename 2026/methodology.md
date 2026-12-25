---

layout: col-sidebar
title: "AI Gateway Security Top 10 2026 - Methodology"
tags: aigatewaytopten

---

# Methodology

## Scope

An **AI gateway** is any service that sits between AI applications and model providers and performs one or more of: credential brokering, virtual key issuance, routing and fallback, budget and rate enforcement, guardrails, caching, logging, or MCP and tool brokering. Examples include LLM proxies and routers, AI features of API gateways, and MCP gateways.

Risks that belong to the model itself (for example jailbreaks of a model's alignment) are covered by the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/). Risks of MCP servers and clients are covered by the [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/). This list covers what is specific to the gateway layer.

## Threat Actors

| Tier | Attacker | Typical access |
|---|---|---|
| P0 | Supply chain attacker | Write access to a source repository, CI/CD pipeline, package registry, image registry or plugin source used by the gateway |
| P1 | Unauthenticated network attacker | Network reach to the gateway's inference or management listener, no valid credential |
| P2 | Authenticated low-privilege user | A valid virtual key, viewer or internal-user role, or team membership |

## Selection Criteria

1. **Gateway-specific.** The risk arises from a function that AI gateways perform, or is made materially worse by the gateway's concentration of credentials and traffic.
2. **Evidenced.** Each category has at least one publicly disclosed vulnerability in a real gateway product, linked to its advisory.
3. **Actionable.** Each category maps to controls that a builder or operator can implement and a tester can verify.

## Data Sources

The 2026 draft was built from published security advisories, read on 2026-12-25:

- [BerriAI/litellm](https://github.com/BerriAI/litellm/security) repository advisories (60 published).
- [maximhq/bifrost](https://github.com/maximhq/bifrost/security) repository advisories (7 published).
- [GitHub Advisory Database](https://github.com/advisories) entries for Kong Gateway Enterprise / Kong AI Gateway, MLflow AI Gateway, IBM ContextForge MCP Gateway and New API.

Every precedent cited on a risk page was checked against its advisory: identifier, affected product, severity and the behaviour described.

## Ranking

The draft order reflects the prevalence and impact observed in the data sources and the review of the project leaders. Ranking will be revisited with community input during Phase 2.
