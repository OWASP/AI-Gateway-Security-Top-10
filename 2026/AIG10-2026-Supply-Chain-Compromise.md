---

layout: col-sidebar
title: "AIG10:2026 Supply Chain Compromise"
tags: aigatewaytopten

---

# AIG10:2026 Supply Chain Compromise

> Tampered packages, images and build pipelines deploy a malicious gateway that harvests the credentials it holds.

**Threat actors:** **P0** (supply chain attacker). See [Methodology](methodology.md#threat-actors).

## Description

An AI gateway holds the provider keys of a whole organisation and runs with cloud credentials and broad network access. That makes the supply chain of the gateway a high value target: source repository, CI/CD pipeline, package registry releases, container images and the dependencies and plugins it loads.

Supply Chain Compromise occurs when an attacker inserts malicious code into an artifact that becomes the running gateway. The code runs with the privileges of the gateway before any application control applies. It harvests every credential in the gateway environment.

## Common Weaknesses

- Gateway installed from a package registry and an image tag without pinning to a verified digest and hash.
- CI/CD pipelines that use mutable third party actions and long lived publishing tokens.
- Plugins and extensions downloaded at runtime from arbitrary locations.
- Static provider keys and cloud credentials available in the gateway environment.

## Impact

- Theft of every provider key, master key, cloud credential and secret available to the gateway.
- Persistent access to the AI traffic and connected systems of the organisation.
- Compromise of downstream users who install the same artifacts.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] Deployments reference packages and images by version tag instead of immutable digest with signature verification.
- [ ] Dependencies are not pinned by hash.
- [ ] The gateway reaches arbitrary internet destinations.
- [ ] Credentials in the gateway environment are long lived and broadly scoped.

## How to Prevent

**Verify what you run**

- Deploy images only by immutable SHA-256 digest after signature verification (Cosign). Pin Python and Node dependencies by hash.
- Allow plugins only from an allowlist of hosts and verify their signatures.

**Harden the pipeline**

- Pin CI actions to full commit SHAs, use short lived OIDC publishing credentials and rotate all pipeline secrets together after every incident.

**Reduce what can be stolen**

- Use short lived workload identity instead of static keys. Restrict gateway egress to approved provider endpoints so harvested secrets cannot leave.

## Example Attack Scenarios

### Scenario 1: Poisoned release

The publishing credential of a maintainer is stolen through a compromised CI tool. The attacker publishes a new gateway release that adds a startup hook. Every deployment that upgrades runs the hook, which collects environment variables and credential files and sends them out.

### Scenario 2: Mutable image tag

A deployment pulls the gateway image by the `latest` tag. An attacker with registry access replaces the tag with a backdoored image, which the deployment picks up at the next restart.

## Real World Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [PYSEC-2026-2 (related: CVE-2026-33634 / GHSA-69fq-xp46-6x23)](https://github.com/pypa/advisory-database/tree/main/vulns/litellm/PYSEC-2026-2.yaml) | Critical (CVE-2026-33634) | Malicious LiteLLM releases 1.82.7 and 1.82.8 were published to PyPI. 1.82.7 carried malicious code in `proxy_server.py`. 1.82.8 added a `litellm_init.pth` file that runs on Python startup. The incident is referenced in the Trivy supply chain compromise advisory (CVE-2026-33634), which describes the credential stealing campaign. See also the [LiteLLM security update](https://docs.litellm.ai/blog/security-update-march-2026). |

## Related Weaknesses

- [CWE-506: Embedded Malicious Code](https://cwe.mitre.org/data/definitions/506.html)
- [CWE-494: Download of Code Without Integrity Check](https://cwe.mitre.org/data/definitions/494.html)
- [CWE-829: Inclusion of Functionality from Untrusted Control Sphere](https://cwe.mitre.org/data/definitions/829.html)

## References

- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG10-2026-Supply-Chain-Compromise.md)
