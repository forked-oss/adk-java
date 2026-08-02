# MCP stdio transport spawns arbitrary processes from configuration

## JAVA-008 — MCP stdio transport spawns arbitrary processes from configuration

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-78: Improper Neutralization of Special Elements used in an OS Command |
| **CVSS 4.0** | `CVSS:4.0/AV:L/AC:L/AT:P/PR:H/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` → **6.6** |

### Description

`DefaultMcpTransportBuilder` instantiates `StdioClientTransport` from `ServerParameters` containing arbitrary `command`, `args`, and `env`. If an attacker can influence agent/MCP config, they achieve local command execution.

### Evidence

- `core/src/main/java/com/google/adk/tools/mcp/DefaultMcpTransportBuilder.java:30-31` — `new StdioClientTransport(serverParameters, jsonMapper)`
- `core/src/main/java/com/google/adk/tools/mcp/StdioServerParameters.java:35-60` — `command()`, `args()`, `env()`

### Trace

```
Agent YAML / env defines MCP stdio: command="/bin/sh", args=["-c", "malicious"]
  → McpToolset connects
  → DefaultMcpTransportBuilder.build(ServerParameters)
  → Process spawned
```

### Remediation

Allowlist MCP commands; run MCP servers as dedicated low-privilege user; validate config signatures.
