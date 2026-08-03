# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-java
- **Audited revision:** `ec93f50f10125f5a3728d372e16be4530f12553f` (ec93f50f)
- **Target freshness:** fresh (fetched `origin/main` at audit start)
- **Audit run:** `audit-20260803-020231-8cbd`
- **Audit date:** 2026-08-03

## 2. Scope and Assumptions
Static source-code security review of the isolated worktree at `origin/main`. Assumes ADK HTTP servers may be deployed network-exposed (default bind `0.0.0.0` in container deploy paths). Does not assume Cloud Run IAM or API gateway unless explicitly configured by operator.

## 3. Repository Inventory
# ADK-Java Security Inventory

**Repository:** forked-oss/adk-java  
**Commit:** `ec93f50f10125f5a3728d372e16be4530f12553f`  
**Audit date:** 2026-08-03

## Languages

| Language | Role | Approx. production files |
|----------|------|--------------------------|
| Java 17 | Primary application code | ~311 `src/main/java` files |
| JavaScript/CSS | Bundled Dev UI (`dev/browser/`) | Static assets |
| YAML | Agent config (`root_agent.yaml`), skill frontmatter | Config inputs |
| XML | Maven POMs, Checkstyle | Build/config |
| Markdown | Docs, `SKILL.md` skill definitions | Documentation |

## Maven Modules (manifests)

Root POM: `pom.xml` (`com.google.adk:google-adk-parent:1.4.1-SNAPSHOT`)

| Module | Artifact | Purpose |
|--------|----------|---------|
| `core/` | `google-adk` | Agent runtime, tools, sessions, skills, MCP |
| `dev/` | `google-adk-dev` | Spring Boot dev web server + Dev UI |
| `maven_plugin/` | `google-adk-maven-plugin` | `mvn google-adk:web` CLI |
| `a2a/` | A2A protocol integration | Agent-to-agent executor |
| `contrib/langchain4j` | LangChain4j bridge | Optional integration |
| `contrib/spring-ai` | Spring AI bridge | Optional integration |
| `contrib/samples` | Sample agents | Examples |
| `contrib/planners` | Planner integrations | Optional |
| `contrib/firestore-session-service` | Firestore sessions | Optional persistence |
| `tutorials/*` | Tutorial apps | Examples |

## Entry Points

### HTTP Server (production-relevant: dev module)

| Entry | Class | Port default |
|-------|-------|--------------|
| Spring Boot main | `com.google.adk.web.AdkWebServer` | 8080 (Spring Boot default) |
| Programmatic start | `AdkWebServer.start(BaseAgent...)` | Same |
| Maven plugin | `com.google.adk.maven.WebMojo` (`google-adk:web`) | 8000, host `localhost` |

Evidence: `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/AdkWebServer.java:161`, `adk-java@ec93f50f:maven_plugin/src/main/java/com/google/adk/maven/WebMojo.java:135-152`

### CLI / Build Tools

| Command | Entry |
|---------|-------|
| `mvn google-adk:web` | `WebMojo` Maven goal |
| `./mvnw test` | Standard Maven test runner |
| JBang tutorial | `tutorials/jbang/AI.java` |

### Library API (no network listener)

- `com.google.adk.runner.Runner` — agent execution engine
- `com.google.adk.agents.*` — agent definitions
- `com.google.adk.tools.*` — tool integrations (MCP, Google APIs, skills)

### WebSocket

| Path | Handler |
|------|---------|
| `/run_live` | `com.google.adk.web.websocket.LiveWebSocketHandler` |

Evidence: `adk-java@ec93f50f:dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java:39`

## HTTP REST Endpoints (AdkWebServer)

All controllers in `dev/src/main/java/com/google/adk/web/controller/`:

| Controller | Endpoints | Auth |
|------------|-----------|------|
| `AgentController` | `GET /list-apps` | None |
| `SessionController` | `GET/POST/DELETE /apps/{appName}/users/{userId}/sessions[...]` | None |
| `ExecutionController` | `POST /run`, `POST /run_sse` | None |
| `ArtifactController` | `GET/DELETE /apps/.../artifacts[...]` | None |
| `DebugController` | `GET /debug/trace/{eventId}`, `GET /debug/trace/session/{sessionId}` | None |
| `EvaluationController` | `/apps/{appName}/eval_sets[...]` (stubs) | None |
| `GraphController` | `GET /apps/.../events/{eventId}/graph` | None |
| Static UI | `/**` → `classpath:/browser/` or `adk.web.ui.dir` | None |

**No Spring Security dependency** in `dev/pom.xml`; no `SecurityFilterChain`, `@PreAuthorize`, or auth filters anywhere in the codebase.

## External Integrations

