# Debug trace endpoints expose OpenTelemetry span data without authentication

## Summary
DebugController exposes GET /debug/trace/{eventId} and GET /debug/trace/session/{sessionId} without authentication. These endpoints return full span attributes, trace IDs, timing, and parent span relationships from the in-memory ApiServerSpanExporter.

**Severity:** MEDIUM | **CWE:** CWE-200 | **CVSS 4.0:** N/A

## Affected Repository and Revision
- Repository: https://github.com/forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature
dev

## Threat Scenario
An unauthenticated network attacker (or malicious web page via CORS/WebSocket) reaches the ADK development or production HTTP server and exploits missing authentication and/or state-scope controls.

## Root Cause
Server endpoints accept client-supplied identity (`user_id`, `session_id`) and state mutations without binding to an authenticated principal or validating state key scopes.

## Technical Details
DebugController exposes GET /debug/trace/{eventId} and GET /debug/trace/session/{sessionId} without authentication. These endpoints return full span attributes, trace IDs, timing, and parent span relationships from the in-memory ApiServerSpanExporter.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:58-68`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:77-126`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** curl http://<target>:8000/debug/trace/session/<sessionId> returns span list with attributes.

## Impact
Information disclosure of agent execution internals, tool inputs/outputs in span attributes, session-to-trace mappings, and potentially sensitive data logged to telemetry.

## CWE and CVSS
- **CWE:** CWE-200
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Restrict debug endpoints to localhost or require authentication. Disable in production profiles. Redact sensitive span attributes.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-006",
  "title": "Debug trace endpoints expose OpenTelemetry span data without authentication",
  "severity": "medium",
  "cwe": "CWE-200",
  "evidence": [
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:58-68",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:77-126"
  ]
}
```
