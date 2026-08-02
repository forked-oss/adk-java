# WebSocket /run_live allows any origin without authentication

## JAVA-005 — WebSocket /run_live allows any origin without authentication

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-942: Permissive Cross-domain Policy with Untrusted Domains |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` → **5.1** |

### Description

Live agent WebSocket endpoint registers with `setAllowedOrigins("*")` and authenticates sessions solely via query parameters (`app_name`, `user_id`, `session_id`) with no token validation.

### Evidence

- `dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:39` — `.setAllowedOrigins("*")`
- `dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java:94-98` — params from query string
- `dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java:136-148` — session lookup, no auth token

### Trace

```
Malicious web page (any origin)
  → new WebSocket("ws://victim:8080/run_live?app_name=X&session_id=Y&user_id=Z")
  → CORS/origin check passes (*)
  → Bidirectional live agent stream
```

### Remediation

Restrict WebSocket origins; require auth token; use cookie-based session binding.
