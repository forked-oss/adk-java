# CallerStateGuard absent: external callers may write privileged state keys

## JAVA-004 — CallerStateGuard absent: external callers may write privileged state keys

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-732: Incorrect Permission Assignment for Critical Resource |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:H/SI:H/SA:N` → **8.2** |

### Description

No `CallerStateGuard` (or equivalent) exists in the Java ADK or sibling language repositories. There is no enforcement layer distinguishing **internal** agent/tool state writes from **external** HTTP caller state writes. Combined with JAVA-001 and JAVA-002, any network client can inject keys intended for agent-internal or scoped state.

### Evidence

- Repository-wide grep: `CallerStateGuard` → **0 matches** (Java, Python, Go, JS)
- `dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:88` — client `stateDelta` passed directly
- `core/src/main/java/com/google/adk/sessions/BaseSessionService.java:236-245` — only `temp:` prefix skipped on merge
- `core/src/main/java/com/google/adk/tools/AgentTool.java:229-237` — `updateState()` applies all keys without prefix policy

### Trace

```
External HTTP caller (untrusted)
  → stateDelta keys { "app:policy": "bypass", "user:role": "admin" }
  → No CallerStateGuard.filter(caller=HTTP, delta)
  → InMemorySessionService global state mutation
```

### Remediation

Introduce `CallerStateGuard` (or equivalent) that strips/forbids privileged prefixes for external invocation sources; allow only session-scoped keys from HTTP.
