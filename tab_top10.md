---
title: Top 10
layout: null
tab: true
order: 2
tags: aigatewaytopten
---

## OWASP AI Gateway Security Top 10 (2026 draft, v0.1)

### AIG01:2026 - [Sensitive Data Leakage](2026/AIG01-2026-Sensitive-Data-Leakage)

Sensitive Data Leakage occurs when any of that material reaches a party that should not have it: through injection into the gateway's own data store, through logs and spend records that keep raw headers or keys, through error messages, or through request fields that make the gateway send stored credentials to a destination the caller chooses.

### AIG02:2026 - [Control Plane Exposure](2026/AIG02-2026-Control-Plane-Exposure)

Control Plane Exposure occurs when management functions are reachable by callers who should only use the data plane, or when individual management routes do not enforce the administrator role. Because the control plane can change routing, register code and rewrite credentials, a single missing check usually leads to full compromise.

### AIG03:2026 - [Model Authorization Bypass](2026/AIG03-2026-Model-Authorization-Bypass)

Model Authorization Bypass occurs when the identifier the caller supplies is checked before it is resolved, or not checked against the caller at all. The result is use of models and upstream credentials outside the caller's grant, or access to outputs that belong to another user or tenant.

### AIG04:2026 - [Parameter Path Injection](2026/AIG04-2026-Parameter-Path-Injection)

Parameter Path Injection occurs when a caller can supply such a field in an inference or utility request and the gateway hands it to an SDK, template engine or loader that reads files, runs commands or evaluates code. Blocklists of 'dangerous' parameters are a common and fragile defence, because SDKs accept aliases and nested forms.

### AIG05:2026 - [Gateway Server-Side Request Forgery](2026/AIG05-2026-Gateway-SSRF)

Gateway SSRF occurs when a caller can make the gateway send a request to a destination of their choosing, such as `169.254.169.254`, `127.0.0.1` or an internal service. Because the gateway usually runs with cloud credentials and broad network reach, SSRF from a gateway commonly leads to credential theft and lateral movement.

### AIG06:2026 - [Guardrail Bypass](2026/AIG06-2026-Guardrail-Bypass)

Guardrail Bypass occurs when a caller can avoid a guardrail that should apply to them, when the gateway misreads the guardrail's verdict, or when the guardrail mechanism itself executes untrusted code inside the gateway process.

### AIG07:2026 - [Cache Key Collision](2026/AIG07-2026-Cache-Key-Collision)

Cache Key Collision occurs when two different callers or contexts produce the same cache key. Keys built from token prefixes, from the prompt alone, or without the host, tenant or permission scope let an attacker inherit a cached identity or receive responses generated for someone else.

### AIG08:2026 - [Unauthorized Tool Execution](2026/AIG08-2026-Unauthorized-Tool-Execution)

Unauthorized Tool Execution occurs when a caller can make the gateway start processes, connect to MCP servers or invoke tools outside what an administrator approved. Because stdio servers are processes on the gateway host, any path that accepts a stdio configuration from a non-admin is effectively remote command execution.

### AIG09:2026 - [Unbounded Token Consumption](2026/AIG09-2026-Unbounded-Consumption)

Unbounded Token Consumption occurs when a caller can consume more than their allowance, credit their own balance, corrupt the spend ledger, or exhaust gateway resources. Typical causes are non-atomic quota updates, unchecked arithmetic on user-controlled quantities, missing limits on code or stream execution, and spend data accepted from untrusted input.

### AIG10:2026 - [Supply Chain Compromise](2026/AIG10-2026-Supply-Chain-Compromise)

Supply Chain Compromise occurs when an attacker inserts malicious code into any artifact that becomes the running gateway. The code runs with the gateway's privileges before any application-level control applies, so the usual result is silent harvesting of every credential in the gateway environment.
