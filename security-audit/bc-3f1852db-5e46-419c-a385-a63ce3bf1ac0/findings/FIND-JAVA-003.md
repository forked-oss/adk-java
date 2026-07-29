# Unauthenticated ADK dev web server exposes agent execution API

## Summary
`AdkWebServer` Spring Boot application exposes `/run`, `/run_sse`, `/run_live`, sessions, artifacts, and debug endpoints without authentication. No Spring Security dependency or auth filters present.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: ec93f50f10125f5a3728d372e16be4530f12553f

## Affected Feature
`AdkWebServer`, REST controllers, WebSocket live handler

## Threat Scenario
Dev server started via `AdkWebServer.main()` or `mvn google-adk:web` on reachable interface; attacker executes agents and accesses any user's sessions by supplying `userId` in URL.

## Root Cause
No authentication middleware; `userId` is client-supplied path parameter.

## Technical Details
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65-88` — unauthenticated `/run`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/DebugController.java:58-78` — unauthenticated trace endpoints
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ArtifactController.java:79` — artifacts without session ownership check
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:39` — `setAllowedOrigins("*")`
- No `@PreAuthorize`, Spring Security, or auth filters in codebase

## Impact
Unauthorized agent execution, session/artifact IDOR, debug telemetry disclosure.

## CWE and CVSS
- CWE-306
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N — 8.7 (High)

## Remediation
Add authentication; never expose dev server to untrusted networks; gate debug endpoints.

## References
- Evidence: `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65`

## Structured Evidence Record
- Entry point: all HTTP/WS routes on AdkWebServer
- Guards evaluated: none
