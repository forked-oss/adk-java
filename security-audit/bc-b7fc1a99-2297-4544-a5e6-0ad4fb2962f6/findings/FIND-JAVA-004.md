# MCP Stdio Spawns Arbitrary Commands from Agent Configuration

## Summary

`StdioServerParameters.toServerParameters()` builds MCP stdio transport from YAML-configured `command`, `args`, and `env`, spawning arbitrary processes when agents use MCP stdio toolsets.

## Affected Repository and Revision

- Repository: forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature

MCP stdio transport (`core/.../tools/mcp/StdioServerParameters.java`)

## Threat Scenario

Agent configuration (or compromised YAML) specifies `command: /bin/sh` with malicious args; server spawns on agent load/tool invocation.

## Root Cause

No allowlist or validation on MCP stdio command parameters.

Evidence: `adk-java@ec93f50:core/src/main/java/com/google/adk/tools/mcp/StdioServerParameters.java:35-60`, `DefaultMcpTransportBuilder.java:30-31`

## Impact

Remote code execution when untrusted parties can supply agent configuration.

## CWE and CVSS

- **CWE:** CWE-78 (OS Command Injection)
- **CVSS 4.0:** `CVSS:4.0/AV:L/AC:L/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` — **7.3 (High)** (requires config control)

## Remediation

Require explicit opt-in for stdio MCP; allowlist commands; run in sandbox.

## Structured Evidence Record

```json
{"id": "FIND-JAVA-004", "truth": "confirmed", "prerequisite": "untrusted agent YAML", "evidence": ["adk-java@ec93f50:core/src/main/java/com/google/adk/tools/mcp/StdioServerParameters.java:35-60"]}
```
