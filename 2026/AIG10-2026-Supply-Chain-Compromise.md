---

layout: col-sidebar
title: "AIG10:2026 Supply Chain Compromise"
tags: aigatewaytopten

---

# AIG10:2026 Supply Chain Compromise

> Tampered packages, images and build pipelines deploy a malicious gateway that harvests the credentials it holds.

## Description

An AI gateway holds the provider keys of a whole organization and runs with cloud credentials and broad network access. That makes the supply chain of the gateway a high value target: source repository, CI/CD pipeline, package registry releases, container images and the dependencies and plugins it loads.

Supply Chain Compromise occurs when an attacker inserts malicious code into an artifact that becomes the running gateway. The code runs with the privileges of the gateway before any application control applies. It harvests every credential in the gateway environment.

## Common Weaknesses

- Gateway packages and images installed by version tag, without a pinned hash and a verified digest.
- CI/CD pipelines that use mutable third party actions and long lived publishing tokens.
- Plugins and extensions downloaded at runtime from arbitrary locations.
- Static provider keys and cloud credentials available in the gateway environment.

## Impact

- Theft of every provider key, master key, cloud credential and secret available to the gateway.
- Persistent access to the AI traffic and connected systems of the organization.
- Compromise of downstream users who install the same artifacts.

## Is Your Gateway Vulnerable?

Your gateway is exposed if any of the following is true:

- [ ] Gateway deployments use container images without pinning them to an immutable digest.
- [ ] Gateway deployments skip image signature verification or accept signatures from untrusted signers.
- [ ] Dependencies are not pinned by hash.
- [ ] The gateway reaches arbitrary internet destinations.
- [ ] Credentials in the gateway environment are long lived and broadly scoped.

## How to Prevent

**Verify what you run**

- Pin gateway images to an immutable SHA-256 digest. Before deployment, verify the signature for that digest against a trusted signing key or the expected signer identity and issuer (Cosign).
- Pin Python and Node dependencies by hash.
- Allow plugins only from an allowlist of hosts and verify their signatures.

**Harden the pipeline**

- Pin CI actions to full commit SHAs. Use short lived OIDC publishing credentials. Rotate all pipeline secrets together after every incident.

**Reduce what can be stolen**

- Use short lived workload identity instead of static keys. Restrict gateway egress to approved provider endpoints so harvested secrets cannot leave.

## Example Attack Scenarios

### Scenario 1: Poisoned release

The publishing credential of a maintainer is stolen through a compromised CI tool. The attacker publishes a new gateway release that adds a startup hook. Every deployment that upgrades runs the hook, which collects environment variables and credential files and sends them out.

### Scenario 2: Mutable image tag

A deployment pulls the gateway image by the `latest` tag. An attacker with registry access replaces the tag with a backdoored image, which the deployment picks up at the next restart.

## Precedents

Each entry links to the public advisory. Severity is the value published in the advisory.

| Product | Advisory | Severity | Summary |
|---|---|---|---|
| LiteLLM | [PYSEC-2026-2 (related: CVE-2026-33634 / GHSA-69fq-xp46-6x23)](https://github.com/pypa/advisory-database/tree/main/vulns/litellm/PYSEC-2026-2.yaml) | Critical (CVE-2026-33634) | Malicious LiteLLM releases 1.82.7 and 1.82.8 were published to PyPI. 1.82.7 carried malicious code in `proxy_server.py`. 1.82.8 added a `litellm_init.pth` file that runs on Python startup. The Trivy supply chain compromise advisory (CVE-2026-33634) references the incident and describes the credential stealing campaign. See also the [LiteLLM security update](https://docs.litellm.ai/blog/security-update-march-2026). |

## Related Weaknesses

- [CWE-506: Embedded Malicious Code](https://cwe.mitre.org/data/definitions/506.html)
- [CWE-494: Download of Code Without Integrity Check](https://cwe.mitre.org/data/definitions/494.html)
- [CWE-829: Inclusion of Functionality from Untrusted Control Sphere](https://cwe.mitre.org/data/definitions/829.html)

## References

- [Kubernetes documentation: Container images](https://kubernetes.io/docs/concepts/containers/images/)
- [Sigstore documentation: Verifying signatures](https://docs.sigstore.dev/cosign/verifying/verify/)
- [OWASP LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/)
- [OWASP MCP04:2025 Software Supply Chain Attacks and Dependency Tampering](https://owasp.org/www-project-mcp-top-10/2025/MCP04-2025%E2%80%93Software-Supply-Chain-Attacks%26Dependency-Tampering)
- [OWASP Top 10 A08:2021 Software and Data Integrity Failures](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/)

[Suggest a change on GitHub](https://github.com/OWASP/AI-Gateway-Security-Top-10/blob/main/2026/AIG10-2026-Supply-Chain-Compromise.md)
