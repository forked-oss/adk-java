# Spring Security not configured; no defense-in-depth filters

## JAVA-010 — Spring Security not configured; no defense-in-depth filters

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-306: Missing Authentication for Critical Function |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N` → **8.7** |

### Description

Architectural absence of Spring Security: no `SecurityFilterChain`, no method security, no CSRF protection for state-changing endpoints, no security headers. This is the configuration root cause underlying JAVA-001.

### Evidence

- `dev/pom.xml` — no `spring-boot-starter-security` dependency (grep confirmed)
- `dev/src/main/java/com/google/adk/web/AdkWebServer.java` — no security `@Bean` methods
- Grep `@EnableWebSecurity`, `SecurityConfig` → 0 results

### Remediation

Add Spring Security starter; configure `SecurityFilterChain`; disable CSRF only for intentional stateless APIs with token auth.
