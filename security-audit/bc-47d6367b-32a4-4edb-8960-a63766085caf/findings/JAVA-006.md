# Unauthenticated debug endpoints leak OpenTelemetry trace attributes

## JAVA-006 — Unauthenticated debug endpoints leak OpenTelemetry trace attributes

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N` → **6.9** |

### Description

`DebugController` exposes span names, attributes, and trace IDs for arbitrary `eventId` or `sessionId` without authentication. Attributes may contain prompts, tool arguments, or PII captured by `ApiServerSpanExporter`.

### Evidence

- `dev/src/main/java/com/google/adk/web/controller/DebugController.java:58-68` — `GET /debug/trace/{eventId}`
- `dev/src/main/java/com/google/adk/web/controller/DebugController.java:77-126` — `GET /debug/trace/session/{sessionId}` returns all matching spans + attributes

### Trace

```
GET /debug/trace/session/{guessed_uuid}
  → ApiServerSpanExporter.getSessionToTraceIdsMap()
  → Full span attribute map returned in JSON
```

### Remediation

Disable debug routes in non-dev profiles; require admin auth; redact sensitive attributes.
