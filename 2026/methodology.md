---

layout: col-sidebar
title: "AI Gateway Security Top 10 2026 Methodology"
tags: aigatewaytopten

---

# Methodology

## Scope

An **AI gateway** is any service that sits between AI applications and model providers and performs at least one of these functions: credential brokering, virtual key issuance, routing and fallback, budget and rate enforcement, guardrails, caching, logging and MCP tool brokering. Examples include LLM proxies, LLM routers, AI features of API gateways and MCP gateways.

## Selection Criteria

1. **Gateway specific.** The risk arises from a function that AI gateways perform. The concentration of credentials and traffic in the gateway raises its impact.
2. **Evidenced.** Each category has at least one publicly disclosed vulnerability in a gateway product, linked to its advisory.
3. **Actionable.** Each category maps to controls that builders and operators implement and testers verify.

## Data Sources

The 2026 draft was built from published security advisories, read on 2026-12-25 and 2026-12-26:

- [LiteLLM security advisories](https://github.com/BerriAI/litellm/security/advisories)
- [Bifrost security advisories](https://github.com/maximhq/bifrost/security/advisories)
- [New API security advisories](https://github.com/QuantumNous/new-api/security/advisories)
- [Kong Gateway and Kong AI Gateway advisories](https://github.com/advisories?query=Kong+Gateway) in the GitHub Advisory Database
- [MLflow AI Gateway advisories](https://github.com/advisories?query=MLflow+AI+Gateway) in the GitHub Advisory Database
- [IBM ContextForge MCP Gateway advisories](https://github.com/advisories?query=ContextForge) in the GitHub Advisory Database
- [GitLab AI Gateway patch releases](https://docs.gitlab.com/releases/patches/)

Every precedent cited on a risk page was checked against its advisory: identifier, affected product, severity and the behavior described. Severity marked unreviewed comes from an advisory that GitHub has not reviewed. Each precedent summary states the access the attack requires.

## Ranking

The draft order reflects the prevalence and impact observed in the data sources and the review of the project leaders. Ranking will be revisited with community input during Phase 2.
