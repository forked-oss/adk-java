# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-java |
| Audited revision | `ec93f50f10125f5a3728d372e16be4530f12553f` |
| Target freshness | **fresh** |
| Audit run | `f6cb6e33-7d20-11f1-ba66-0e7d0216e441` |
| Audit date | 2026-07-26 |

## 2. Scope and Assumptions

**In scope:** `core` and `dev` modules, Spring Boot dev server, skill loading, session/artifact controllers, debug telemetry, A2A sample.

**Assumptions:** Dev server may be bound beyond localhost in some deployments; findings apply when network-reachable.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Java 17+ (~498 files), YAML configs, bundled JS |
| Build | Maven multi-module (`./mvnw`), version `1.4.1-SNAPSHOT` |
| Modules | `core`, `dev`, `maven_plugin`, `a2a`, `contrib/*`, `tutorials/*` |
| HTTP server | Spring Boot 4.0.2 (`dev/`) — no `spring-security` dependency |
| Entry points | `AdkWebServer.java`, `mvn google-adk:web`, A2A sample (port 9090) |
| HTTP routes | `/run`, `/run_sse`, `/run_live` (WS), sessions, artifacts, `/debug/trace/*`, evaluations |

## 4. Functional and Security Architecture

The dev web server exposes a full agent API without authentication. `userId` and `sessionId` are client-supplied URL parameters with no caller identity binding. CORS defaults to wildcard origins (`AdkWebCorsProperties.java:37`). Skill resources are loaded via `LocalSkillSource` which resolves paths without base-directory containment.

## 5. Review Policy

| Item | Status |
|------|--------|
| `SECURITY.md` | Not present |
| Dev server intent | `dev/README.md` — local development server |
| Historical fix `30d81c5` (`CallerStateGuard`) | **Not present in audited revision** |

## 6. Threat Model

**Attacker:** Unauthenticated network client on dev server port.

**Assets:** Host filesystem (via skill traversal), session state, LLM prompts/tool I/O, agent execution.

**Entry points:** All REST and WebSocket endpoints on dev server.

## 7. Historical Security Evidence

| Commit | Change | Current status |
|--------|--------|----------------|
| `30d81c5` | `CallerStateGuard` for cross-session state | **Absent from HEAD** |
| `89d5a9e`, `4a73947` | OAuth fix for dev UI frontend | Present (frontend only) |
| `5ab8b14` | `serviceAccountJson` for cloud toolset | Present |

## 8. Campaigns and Coverage

| Campaign | Status |
|----------|--------|
| HTTP auth enumeration | complete |
| Skill path traversal | complete — **vulnerable** |
| Debug telemetry disclosure | complete |
| Cross-session state injection | complete — missing `CallerStateGuard` |
| Deserialization (Java) | complete — no `ObjectInputStream` |
| Command injection | complete — no `Runtime.exec` in handlers |
| CodeQL/Semgrep | not-run |

## 9. Tools and Static Analysis

Manual source review and git history mining only. Semgrep/CodeQL unavailable.

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| FIND-JAVA-001 | High | Skill path traversal — arbitrary file read |
| FIND-JAVA-002 | High | Unauthenticated HTTP/WebSocket API |
| FIND-JAVA-003 | Medium | Unauthenticated debug telemetry endpoints |
| FIND-JAVA-004 | Medium | Cross-session state injection (missing CallerStateGuard) |

## 11. Unresolved and Low-Priority Leads

| Lead | Status |
|------|--------|
| MCP stdio command injection | Low — config-dependent |
| ContainerCodeExecutor | Low — opt-in Docker sandbox |
| A2A sample server (9090) | Low — sample only |

## 12. Rejected Leads

| Lead | Verdict |
|------|---------|
| Artifact path traversal | Rejected — in-memory artifact service default |
| Java deserialization RCE | Rejected — no `ObjectInputStream` |
| `Runtime.exec` in handlers | Rejected |

## 13. Exploit Chain Analysis

**Confirmed chain:** FIND-JAVA-002 + FIND-JAVA-001 → `POST /run` (no auth) → agent invokes `load_skill_resource` with `references/../../../etc/passwd` → `LocalSkillSource` reads arbitrary host file → content returned in tool response.

## 14. Overall Assessment

**4 confirmed findings (2 High, 2 Medium).** The dev server is fully open by design for local development. Skill path traversal is a concrete filesystem read vulnerability diverging from sibling ADK implementations (Go/Python/JS use path containment). A security fix for cross-session state injection exists in branch history (`30d81c5`) but has not landed on the audited revision.

## 15. Coverage Limitations

- Semgrep/CodeQL not run
- `contrib/` samples and tutorials reviewed at lower depth
- Spring Security integration patterns not tested
- `./mvnw test` not executed (time budget)

## 16. Runtime, Resource, and Cleanup Metadata

Worktree at `/opt/cursor/artifacts/security-audit/f6cb6e33-7d20-11f1-ba66-0e7d0216e441/worktrees/adk-java`. User checkout preserved.