- Google GenAI / Vertex AI (LLM)
- MCP (stdio, SSE, streamable HTTP transports)
- Docker (`ContainerCodeExecutor`)
- OpenTelemetry tracing
- Anthropic, LangChain4j, Spring AI (contrib)
- Firestore session service (contrib)
- A2A JSON-RPC (Quarkus sample on port 9090)

## Dependency Highlights (security-relevant)

- Spring Boot 4.0.2 (web, websocket)
- Jackson 2.20.2 (JSON/YAML)
- OkHttp 5.3.2, Apache HttpClient5 5.6.1
- MCP SDK 1.1.2
- docker-java 3.7.0
- Java-WebSocket 1.6.0


## 4. Functional and Security Architecture
ADK provides agent orchestration (Runner), session management, tool execution, HTTP REST/WebSocket APIs for development and deployment, and optional trigger webhooks. Security boundary is at the HTTP layer — the framework provides outbound OAuth for tools but no inbound API authentication by default.

## 5. Review Policy
- HTTP servers are primarily intended for local development and testing.
- Production deployments documented to use Cloud Run IAM (`--no-allow-unauthenticated`) or perimeter auth.
- No explicit policy accepting cross-session state injection risk.
- Prior audit reports exist in repository history.

## 6. Threat Model
# ADK-Java Threat Model

**Commit:** `ec93f50f10125f5a3728d372e16be4530f12553f`

## System Overview

ADK-Java is an Agent Development Kit: a library for building LLM agents plus a **development web server** (`google-adk-dev`) that exposes REST/WebSocket APIs and a bundled Dev UI for local agent testing.

```mermaid
flowchart TB
    subgraph External
        Dev[Developer Browser]
        Attacker[Network Attacker]
        LLM[LLM APIs - Gemini/Vertex/Anthropic]
        MCP[MCP Servers]
    end

    subgraph ADKDevServer["ADK Web Server (dev module)"]
        REST[REST Controllers]
        WS[WebSocket /run_live]
        Runner[Runner Service]
        Session[InMemorySessionService]
        Artifact[InMemoryArtifactService]
        Debug[DebugController / Traces]
    end

    subgraph ADKCore["ADK Core Library"]
        Agent[Agents + Tools]
        Skills[LocalSkillSource]
        CodeExec[ContainerCodeExecutor]
    end

    Dev --> REST
    Dev --> WS
    Attacker --> REST
    Attacker --> WS
    REST --> Runner
    WS --> Runner
    Runner --> Session
    Runner --> Agent
    Agent --> LLM
    Agent --> MCP
    Agent --> Skills
    Agent --> CodeExec
    REST --> Debug
```

## Assets

| Asset | Sensitivity | Storage |
|-------|-------------|---------|
| Session state & conversation history | High (may contain PII, secrets in context) | In-memory (default) or Firestore (contrib) |
| Artifacts (files produced by agents) | High | In-memory (default) |
| Agent tool credentials (GCP, API keys) | Critical | Environment / agent config |
| OpenTelemetry traces (debug) | Medium | In-memory `ApiServerSpanExporter` |
| Host filesystem (via skills, replay) | High | Local paths |
| LLM API quota / billing | Medium | Cloud accounts |

## Trust Boundaries

1. **Developer ↔ ADK Web Server** — Intended local trust (`host=localhost` default). Boundary breaks when bound to `0.0.0.0` or deployed beyond localhost.
2. **End-user ↔ Production deployment** — Not modeled by ADK; integrators embed the library. The dev server is **not** a production-hardened service.
3. **LLM ↔ Tools** — Agent invokes tools based on model output; tool args may be attacker-influenced via prompt injection.
4. **ADK ↔ MCP servers** — Outbound connections configured by developer; URLs are not end-user HTTP input in the dev server.
5. **ADK ↔ Host filesystem** — `LocalSkillSource`, `ReplayPlugin`, artifact storage.

## Threat Actors

| Actor | Capability | Motivation |
|-------|------------|------------|
| Network attacker (unauthenticated) | HTTP/WS access if server exposed | Execute agents, read/write sessions, exfiltrate traces |
| Malicious browser origin | Cross-origin requests if CORS/WS origins permissive | CSRF-like actions against dev server |
| Prompt injection attacker | Influence LLM tool calls | Path traversal via `load_skill_resource`, SSRF via MCP tools |
| Local developer | Full host access | Expected for dev; out of scope |

## Attack Surfaces

### 1. ADK Web Server REST API (HIGH)

- All endpoints unauthenticated
- `userId` taken from URL path with no binding to caller identity → IDOR
- `POST /run`, `POST /run_sse` accept arbitrary `stateDelta` → session state injection
- Session CRUD without access control

### 2. WebSocket `/run_live` (HIGH)

