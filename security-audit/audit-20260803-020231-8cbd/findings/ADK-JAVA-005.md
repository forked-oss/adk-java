# ReplayPlugin reads recordings from attacker-controlled filesystem path in session state

## Summary
ReplayPlugin reads replay configuration from session state key _adk_replay_config. The dir field is used directly in Paths.get(caseDir, RECORDINGS_FILENAME) (line 211) without path validation or confinement. When replay mode is enabled and ReplayPlugin is registered, attacker-supplied session state (via ADK-JAVA-004) controls which directory is read.

**Severity:** HIGH | **CWE:** CWE-22 | **CVSS 4.0:** N/A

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
ReplayPlugin reads replay configuration from session state key _adk_replay_config. The dir field is used directly in Paths.get(caseDir, RECORDINGS_FILENAME) (line 211) without path validation or confinement. When replay mode is enabled and ReplayPlugin is registered, attacker-supplied session state (via ADK-JAVA-004) controls which directory is read.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java:48-49`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java:172-177`
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java:203-218`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** With ReplayPlugin enabled: create session with state _adk_replay_config.dir=/etc, then trigger agent run. ReplayPlugin attempts Paths.get('/etc', 'generated-recordings.yaml').

## Impact
Arbitrary file read from paths accessible to the server process when ReplayPlugin is active. Attacker can point dir at sensitive directories to load generated-recordings.yaml or trigger error messages revealing path existence.

## CWE and CVSS
- **CWE:** CWE-22
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
Validate dir against an allowlist of permitted replay directories. Resolve to canonical path and verify it is under a configured replay root. Do not accept _adk_replay_config from unauthenticated clients.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-005",
  "title": "ReplayPlugin reads recordings from attacker-controlled filesystem path in session state",
  "severity": "high",
  "cwe": "CWE-22",
  "evidence": [
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java:48-49",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java:172-177",
    "adk-java@ec93f50f:dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java:203-218"
  ]
}
```
