# Unauthenticated Dev Web Server Exposes Agent Execution and Session Management

## Summary

The Spring Boot dev web server (`AdkWebServer`) exposes agent execution, session CRUD, artifact management, debug traces, and WebSocket live audio without any authentication or authorization layer.

## Affected Repository and Revision

- Repository: forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature

Dev web server (`dev/src/main/java/com/google/adk/web/`)

## Threat Scenario

Any client reaching the HTTP/WebSocket port executes agents via `POST /run`, manipulates sessions, reads artifacts, and accesses debug telemetry.

## Root Cause

No Spring Security dependency; controllers accept `userId` from path without identity binding.

Evidence: `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65-97`, `SessionController.java:115-273`, `WebSocketConfig.java:39`

## Impact

Full agent execution and data access for unauthenticated network clients.

## CWE and CVSS

- **CWE:** CWE-306
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N` — **8.7 (High)** — **Critical** audit priority due to complete control plane exposure.

## Remediation

Add Spring Security; default bind localhost; document dev-only usage; never expose without auth.

## Structured Evidence Record

```json
{"id": "FIND-JAVA-001", "truth": "confirmed", "severity": "critical", "evidence": ["adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65-97"]}
```
