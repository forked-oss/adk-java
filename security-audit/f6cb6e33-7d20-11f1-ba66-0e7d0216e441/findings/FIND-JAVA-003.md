# Unauthenticated Debug Telemetry Disclosure

## Summary

`GET /debug/trace/{eventId}` and `GET /debug/trace/session/{sessionId}` return span attributes including LLM prompts and tool I/O without authentication.

## Affected Repository and Revision

- Repository: forked-oss/adk-java @ `ec93f50`

## Entry Point and Evidence Trace

1. `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/DebugController.java:58`
2. `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/DebugController.java:77`

## CWE and CVSS

- CWE-200 — **Medium (6.5)**

## Remediation

Auth-gate or disable debug endpoints outside explicit dev mode.
