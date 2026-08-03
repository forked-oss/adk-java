# CORS defaults allow any origin on all paths

## Summary
AdkWebCorsProperties compact constructor defaults origins to List.of('*') and headers to List.of('*') when not configured (lines 37, 42). CorsConfiguration is registered for mapping /** (default). allowCredentials defaults to false, but wildcard origins still permit cross-origin API invocation from malicious web pages.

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
AdkWebCorsProperties compact constructor defaults origins to List.of('*') and headers to List.of('*') when not configured (lines 37, 42). CorsConfiguration is registered for mapping /** (default). allowCredentials defaults to false, but wildcard origins still permit cross-origin API invocation from malicious web pages.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/config/AdkWebCorsProperties.java:35-42`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/config/AdkWebCorsConfig.java:49-56`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** Host evil.com page that fetch()s http://127.0.0.1:8000/list-apps or POST /run. CORS preflight succeeds with Access-Control-Allow-Origin: *.

## Impact
Malicious websites can make cross-origin requests to a locally running or network-exposed ADK server, enabling browser-based attacks against developers running the dev server (CSRF-like agent invocation, session manipulation).

## CWE and CVSS
- **CWE:** CWE-942
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Default origins to http://localhost:8000 (or Dev UI origin only). Require explicit configuration for broader origins. Document CORS security implications.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-007",
  "title": "CORS defaults allow any origin on all paths",
  "severity": "medium",
  "cwe": "CWE-942",
  "evidence": [
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/config/AdkWebCorsProperties.java:35-42",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/config/AdkWebCorsConfig.java:49-56"
  ]
}
```
