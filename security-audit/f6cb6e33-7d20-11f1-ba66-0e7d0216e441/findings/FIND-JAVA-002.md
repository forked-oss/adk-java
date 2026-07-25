# Unauthenticated HTTP and WebSocket API

## Summary

All REST endpoints and WebSocket `/run_live` lack authentication. No `spring-security` dependency exists.

## Affected Repository and Revision

- Repository: forked-oss/adk-java @ `ec93f50`

## Entry Point and Evidence Trace

1. `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65` — `POST /run`
2. `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/SessionController.java:115` — session CRUD
3. `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:39` — `setAllowedOrigins("*")`

## Impact

Agent execution, session/artifact IDOR, cross-origin WebSocket access.

## CWE and CVSS

- CWE-306 — **High (8.7)**

## Remediation

Add Spring Security with API token or OIDC; restrict WebSocket origins.