- No authentication; session lookup by query params only
- `setAllowedOrigins("*")` permits cross-origin WS connections

### 3. Skills filesystem (`LocalSkillSource`) (HIGH)

- `skillName` and `resourcePath` concatenated via `Path.resolve()` without confinement check
- `LoadSkillResourceTool` prefix check (`references/`, `assets/`, `scripts/`) bypassable with `../` segments

### 4. Session state / ReplayPlugin (MEDIUM–HIGH)

- Session creation accepts arbitrary `state` map
- `_adk_replay_config.dir` used as filesystem path when `ReplayPlugin` is active

### 5. Debug endpoints (MEDIUM)

- `/debug/trace/*` exposes span attributes without authentication

### 6. CORS (MEDIUM)

- Default `origins: ["*"]`, `headers: ["*"]` on all paths

### 7. MCP / outbound HTTP (LOW in dev server context)

- URLs configured by developer in agent setup, not HTTP request parameters
- SSRF risk is primarily via agent tool configuration + prompt injection, not direct API input

### 8. Code execution (context-dependent)

- `ContainerCodeExecutor` runs code in Docker; risk depends on agent configuration

## Assumptions & Out of Scope

- Dev server intended for **local development** (`WebMojo` defaults: `host=localhost`, `port=8000`)
- Production deployments are expected to wrap ADK with their own auth/network controls
- Tutorials, test code, and contrib samples reviewed at lower priority
- No dynamic/runtime testing performed in this audit (static analysis only)

## Risk Summary

| Risk | Likelihood | Impact | Priority |
|------|------------|--------|----------|
| Unauthenticated API access when server exposed | High (if not localhost) | Critical | P0 |
| Path traversal via LocalSkillSource | Medium (needs skill tool + LLM or direct API) | High | P1 |
| Session state injection | High (with exposed server) | High | P1 |
| Debug trace disclosure | Medium | Medium | P2 |
| Permissive CORS / WS origins | Medium | Medium | P2 |


## 7. Historical Security Evidence
Git history reviewed for security fix patterns (CORS hardening, path traversal fixes, template injection, OAuth SSRF). Recurring unfixed patterns: missing HTTP auth, state scope injection via `app:`/`user:` keys, permissive CORS/WebSocket origins.

## 8. Campaigns and Coverage
# ADK-Java Audit Coverage

**Commit:** `ec93f50f10125f5a3728d372e16be4530f12553f`  
**Method:** Static source analysis + git history mining  
**Scope:** Production code in isolated worktree at `origin/main`

## Modules Reviewed

| Module | Reviewed | Notes |
|--------|----------|-------|
| `core/` | Yes | Primary focus: skills, runner, tools, sessions, MCP |
| `dev/` | Yes | Full controller/WebSocket/CORS review |
| `maven_plugin/` | Yes | WebMojo entry point, host/port defaults |
| `a2a/` | Partial | Library code; no HTTP server in module |
| `contrib/*` | Partial | Firestore session, samples, integrations skimmed |
| `tutorials/` | Skimmed | Example code only |
| `dev/browser/` | Skimmed | Minified JS bundle; not decompiled |

## Vulnerability Classes — Search Coverage

| Class | Searched | Result |
|-------|----------|--------|
| Missing authentication | All `@RestController`, `@EnableWebSocket`, `pom.xml` deps | **Finding:** no Spring Security |
| SSRF | `HttpClient`, `URLConnection`, `WebClient`, MCP transports | No direct user-controlled URL in dev server; MCP URLs are developer-configured |
| Injection (SQL/command) | `Runtime.exec`, `ProcessBuilder`, JDBC | Docker exec in `ContainerCodeExecutor` only; no SQL layer in core |
| Path traversal | `LocalSkillSource`, `ReplayPlugin`, artifact paths | **Finding:** `LocalSkillSource` lacks path confinement |
| State injection | `SessionController`, `AgentRunRequest.stateDelta`, `ReplayPlugin` | **Finding:** unauthenticated state injection |
| Deserialization | `ObjectInputStream`, Jackson YAML/JSON | Jackson used for JSON/YAML; no Java native deserialization; no default typing found |
| CORS misconfiguration | `AdkWebCorsConfig`, `AdkWebCorsProperties`, `WebSocketConfig` | **Finding:** permissive defaults |
| Unauthenticated endpoints | All controllers | **Finding:** all endpoints unauthenticated |

## Files Deep-Read (representative)

