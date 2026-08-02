# Artifact API does not verify session ownership

## JAVA-011 — Artifact API does not verify session ownership

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-862: Missing Authorization |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` → **6.5** |

### Description

`ArtifactController` passes `appName`, `userId`, and `sessionId` directly to `InMemoryArtifactService` without confirming the session exists or belongs to the claimed user. Combined with JAVA-001, attackers can probe artifact keys across guessed IDs.

### Evidence

- `dev/src/main/java/com/google/adk/web/controller/ArtifactController.java:79-80` — `artifactService.loadArtifact(appName, userId, sessionId, ...)` with no session lookup
- `core/src/main/java/com/google/adk/artifacts/InMemoryArtifactService.java:63-80` — keyed only by supplied strings

### Trace

```
GET /apps/foo/users/victim/sessions/guessed-id/artifacts/secret.dat
  → ArtifactController.loadArtifact()
  → InMemoryArtifactService (no session validation)
```

### Remediation

Reuse `SessionController.findSessionOrThrow()` before artifact access; enforce auth.
