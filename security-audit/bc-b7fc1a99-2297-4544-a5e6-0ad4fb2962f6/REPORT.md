# Security Audit Report

## 1. Repository, Target Revision, and Freshness

| Field | Value |
|-------|-------|
| Repository | https://github.com/forked-oss/adk-java |
| Audited revision | `ec93f50f10125f5a3728d372e16be4530f12553f` |
| Default branch | `main` |
| Target freshness | **fresh** |
| Audit run ID | `bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6` |

## 2. Scope and Assumptions

**In scope:** Java 17 multi-module ADK (`core`, `dev`, `maven_plugin`, `a2a`, contrib modules), especially the dev web server (`dev/`), skill loading (`core/.../skills/`), MCP toolset, and Maven `google-adk:web` CLI.

**Assumptions:** Dev server may be bound to `0.0.0.0` per documentation; treated as realistically deployable tooling.

## 3. Repository Inventory

| Category | Details |
|----------|---------|
| Language | Java 17 |
| Build | Maven (`mvnw`), 19 modules |
| HTTP server | Spring Boot (`AdkWebServer`), default `localhost:8000` |
| CLI | `mvn google-adk:web` (`WebMojo`) |
| Key deps | Spring Boot 4.0.2, Jackson 2.20.2, MCP SDK 1.1.2 |
| No Spring Security | Confirmed absent |
| CI | `validation.yml`, `release-please.yaml` |

## 4. Functional and Security Architecture

The dev web server exposes REST controllers for agent execution, sessions, artifacts, debug traces, and WebSocket live audio. `userId` is a client-supplied path parameter. Skill resources load from filesystem via `LocalSkillSource`. MCP stdio transport spawns processes from agent YAML configuration.

## 5. Review Policy

- No `SECURITY.md`
- Dev server implicitly local-only; docs allow `0.0.0.0` binding
- `CallerStateGuard` fix exists in commit `30d81c5` but **not merged to audited HEAD**

## 6. Threat Model

**Attacker:** Unauthenticated HTTP client on network; LLM via skill tools; agent config author for MCP commands.

**Assets:** Session state (including `app:`/`user:` scoped keys), skill files, debug telemetry.

## 7. Historical Security Evidence

| Commit | Finding |
|--------|---------|
| `30d81c5` | `CallerStateGuard` rejects cross-session state keys — **not in HEAD** |
| `2863e1c` | CORS origins default changed to `*` |
| `a0c4b7b` | MCP URL sub-path fix |

## 8. Campaigns and Coverage

| Campaign | Status |
|----------|--------|
| HTTP auth enumeration | complete |
| State injection | complete |
| Skill path traversal | complete |
| MCP command execution | complete |
| CORS/WebSocket | complete |
| SAST | not run |

## 9. Tools and Static Analysis

Manual review primary. Semgrep/CodeQL not available.

## 10. Confirmed Findings

| ID | Severity | Title |
|----|----------|-------|
| [FIND-JAVA-001](findings/FIND-JAVA-001.md) | Critical | Unauthenticated dev web server exposes agent execution and session management |
| [FIND-JAVA-002](findings/FIND-JAVA-002.md) | High | Cross-session state injection via HTTP stateDelta and session state |
| [FIND-JAVA-003](findings/FIND-JAVA-003.md) | High | Skill path traversal in LocalSkillSource |
| [FIND-JAVA-004](findings/FIND-JAVA-004.md) | High | MCP stdio spawns arbitrary commands from agent configuration |
| [FIND-JAVA-005](findings/FIND-JAVA-005.md) | Medium | Permissive CORS and WebSocket allowedOrigins |

**Counts:** Critical=1, High=3, Medium=1, Low=0, Informational=0

## 11. Unresolved and Low-Priority Leads

| ID | Status |
|----|--------|
| LEAD-JAVA-001 | MCP HTTP SSRF — unresolved (config-controlled URLs) |
| LEAD-JAVA-002 | Dynamic plugin class loading via extraPlugins — unresolved (requires Maven config control) |

Unresolved: **2**

## 12. Rejected and Duplicate Leads

- Missing SECURITY.md — policy gap only
- GPG release signing — positive control, not a finding

Rejected: **2**

## 13. Exploit-Chain Analysis

**Chain:** Unauthenticated POST /run + stateDelta with `user:` keys → cross-session state pollution → subsequent agent runs read attacker-controlled persistent state. Requires FIND-JAVA-001 + FIND-JAVA-002.

## 14. Overall Assessment

The Java dev web server is a high-risk unauthenticated control plane. Missing `CallerStateGuard` on audited HEAD enables cross-session state injection. Skill loading lacks path canonicalization. Suitable only for trusted-local use without additional perimeter controls.

## 15. Coverage Limitations

- No SAST/dependency scan this run
- Quarkus A2A sample reviewed at surface level only
- Container code executor Docker socket exposure not dynamically tested

## 16. Runtime, Resource, and Cleanup Metadata

Worktree: `/opt/cursor/artifacts/security-audit/bc-b7fc1a99-2297-4544-a5e6-0ad4fb2962f6/worktrees/adk-java`
User checkout preserved: Yes
