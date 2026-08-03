# Unauthenticated session state injection via REST API

## Summary
SessionController.createSession and createSessionWithId accept an optional SessionRequest body whose state map is passed directly to sessionService.createSession without validation (lines 178, 241). ExecutionController passes request.stateDelta from AgentRunRequest directly to runner.runAsync (lines 88, 164). No allowlist or sanitization of state keys/values is performed.

**Severity:** HIGH | **CWE:** CWE-20 | **CVSS 4.0:** N/A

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
SessionController.createSession and createSessionWithId accept an optional SessionRequest body whose state map is passed directly to sessionService.createSession without validation (lines 178, 241). ExecutionController passes request.stateDelta from AgentRunRequest directly to runner.runAsync (lines 88, 164). No allowlist or sanitization of state keys/values is performed.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:178-198`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:241-244`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/dto/AgentRunRequest.java:45-52`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:83-88`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** POST /apps/app/users/u1/sessions with body {"state": {"_adk_replay_config": {"dir": "/sensitive/path", "user_message_index": 0}}}. Or POST /run with stateDelta containing arbitrary keys.

## Impact
Remote attacker can inject arbitrary session state keys affecting agent behavior. When ReplayPlugin is enabled, injecting _adk_replay_config with attacker-controlled dir path enables arbitrary filesystem reads (see ADK-JAVA-005). State injection can also alter agent configuration, tool behavior, and replay mode at runtime.

## CWE and CVSS
- **CWE:** CWE-20
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Restrict writable state keys to an explicit allowlist. Block internal keys (prefix _adk_) from client-supplied state. Require authentication before accepting state mutations.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-004",
  "title": "Unauthenticated session state injection via REST API",
  "severity": "high",
  "cwe": "CWE-20",
  "evidence": [
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:178-198",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:241-244",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/dto/AgentRunRequest.java:45-52",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:83-88"
  ]
}
```
