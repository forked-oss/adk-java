# Cross-session state injection via unauthenticated dev web API

## Summary
The dev web server accepts client-supplied `stateDelta` on `POST /run` and initial session `state` on session creation. Keys prefixed with `app:` or `user:` are interpreted by `InMemorySessionService` as application-wide or user-wide state, affecting all sessions for that app or user—not only the caller's session.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: ec93f50f10125f5a3728d372e16be4530f12553f

## Affected Feature
Dev web server session and execution APIs (`ExecutionController`, `SessionController`).

## Threat Scenario
Attacker A creates or uses any session for user U and sends `stateDelta: {"app:policy": "bypass"}` or `{"user:credentials": ...}`. All subsequent sessions for the application or user inherit the poisoned cross-session state, affecting other users and sessions.

## Root Cause
HTTP layer forwards caller-controlled maps directly to `Runner.runAsync` / session creation without rejecting privileged `app:`/`user:` keys. Session service intentionally routes those prefixes to shared stores.

## Technical Details
- `ExecutionController.java:82-88` passes `request.stateDelta` to runner.
- `SessionController.java:178-198` passes request body state to `createSession`.
- `InMemorySessionService.java:246-268` applies `app:` and `user:` keys to cross-session maps.

## Entry Point and Evidence Trace
Evidence: `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:88`, `adk-java@ec93f50:core/src/main/java/com/google/adk/sessions/InMemorySessionService.java:246`

## Failed or Missing Protection
`CallerStateGuard` exists on branch `origin/test_928551854` (commit 30d81c5) but is **not merged** on audited HEAD.

## Impact
Cross-user / cross-session state tampering; instruction injection via templated state; potential credential or policy manipulation in agent behavior.

## CWE and CVSS
- CWE-284: Improper Access Control
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N (8.2 High)

## Remediation
Merge and extend `CallerStateGuard` to reject `app:`/`user:` keys from external HTTP requests; document that only agent-internal events may set cross-session state.

## Limitations
Requires reachable dev web server (see FIND-JAVA-003).
