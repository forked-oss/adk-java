# Permissive CORS and WebSocket allowedOrigins

## Summary

Default CORS configuration allows all origins (`*`) and all headers; WebSocket handler sets `setAllowedOrigins("*")`, enabling cross-origin API and WebSocket access from malicious websites.

## Affected Repository and Revision

- Repository: forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Evidence

- `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/config/AdkWebCorsProperties.java:37,42`
- `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:39`

## Impact

Amplifies FIND-JAVA-001 when server is reachable; browser-based cross-origin attacks.

## CWE and CVSS

- **CWE:** CWE-942 (Permissive Cross-domain Policy)
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` — **4.8 (Medium)**

## Remediation

Restrict origins to explicit dev UI URL; avoid `*` in any network-exposed deployment.

## Structured Evidence Record

```json
{"id": "FIND-JAVA-005", "truth": "confirmed", "evidence": ["adk-java@ec93f50:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:39"]}
```
