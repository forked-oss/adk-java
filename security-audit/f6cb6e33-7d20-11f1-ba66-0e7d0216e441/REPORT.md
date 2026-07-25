# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-java |
| Audited revision | `ec93f50f10125f5a3728d372e16be4530f12553f` |
| Default branch | `main` |
| Target freshness | **fresh** |
| Audit run ID | `f6cb6e33-7d20-11f1-ba66-0e7d0216e441` |

## 2. Scope and Assumptions

Audited isolated worktree at `origin/main`. Scope includes `core`, `dev`, `maven_plugin`, and `contrib` modules. Production-reachable surfaces focus on `AdkWebServer` and published `google-adk` library APIs.

**Assumptions:** Dev server may be bound to localhost by default but supports `0.0.0.0`. Findings apply when server is network-exposed.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Java 17 |
| Build | Maven multi-module, 19 POMs |
| Modules | core, dev, maven_plugin, a2a, contrib/* |
| HTTP surfaces | Spring `@RestController` in dev module, WebSocket `/run_live` |
| Auth | Outbound OAuth/API key; **no spring-security** |
| Tests | JUnit throughout |

## 4. Functional and Security Architecture

ADK Java provides agent orchestration via Spring Boot dev server. Session scoping validates `appName`/`userId` match but `userId` is client-supplied without authentication. Skill loading uses `LocalSkillSource` with prefix-only path validation.

## 5. Review Policy

| Source | Finding |
|--------|---------|
| `SECURITY.md` | **Not present** |
| `WebMojo.java:151` | Default host `localhost` |
| Prior audit | Documents FIND-JAVA-001 through 003 |

## 6. Threat Model

| Element | Description |
|---------|-------------|
| Protected assets | Sessions, artifacts, skill files, LLM telemetry |
| Entry points | `/run`, `/run_sse`, session/artifact CRUD, `/debug/*`, WebSocket |
| Attacker | Unauthenticated network client |

## 7. Historical Security Evidence

| Pattern | Evidence |
|---------|----------|
| CORS configuration | Commits `2863e1c`, `4d4fe25` |
| OAuth dev UI fixes | `4a73947`, `89d5a9e` |
| Prior audits | `3f3032b`, `9b9d3c0` |
| No skill traversal fix | No commits addressing `LocalSkillSource` path containment |

## 8. Campaigns and Coverage

| Campaign | Status |
|----------|--------|
| Skill path traversal | complete — **vulnerable** |
| HTTP API auth | complete — **missing** |
| Debug telemetry | complete — **exposed** |
| CORS/WebSocket origins | complete — permissive defaults |
| MCP stdio spawn | complete — config-time trust boundary |
| CodeQL/Semgrep | not-run |

## 9. Tools and Static Analysis

Manual review and git history only. CodeQL/Semgrep unavailable.

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| FIND-JAVA-001 | High | Skill resource path traversal enables arbitrary file read |
| FIND-JAVA-002 | High | Unauthenticated HTTP and WebSocket API |
| FIND-JAVA-003 | Medium | Unauthenticated debug telemetry disclosure |

## 11. Unresolved and Low-Priority Leads

| ID | Claim |
|----|-------|
| LEAD-JAVA-001 | MCP stdio command spawn from YAML config |
| LEAD-JAVA-002 | Container code executor Docker socket exposure |
| LEAD-JAVA-003 | Permissive default CORS `origins=*` |

## 12. Rejected Leads

| Lead | Reason |
|------|--------|
| Java native deserialization | No `ObjectInputStream` in src/main |
| Artifact path traversal | Default in-memory artifact service |

## 13. Exploit-Chain Analysis

FIND-JAVA-002 enables FIND-JAVA-001: `POST /run` → agent invokes `load_skill_resource` → path traversal → file content in response.

## 14. Overall Assessment

**2 High, 1 Medium confirmed.** Java ADK lacks the path containment present in Go/JS/Python skill loaders. Combined with missing API auth, network-exposed dev servers are critically vulnerable.

## 15. Coverage Limitations

- Dependency CVE reachability not assessed
- A2A Quarkus sample not exhaustively reviewed
- No dynamic exploit testing

## 16. Runtime Metadata

Worktree: `/tmp/audit-output/f6cb6e33-7d20-11f1-ba66-0e7d0216e441/repos/adk-java/worktree`
