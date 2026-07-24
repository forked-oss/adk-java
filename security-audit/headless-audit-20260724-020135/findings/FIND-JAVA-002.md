# Unauthenticated HTTP and WebSocket API Surface

## Summary
Spring dev web server has no Spring Security; all REST and WebSocket endpoints are unauthenticated with permissive CORS (`*`).

## Affected Repository and Revision
forked-oss/adk-java @ `ec93f50f10125f5a3728d372e16be4530f12553f`

## Entry Point and Evidence Trace
- `ExecutionController.java:65,105` — `/run`, `/run_sse`
- `WebSocketConfig.java:38-39` — `/run_live` with `setAllowedOrigins("*")`
- `AdkWebCorsProperties.java:35-43` — default origins `*`

## Impact
Full agent API access when network-exposed.

## CWE and CVSS
CWE-306; CVSS 4.0 High 8.7

## Remediation
Add Spring Security; restrict CORS/WebSocket origins to localhost.
