# MCP HTTP/SSE transports lack SSRF protections

## JAVA-009 — MCP HTTP/SSE transports lack SSRF protections

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-918: Server-Side Request Forgery |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N` → **6.4** |

### Description

MCP HTTP and SSE clients are built from URLs in `SseServerParameters` and `StreamableHttpServerParameters` without blocking private IP ranges, localhost, or cloud metadata endpoints.

### Evidence

- `core/src/main/java/com/google/adk/tools/mcp/DefaultMcpTransportBuilder.java:33-49` — `HttpClientSseClientTransport.builder(sseServerParams.url())`
- `core/src/main/java/com/google/adk/tools/mcp/DefaultMcpTransportBuilder.java:50-67` — `HttpClientStreamableHttpTransport.builder(split.baseUri())`
- No URL validation / blocklist in builder or parameters classes

### Trace

```
MCP config url = "http://169.254.169.254/latest/meta-data/"
  → DefaultMcpTransportBuilder.build()
  → HttpClient connects to cloud metadata
```

### Remediation

Validate MCP URLs against allowlist; block RFC1918, link-local, and metadata IPs; require HTTPS.
