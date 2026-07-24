# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-java
- **Audited revision:** `ec93f50f10125f5a3728d372e16be4530f12553f`
- **Branch:** `origin/main`
- **Freshness:** fresh (fetched 2026-07-24T02:01Z)

## 2. Scope and Assumptions
- **Scope:** Core library, dev web server, MCP tools, skill loading, A2A samples.
- **Assumptions:** Dev server may be exposed beyond localhost despite local-dev intent.

## 3. Repository Inventory
| Category | Details |
|----------|---------|
| Languages | Java 17+ |
| Build | Maven (`pom.xml`, `./mvnw`) |
| HTTP | Spring Boot dev server (`dev/`) |
| WebSocket | `/run_live` |
| Tools | MCP stdio, skill tools |
| CI | `.github/workflows/` |

## 4. Functional and Security Architecture
Spring Boot dev server exposes REST and WebSocket endpoints for agent execution, sessions, artifacts, and debug telemetry. No Spring Security dependency. Skills loaded via `LocalSkillSource` with prefix-only path validation in tool layer.

## 5. Review Policy
- Dev server intended for local development.
- No webhook handlers in codebase.
- MCP stdio spawns processes from agent YAML config (deploy-time).

## 6. Threat Model
| Element | Description |
|---------|-------------|
| Assets | JVM filesystem, LLM credentials, session data |
| Attackers | Unauthenticated HTTP clients |
| Entry points | REST `/run`, WebSocket `/run_live`, A2A sample (port 9090) |
| Dangerous ops | Skill file read, MCP process spawn |

## 7. Historical Security Evidence
No security-fix commits identified for skill path traversal in Java; sibling repos (Go/JS/Python) have stronger path containment.

## 8. Campaigns and Coverage
| Campaign | Status |
|----------|--------|
| HTTP/WebSocket auth | complete |
| Skill path traversal | complete — **vulnerable** |
| Command execution | complete — no direct sinks; MCP indirect |
| Debug telemetry | complete |
| Deserialization | complete — Jackson only, no ObjectInputStream |
| Anti-anchoring review | complete |

## 9. Tools and Static Analysis
Semgrep/CodeQL not installed. Manual review complete.

## 10. Confirmed Findings
| ID | Severity | Title |
|----|----------|-------|
| FIND-JAVA-001 | High | Path traversal in LocalSkillSource skill resource loading |
| FIND-JAVA-002 | High | Unauthenticated HTTP and WebSocket API surface |
| FIND-JAVA-003 | Medium | Unauthenticated debug telemetry endpoints |

## 11. Unresolved and Low-Priority Leads
- MCP stdio command execution from YAML: indirect, config-dependent

## 12. Rejected and Duplicate Leads
- Artifact path traversal: rejected — in-memory store only
- ObjectInputStream deserialization: rejected — not present

## 13. Exploit-Chain Analysis
FIND-JAVA-002 + FIND-JAVA-001: unauthenticated `/run` enables agent invocation → `load_skill_resource` with traversal path → arbitrary file read. Chain confirmed via source trace.

## 14. Overall Assessment
**2 High, 1 Medium confirmed.** Path traversal is a concrete implementation gap vs. sibling language SDKs. Unauthenticated API is by-design for dev but high-risk when exposed.

## 15. Coverage Limitations
- No Semgrep/CodeQL
- A2A sample server reviewed but not exhaustively tested
- Dependency CVE reachability not verified

## 16. Runtime, Resource, and Cleanup Metadata
- Run ID: `headless-audit-20260724-020135`
- Worktree: `/tmp/audit-output/headless-audit-20260724-020135/worktrees/adk-java`
