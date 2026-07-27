# Cross-Session State Injection via HTTP stateDelta and Session State

## Summary

`ExecutionController` passes client-supplied `stateDelta` directly to `runner.runAsync`, and `SessionController` accepts arbitrary initial session state. Keys prefixed `app:` and `user:` are intended for cross-session scope but are not rejected from HTTP callers on audited HEAD.

## Affected Repository and Revision

- Repository: forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature

Session state management (`ExecutionController`, `SessionController`)

## Threat Scenario

Attacker POSTs to `/run` with `stateDelta` containing `user:malicious_key` or creates sessions with `app:` scoped state, polluting persistent state for other sessions/users.

## Root Cause

`CallerStateGuard` from commit `30d81c5` is absent from audited revision. `grep CallerStateGuard` returns no matches.

Evidence: `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:82-88`, `SessionController.java:178`, `core/.../sessions/State.java:34-36`

## Impact

Cross-session/cross-user state pollution affecting agent behavior and data isolation.

## CWE and CVSS

- **CWE:** CWE-639
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:N/SI:N/SA:N` — **7.1 (High)**

## Remediation

Cherry-pick/merge `CallerStateGuard`; reject `app:`/`user:` keys from HTTP API callers.

## Structured Evidence Record

```json
{"id": "FIND-JAVA-002", "truth": "confirmed", "controlled_value": "stateDelta and session state keys", "evidence": ["adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:88"]}
```
