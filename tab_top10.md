---
title: Top10
displaytext: Top 10
layout: null
tab: true
order: 2
tags: aigatewaytopten
---

## OWASP AI Gateway Security Top 10 (2026 draft, v0.1)

### [AIG01:2026 Sensitive Data Leakage](2026/AIG01-2026-Sensitive-Data-Leakage)

Sensitive Data Leakage occurs when provider keys, master keys, virtual keys, PII and prompts held by the gateway reach a party that should not have them. It happens through five paths. Injection exposes the gateway database. Logs and spend records keep raw headers and keys. Error messages return internal values. Request fields make the gateway send stored credentials to a destination the caller chooses. Caching and fallback routing send prompts to models and providers outside the approved data boundary.

### [AIG02:2026 Control Plane Exposure](2026/AIG02-2026-Control-Plane-Exposure)

Control Plane Exposure occurs in three cases. Administrative APIs and management dashboards are reachable from the inference data plane. Management endpoints do not enforce strict role based access control (RBAC). The admin UI renders untrusted values without output encoding (XSS). The control plane governs model routing, virtual key issuance, user roles and upstream provider credentials. Each of these cases gives the attacker full control of the gateway.

### [AIG03:2026 Model Authorization Bypass](2026/AIG03-2026-Model-Authorization-Bypass)

Model Authorization Bypass occurs when a caller uses models, upstream credentials and outputs outside their grant. Four weaknesses cause it. The gateway checks a model alias before resolving it. The key holder overrides the model list of the key. The gateway trusts token issuers that the caller configured. Asynchronous tasks are looked up by ID alone.

### [AIG04:2026 Request Parameter Injection](2026/AIG04-2026-Request-Parameter-Injection)

Request Parameter Injection occurs when a caller places attacker controlled values in request fields that carry file paths, credential objects and templates, for example `gcs_path_service_account: /proc/self/environ`. The gateway passes these fields to provider SDKs, credential loaders and template engines that treat them as trusted configuration. That code then reads local files and runs commands inside the gateway. Blocking known field names does not stop it, because SDKs accept the same field under other names and inside nested objects.

### [AIG05:2026 Gateway Server Side Request Forgery](2026/AIG05-2026-Gateway-SSRF)

Gateway SSRF occurs when a caller makes the gateway send a request to a destination of their choosing, such as `169.254.169.254`, `127.0.0.1` and internal services. The destination arrives through endpoint overrides in the request body, image and file URLs, notification webhooks and MCP discovery documents. The gateway runs with cloud credentials and broad network reach, so SSRF from a gateway leads to credential theft and lateral movement.

### [AIG06:2026 Guardrail Bypass](2026/AIG06-2026-Guardrail-Bypass)

Guardrail Bypass occurs when the safety and policy guardrails of a gateway fail to apply. It happens in four cases. A caller opts out of a guardrail that the administrator enabled by default. The gateway misreads the verdict of a moderation integration. The gateway passes requests unchecked when a guardrail times out and when it samples traffic. Custom guardrail code escapes its sandbox and runs commands inside the gateway process.

### [AIG07:2026 Cache Key Collision](2026/AIG07-2026-Cache-Key-Collision)

Cache Key Collision occurs when a cache returns a stored result to a caller for whom it was not produced, because the key leaves out an input that changes the result or the caller's right to it. An identity cache keyed on the first characters of a token lets a forged token inherit a cached administrator session. A response cache that leaves out the tenant, the host or context the gateway adds on the server side serves the answer of one caller to another.

### [AIG08:2026 Unauthorized Tool Execution](2026/AIG08-2026-Unauthorized-Tool-Execution)

Unauthorized Tool Execution occurs when a caller makes the gateway start processes, connect to MCP servers and invoke tools outside what an administrator approved. MCP stdio servers are local processes started from a configured command, so an endpoint that accepts a stdio configuration from a regular user gives that user command execution on the gateway host.

### [AIG09:2026 Unbounded Token Consumption](2026/AIG09-2026-Unbounded-Consumption)

Unbounded Token Consumption occurs when a caller uses more provider capacity and budget than their allowance. Five weaknesses cause it. Quota updates race each other and erase deductions. Billing on quantities the user controls overflows into negative charges. Spend values come from request metadata. Inference routes accept requests without a key. Code that the user influences runs without CPU and memory limits.

### [AIG10:2026 Supply Chain Compromise](2026/AIG10-2026-Supply-Chain-Compromise)

Supply Chain Compromise occurs when an attacker inserts malicious code into an artifact that becomes the running gateway, such as source code, CI/CD pipelines, package releases, container images and plugins. The code runs with the privileges of the gateway before any application control applies. It harvests every provider key and cloud credential in the gateway environment.