- `dev/src/main/java/com/google/adk/web/AdkWebServer.java`
- `dev/src/main/java/com/google/adk/web/controller/*.java` (7 controllers)
- `dev/src/main/java/com/google/adk/web/websocket/*.java`
- `dev/src/main/java/com/google/adk/web/config/AdkWebCors*.java`
- `dev/src/main/java/com/google/adk/web/dto/AgentRunRequest.java`
- `dev/src/main/java/com/google/adk/plugins/ReplayPlugin.java`
- `core/src/main/java/com/google/adk/skills/LocalSkillSource.java`
- `core/src/main/java/com/google/adk/skills/AbstractSkillSource.java`
- `core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java`
- `core/src/main/java/com/google/adk/tools/mcp/DefaultMcpTransportBuilder.java`
- `core/src/main/java/com/google/adk/runner/Runner.java`
- `maven_plugin/src/main/java/com/google/adk/maven/WebMojo.java`

## Git History Mining

Searched `git log` for: `security`, `CORS`, `auth`, `SSRF`, `traversal`, `path traversal`, `normalize` (skills).

Notable commits:
- `2863e1ca` — "chore: update default origins CORS policy for dev UI"
- `4d4fe257` — "feat: Add CORS configuration for local ADK-Web angular"
- `57bae9f5` — "feat: Add ClassPathSkillSource" (no traversal guards added to `LocalSkillSource`)
- Multiple `security: add audit report` commits (prior automated audits; no code fixes observed for auth)

No commits found adding path-normalization guards to `LocalSkillSource`.

## Testing Performed

- Static analysis only (no server startup, no exploit PoC execution)
- Python simulation confirming `Path.resolve()` traversal semantics match Java behavior
- No dependency CVE scan (out of scope)

## Gaps / Limitations

1. **No dynamic testing** — findings not validated with running server
2. **Minified Dev UI** — client-side security not fully assessed
3. **Contrib modules** — Firestore/A2A/Quarkus samples not exhaustively reviewed
4. **Dependency CVEs** — not scanned
5. **Prompt injection chains** — classified as design risk, not standalone code bugs
6. **Deployment context** — severity of missing auth depends on whether server is exposed beyond localhost


## 9. Tools and Static Analysis
- **Method:** Manual source review with grep/ripgrep enumeration
- **CodeQL/Semgrep:** not run (not available on audit host)
- **Dependency scanners:** not run
- **Dynamic PoC:** not executed

## 10. Confirmed Findings
**Counts:** Critical=1, High=4, Medium=3, Low=0, Informational=0

- **[CRITICAL]** [ADK-JAVA-001](findings/ADK-JAVA-001.md): ADK Web Server exposes all REST and WebSocket APIs without authentication
- **[HIGH]** [ADK-JAVA-002](findings/ADK-JAVA-002.md): Insecure direct object reference: userId path parameter is not bound to caller identity
- **[HIGH]** [ADK-JAVA-003](findings/ADK-JAVA-003.md): Path traversal in LocalSkillSource allows reading arbitrary host files
- **[HIGH]** [ADK-JAVA-004](findings/ADK-JAVA-004.md): Unauthenticated session state injection via REST API
- **[HIGH]** [ADK-JAVA-005](findings/ADK-JAVA-005.md): ReplayPlugin reads recordings from attacker-controlled filesystem path in session state
- **[MEDIUM]** [ADK-JAVA-006](findings/ADK-JAVA-006.md): Debug trace endpoints expose OpenTelemetry span data without authentication
- **[MEDIUM]** [ADK-JAVA-007](findings/ADK-JAVA-007.md): CORS defaults allow any origin on all paths
- **[MEDIUM]** [ADK-JAVA-008](findings/ADK-JAVA-008.md): WebSocket endpoint allows connections from any origin

## 11. Unresolved and Low-Priority Leads
0 unresolved leads. See `evidence/adk-java/unresolved-leads.json`.

## 12. Rejected and Duplicate Leads
0 rejected leads investigated with decisive mitigations. See `evidence/adk-java/rejected-leads.json`.

## 13. Exploit-Chain Analysis
Primary chain: unauthenticated API access → arbitrary session/state manipulation → agent execution with attacker-controlled state affecting other users/sessions via `app:`/`user:` scope keys. Java-specific chain adds LocalSkillSource path traversal and ReplayPlugin arbitrary file read when plugin enabled.

## 14. Overall Assessment
**8 confirmed findings** require remediation before network exposure without perimeter authentication.

## 15. Coverage Limitations
- Static analysis only; no dynamic PoC execution
- No dependency/CVE scanning
- No SAST (CodeQL/Semgrep)
- Contrib/samples partially reviewed
- Agent Engine GCP IAM boundary not tested live

## 16. Runtime, Resource, and Cleanup Metadata
- **Run ID:** audit-20260803-020231-8cbd
- **Worktree:** `/tmp/audit-20260803-020231-8cbd/worktrees/adk-java`
- **Evidence:** `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`
- **Delivery:** report-only PR branch `security-audit/audit-20260803-020231-8cbd`
