# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- Repository: https://github.com/forked-oss/adk-java
- Audited revision: ec93f50f10125f5a3728d372e16be4530f12553f (ec93f50f)
- Target freshness: fresh (HEAD matches `origin/main` at audit time)
- Run ID: bc-3f1852db-5e46-419c-a385-a63ce3bf1ac0

## 2. Scope and Assumptions
Headless audit of production-reachable code in ADK Java. `AdkWebServer` is the primary HTTP surface. Assumes dev server may be network-exposed. User checkout preserved on `cursor/headless-multi-repository-audit-e1de`.

## 3. Repository Inventory
- **Language:** Java 17
- **Build:** Maven multi-module (core, dev, a2a, maven_plugin, contrib)
- **Version:** 1.4.1-SNAPSHOT; Spring Boot 4.0.2
- **HTTP:** `dev` module `AdkWebServer` — REST + WebSocket
- **Session:** InMemory, Firestore (contrib)
- **Tools:** MCP stdio/HTTP, Docker code executor, skills (`LocalSkillSource`)
- **CLI:** `AdkWebServer.main()`, `mvn google-adk:web`
- **Tests:** JUnit throughout; no path traversal tests for `LocalSkillSource`

## 4. Functional and Security Architecture
Spring Boot dev server exposes agent execution, sessions, artifacts, debug traces. `Runner` pre-merges `stateDelta` into session before agent run. `InMemorySessionService` routes `app:`/`user:` prefixed keys to global stores. No Spring Security dependency.

## 5. Review Policy
No SECURITY.md. No `CallerStateGuard` in current main (referenced in prior audits as unmerged fix). CORS defaults to `origins: ["*"]`. Dev server intended for local development per module naming.

## 6. Threat Model
- **Assets:** agent runtime, session/user/app state, artifacts, host filesystem (skills), Docker execution environment
- **Attackers:** network clients on exposed dev server
- **Entry points:** `/run`, `/run_sse`, `/run_live` (WebSocket), sessions, artifacts, `/debug/trace/*`

## 7. Historical Security Evidence
- OAuth fixes for dev UI (`4a739476`, `89d5a9e8`) — UI auth, not API auth
- Prior audits document `LocalSkillSource` traversal and state injection
- No merged CallerStateGuard on main branch

## 8. Campaigns and Coverage
| Campaign | Status |
|----------|--------|
| HTTP/API authentication | complete |
| Cross-session state injection | complete |
| Skill path traversal (`LocalSkillSource`) | complete |
| Artifact IDOR | complete (consequence of missing auth) |
| Debug endpoint disclosure | complete |
| MCP/Docker code execution | partial (operator-config) |
| CodeQL/Semgrep | not run |
| Anti-anchoring review | complete |

## 9. Tools and Static Analysis
CodeQL/Semgrep not installed. Manual review and git history performed.

## 10. Confirmed Findings
- [High] FIND-JAVA-001: Path traversal in LocalSkillSource skill resource loading
- [High] FIND-JAVA-002: Cross-session state injection via unauthenticated dev web API
- [High] FIND-JAVA-003: Unauthenticated ADK dev web server exposes agent execution API

Counts: Critical=0, High=3, Medium=0, Low=0, Informational=0

## 11. Unresolved and Low-Priority Leads
- MCP stdio subprocess spawn via agent config
- `ContainerCodeExecutor` Docker arbitrary code execution
- `CompiledAgentLoader` dynamic class loading from `adk.agents.source-dir`
- SSRF via MCP HTTP/A2A remote agents (no egress filtering)
- Dependency advisories (not scanned)

## 12. Rejected and Duplicate Leads
- Spring Security absent: confirmed as finding not rejection
- OAuth dev UI fixes: do not protect API endpoints

## 13. Exploit-Chain Analysis
Missing auth (FIND-JAVA-003) + state injection (FIND-JAVA-002) enables cross-user agent manipulation. Path traversal (FIND-JAVA-001) enables filesystem read when skill tools are enabled. No PoC executed.

## 14. Overall Assessment
Three confirmed high-severity findings. Java is the only ADK SDK with confirmed filesystem path traversal in skill loading. Dev server must not be exposed to untrusted networks.

## 15. Coverage Limitations
No dependency scan, no dynamic PoC, no CodeQL. Firestore session backend reviewed at interface level only.

## 16. Runtime, Resource, and Cleanup Metadata
- Output: `/tmp/audit-20260729T020126Z-6de27f8a/`
- Worktree: detached at ec93f50f
- User checkout: unchanged
