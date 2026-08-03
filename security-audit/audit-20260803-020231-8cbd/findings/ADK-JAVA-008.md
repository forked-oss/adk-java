# WebSocket endpoint allows connections from any origin

## Summary
WebSocketConfig registers the /run_live handler with setAllowedOrigins('*'), permitting WebSocket connections from any browser origin.

**Severity:** MEDIUM | **CWE:** CWE-942 | **CVSS 4.0:** N/A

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
WebSocketConfig registers the /run_live handler with setAllowedOrigins('*'), permitting WebSocket connections from any browser origin.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:38-39`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** From arbitrary origin, open WebSocket to ws://target:8000/run_live?app_name=x&session_id=y&user_id=z.

## Impact
Cross-origin WebSocket connections to the live agent endpoint, enabling browser-based abuse of bidirectional agent streams when the server is reachable.

## CWE and CVSS
- **CWE:** CWE-942
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Restrict allowed origins to the Dev UI origin. Align with CORS policy.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-008",
  "title": "WebSocket endpoint allows connections from any origin",
  "severity": "medium",
  "cwe": "CWE-942",
  "evidence": [
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:38-39"
  ]
}
```
