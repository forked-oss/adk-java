# Cross-session state injection via unauthenticated dev web API

## Summary
HTTP clients can inject `app:` and `user:` prefixed state keys via `stateDelta` in `/run`/`/run_sse` and initial `state` in session creation. `Runner` pre-merges all keys into session state; `InMemorySessionService` routes prefixed keys to global stores.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: ec93f50f10125f5a3728d372e16be4530f12553f

## Affected Feature
`ExecutionController`, `SessionController`, `Runner.appendNewMessageToSession`, `InMemorySessionService.appendEvent`

## Threat Scenario
POST `/run` with `stateDelta: {"app:config": "attacker_value"}` modifies application-wide state affecting all sessions.

## Root Cause
No CallerStateGuard or HTTP-boundary validation of state key prefixes. Runner unconditionally pre-merges stateDelta.

## Technical Details
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:88,164` — stateDelta passed to runner
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/runner/Runner.java:496-497` — pre-merge without guard
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/sessions/InMemorySessionService.java:246-269` — `app:`/`user:` routing to global stores
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/sessions/State.java:34-36` — prefix constants
- `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/controller/SessionController.java:178,241` — initial state from HTTP body

## Impact
Cross-session/cross-user agent state manipulation and integrity compromise.

## CWE and CVSS
- CWE-639
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:H/SA:N — 8.2 (High)

## Remediation
Implement CallerStateGuard at HTTP boundary; reject client `stateDelta` keys with reserved prefixes.

## References
- Evidence: `adk-java@ec93f50f:core/src/main/java/com/google/adk/runner/Runner.java:496`

## Structured Evidence Record
- Controlled channel: HTTP JSON stateDelta/state
- Controlled value: `app:*`, `user:*` keys
- Guards evaluated: `temp:` filter on persist only
