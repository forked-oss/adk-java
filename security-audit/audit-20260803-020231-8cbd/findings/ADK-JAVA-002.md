# Insecure direct object reference: userId path parameter is not bound to caller identity

## Summary
Session, artifact, and execution endpoints accept userId as a URL path variable or JSON field without verifying it matches an authenticated principal. Combined with the absence of authentication (ADK-JAVA-001), any caller can specify any userId to access or mutate another user's sessions and artifacts.

**Severity:** HIGH | **CWE:** CWE-639 | **CVSS 4.0:** N/A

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
Session, artifact, and execution endpoints accept userId as a URL path variable or JSON field without verifying it matches an authenticated principal. Combined with the absence of authentication (ADK-JAVA-001), any caller can specify any userId to access or mutate another user's sessions and artifacts.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:115-119`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ArtifactController.java:63-69`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/dto/AgentRunRequest.java:33-34`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:84-85`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** POST /apps/myapp/users/victim-user-id/sessions with arbitrary body creates a session under victim's namespace. GET /apps/myapp/users/victim-user-id/sessions/{sessionId} returns victim session if sessionId is known.

## Impact
Cross-user session enumeration, read, write, and delete. Attacker can invoke agents in victim sessions by supplying victim userId and known/guessed sessionId.

## CWE and CVSS
- **CWE:** CWE-639
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Bind userId to authenticated identity server-side; reject requests where path userId does not match the authenticated subject.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-002",
  "title": "Insecure direct object reference: userId path parameter is not bound to caller identity",
  "severity": "high",
  "cwe": "CWE-639",
  "evidence": [
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:115-119",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ArtifactController.java:63-69",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/dto/AgentRunRequest.java:33-34",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:84-85"
  ]
}
```
