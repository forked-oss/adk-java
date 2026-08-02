# Unauthenticated REST API exposes full agent dev surface

## JAVA-001 — Unauthenticated REST API exposes full agent dev surface

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-306: Missing Authentication for Critical Function |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N` → **8.7** |

### Description

The ADK dev server exposes agent execution, session management, artifact I/O, and agent enumeration over HTTP with no authentication or authorization layer. Spring Security is not on the classpath.

### Evidence

- `dev/pom.xml:53-60` — only `spring-boot-starter-web` / `websocket`; no `spring-boot-starter-security`
- `dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65-88` — `POST /run` accepts arbitrary body, no auth filter
- `dev/src/main/java/com/google/adk/web/controller/SessionController.java:115-119` — session read by path params only
- `dev/src/main/java/com/google/adk/web/AdkWebServer.java:45-47` — `@SpringBootApplication` with no security configuration beans

### Trace

```
Attacker → POST /run (no credentials)
        → ExecutionController.agentRun()
        → Runner.runAsync(userId, sessionId, ..., stateDelta)
        → Agent execution + session mutation
```

### Remediation

Add Spring Security (or reverse-proxy auth); bind dev server to localhost by default; document that the server is not production-safe.
