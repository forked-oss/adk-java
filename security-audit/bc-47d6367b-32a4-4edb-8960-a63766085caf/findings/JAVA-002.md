# Client-controlled `stateDelta` poisons app-wide and user-wide session state

## JAVA-002 — Client-controlled `stateDelta` poisons app-wide and user-wide session state

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-639: Authorization Bypass Through User-Controlled Key |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:H/VA:N/SC:H/SI:H/SA:N` → **8.3** |

### Description

`POST /run` and `POST /run_sse` accept an optional `stateDelta` map that is merged into session state without key filtering. Keys prefixed `app:` and `user:` are routed to global application and per-user state stores, affecting all sessions for that app/user.

### Evidence

- `dev/src/main/java/com/google/adk/web/dto/AgentRunRequest.java:50-52` — `stateDelta` deserialized from JSON
- `dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:88,164` — passed to `runner.runAsync(..., request.stateDelta)`
- `core/src/main/java/com/google/adk/runner/Runner.java:494-498` — pre-merges delta: `stateDelta.forEach((key, value) -> session.state().put(key, value))`
- `core/src/main/java/com/google/adk/runner/Runner.java:360-363` — delta attached to user event `EventActions.stateDelta`
- `core/src/main/java/com/google/adk/sessions/InMemorySessionService.java:246-269` — `app:` / `user:` keys update global `appState` / `userState` maps
- `core/src/main/java/com/google/adk/sessions/State.java:34-35` — prefix constants `app:`, `user:`

### Trace

```
POST /run { "stateDelta": { "app:malicious_flag": true }, "sessionId": "...", "userId": "u1" }
  → ExecutionController.agentRun()
  → Runner.appendNewMessageToSession() / runAsyncImpl pre-merge
  → InMemorySessionService.appendEvent()
  → appState[appName]["malicious_flag"] = true
  → mergeWithGlobalState() injects into ALL sessions for app
```

### Remediation

Strip or reject `app:`, `user:`, and `temp:` keys from externally supplied `stateDelta`; implement caller-scoped state writes (see JAVA-004).
