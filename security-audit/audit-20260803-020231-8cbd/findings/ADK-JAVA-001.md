# ADK Web Server exposes all REST and WebSocket APIs without authentication

## Summary
The ADK development web server (google-adk-dev) has no authentication or authorization layer. The dev module depends only on spring-boot-starter-web and spring-boot-starter-websocket; spring-boot-starter-security is absent. All REST controllers are plain @RestController classes with no security annotations or filters. The LiveWebSocketHandler accepts connections based solely on query parameters (app_name, user_id, session_id) with no credential check.

**Severity:** CRITICAL | **CWE:** CWE-306 | **CVSS 4.0:** N/A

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
The ADK development web server (google-adk-dev) has no authentication or authorization layer. The dev module depends only on spring-boot-starter-web and spring-boot-starter-websocket; spring-boot-starter-security is absent. All REST controllers are plain @RestController classes with no security annotations or filters. The LiveWebSocketHandler accepts connections based solely on query parameters (app_name, user_id, session_id) with no credential check.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/pom.xml:53-60`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:47-48`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:45-46`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ArtifactController.java:40-41`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:39-40`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java:84-98`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** Start server with mvn google-adk:web -Dhost=0.0.0.0. From another host: curl http://<target>:8000/list-apps and curl -X POST http://<target>:8000/run with JSON body containing appName, userId, sessionId, newMessage — no Authorization header required.

## Impact
Any network client that can reach the server can list agents, create/read/delete sessions for arbitrary userIds, execute agents via POST /run and /run_sse, access artifacts, and establish live WebSocket sessions. When the server is bound beyond localhost (supported via WebMojo -Dhost=0.0.0.0), this grants full unauthenticated control over agent execution and session data.

## CWE and CVSS
- **CWE:** CWE-306
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Add Spring Security (or equivalent) with mandatory authentication for all API and WebSocket endpoints. Default-bind to localhost only and document that production use requires an auth gateway. Consider failing startup if host is 0.0.0.0 without explicit --allow-unauthenticated flag.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-001",
  "title": "ADK Web Server exposes all REST and WebSocket APIs without authentication",
  "severity": "critical",
  "cwe": "CWE-306",
  "evidence": [
    "adk-java@ec93f50f:dev/pom.xml:53-60",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:47-48",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:45-46",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ArtifactController.java:40-41",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:39-40",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java:84-98"
  ]
}
```
