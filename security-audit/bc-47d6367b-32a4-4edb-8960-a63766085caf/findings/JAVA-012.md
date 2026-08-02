# Default CORS policy allows all origins

## JAVA-012 — Default CORS policy allows all origins

| Field | Value |
|-------|-------|
| **Severity** | Low |
| **CWE** | CWE-942: Permissive Cross-domain Policy with Untrusted Domains |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:R/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N` → **4.8** |

### Description

`AdkWebCorsProperties` defaults `origins` to `List.of("*")`, permitting any browser origin to invoke REST APIs cross-origin (pairs with JAVA-001).

### Evidence

- `dev/src/main/java/com/google/adk/web/config/AdkWebCorsProperties.java:37` — `origins = ... List.of("*")`
- `dev/src/main/java/com/google/adk/web/config/AdkWebCorsConfig.java:49` — applied to `/**`

### Remediation

Default to localhost origins; require explicit configuration for remote access.
