# Unauthenticated Debug Telemetry Endpoints

## Summary
`DebugController` exposes `/debug/trace/{eventId}` and session traces with full span attributes without authentication.

## Affected Repository and Revision
forked-oss/adk-java @ `ec93f50f10125f5a3728d372e16be4530f12553f`

## Entry Point and Evidence Trace
- `DebugController.java:58-126`
- `ApiServerSpanExporter.java:33-39`

## Impact
LLM prompt and tool I/O disclosure.

## CWE and CVSS
CWE-200; CVSS 4.0 Medium 6.5

## Remediation
Disable or auth-gate debug endpoints outside dev mode.
