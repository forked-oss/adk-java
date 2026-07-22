# Security Audit Report

## 1. Repository, Target Revision, and Freshness
- **Repository:** https://github.com/forked-oss/adk-java
- **Audited revision:** `ec93f50f10125f5a3728d372e16be4530f12553f` (`ec93f50`)
- **Target freshness:** fresh (fetched `origin/main` at audit start)
- **Run ID:** audit-20260722-020107

## 2. Scope and Assumptions
- Audited immutable detached worktree at upstream `main` revision.
- Production/shipped library and server code in scope; examples and tests used for context only.
- Static source analysis; no dynamic exploitation unless noted.
- Assumes realistic network-exposed deployment for server auth findings.

## 3. Repository Inventory
```json
{
  "audit_metadata": {
    "repository": "adk-java",
    "revision": "ec93f50f10125f5a3728d372e16be4530f12553f",
    "revision_message": "feat: Enhance BigQuery Agent Analytics Plugin with new event types",
    "revision_date": "2026-06-08",
    "audit_date": "2026-07-22T02:07:00Z",
    "auditor": "security-auditor-automation",
    "total_commits": 1054
  },
  "project": {
    "name": "Google Agent Development Kit (ADK) for Java",
    "group_id": "com.google.adk",
    "version": "1.4.1-SNAPSHOT",
    "java_version": 17,
    "build_system": "Maven",
    "license": "Apache-2.0"
  },
  "file_counts": {
    "java_main": 311,
    "java_test": 180,
    "config_and_docs": 88,
    "maven_modules": 19
  },
  "modules": [
    {"name": "core", "artifact": "google-adk", "main_java_files": 205, "role": "Agent runtime, tools, models, sessions, code executors"},
    {"name": "dev", "artifact": "google-adk-dev", "main_java_files": 38, "role": "Spring Boot dev web server, REST/WebSocket API, debug UI backend"},
    {"name": "maven_plugin", "artifact": "google-adk-maven-plugin", "main_java_files": 8, "role": "mvn google-adk:web CLI launcher"},
    {"name": "a2a", "artifact": "google-adk-a2a", "main_java_files": 13, "role": "Agent-to-Agent protocol integration"},
    {"name": "contrib/planners", "main_java_files": 18, "role": "GOAP/P2P planner extensions"},
    {"name": "contrib/langchain4j", "main_java_files": 1, "role": "LangChain4j model bridge"},
    {"name": "contrib/spring-ai", "main_java_files": 12, "role": "Spring AI model integration"},
    {"name": "contrib/firestore-session-service", "main_java_files": 6, "role": "Firestore-backed session persistence"},
    {"name": "contrib/samples", "role": "Example agents and integrations"},
    {"name": "tutorials", "role": "Tutorial sample projects"}
  ],
  "key_dependencies": [
    {"name": "spring-boot", "version": "4.0.2", "security_relevance": "HTTP server, WebSocket, CORS"},
    {"name": "jackson", "version": "2.20.2", "security_relevance": "JSON/YAML deserialization"},
    {"name": "mcp-sdk", "version": "1.1.2", "security_relevance": "MCP stdio/HTTP transports, external process/network"},
    {"name": "docker-java", "version": "3.7.0", "security_relevance": "Container code execution"},
    {"name": "okhttp", "version": "5.3.2", "security_relevance": "Outbound HTTP for LLM/API clients"},
    {"name": "google-genai", "version": "1.44.0", "security_relevance": "Gemini API client"},
    {"name": "protobuf", "version": "4.33.5", "security_relevance": "Serialization"}
  ],
  "security_sensitive_surfaces": [
    {
      "id": "SURF-HTTP-API",
      "category": "network_ingress",
      "description": "Unauthenticated Spring REST controllers in dev module",
      "files": [
        "dev/src/main/java/com/google/adk/web/controller/ExecutionController.java",
        "dev/src/main/java/com/google/adk/web/controller/SessionController.java",
        "dev/src/main/java/com/google/adk/web/controller/ArtifactController.java",
        "dev/src/main/java/com/google/adk/web/controller/EvaluationController.java",
        "dev/src/main/java/com/google/adk/web/controller/GraphController.java",
        "dev/src/main/java/com/google/adk/web/controller/AgentController.java",
        "dev/src/main/java/com/google/adk/web/controller/DebugController.java"
      ],
      "endpoints": [
        "POST /run", "POST /run_sse",
        "GET|POST|DELETE /apps/{appName}/users/{userId}/sessions/**",
        "GET|DELETE /apps/{appName}/users/{userId}/sessions/{sessionId}/artifacts/**",
        "POST|GET /apps/{appName}/eval_sets/**",
        "GET /debug/trace/{eventId}", "GET /debug/trace/session/{sessionId}",
        "GET /list-apps", "GET .../graph"
      ],
      "notes": "No Spring Security, no auth filters. Intended for local dev; binds localhost by default via maven plugin."
    },
    {
      "id": "SURF-WEBSOCKET",
      "category": "network_ingress",
      "description": "Live agent WebSocket endpoint with wildcard origin",
      "files": [
        "dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java",
        "dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java"
      ],
      "endpoints": ["WS /run_live?app_name=&user_id=&session_id="],
      "notes": "setAllowedOrigins(\"*\"); 10MB buffer; bidirectional agent I/O"
    },
    {
      "id": "SURF-CORS",
      "category": "network_policy",
      "description": "CORS defaults to wildcard origins and headers",
      "files": [
        "dev/src/main/java/com/google/adk/web/config/AdkWebCorsConfig.java",
        "dev/src/main/java/com/google/adk/web/config/AdkWebCorsProperties.java"
      ],
      "notes": "Default origins=*, headers=*, allowCredentials=false"
    },
    {
      "id": "SURF-DESER",
      "category": "deserialization",
      "description": "Jackson JSON/YAML parsing of user-supplied request bodies and recordings",
      "files": [
        "core/src/main/java/com/google/adk/JsonBaseModel.java",
        "dev/src/main/java/com/google/adk/plugins/recordings/RecordingsLoader.java",
        "dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java",
        "core/src/main/java/com/google/adk/agents/ConfigAgentUtils.java"
      ],
      "notes": "FAIL_ON_UNKNOWN_PROPERTIES disabled; no polymorphic default typing observed"
    },
    {
      "id": "SURF-FILE-IO",
      "category": "filesystem",
      "description": "Local skill and agent file loading",
      "files": [
        "core/src/main/java/com/google/adk/skills/LocalSkillSource.java",
        "core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java",
        "dev/src/main/java/com/google/adk/web/CompiledAgentLoader.java",
        "maven_plugin/src/main/java/com/google/adk/maven/ConfigAgentLoader.java"
      ]
    },
    {
      "id": "SURF-CODE-EXEC",
      "category": "code_execution",
      "description": "Docker-based Python code execution for agents",
      "files": [
        "core/src/main/java/com/google/adk/codeexecutors/ContainerCodeExecutor.java"
      ],
      "notes": "Runs python3 -c in Docker container; LLM-controlled code path"
    },
    {
      "id": "SURF-MCP",
      "category": "external_process_network",
      "description": "MCP tool transports: stdio subprocess, HTTP SSE, streamable HTTP",
      "files": [
        "core/src/main/java/com/google/adk/tools/mcp/DefaultMcpTransportBuilder.java",
        "core/src/main/java/com/google/adk/tools/mcp/McpToolset.java"
      ]
    },
    {
      "id": "SURF-HTTP-EGRESS",
      "category": "network_egress",
      "description": "Outbound HTTP to cloud APIs, integrations, LLM providers",
      "files": [
        "core/src/main/java/com/google/adk/sessions/ApiClient.java",
        "core/src/main/java/com/google/adk/models/chat/ChatCompletionsHttpClient.java",
        "core/src/main/java/com/google/adk/tools/applicationintegrationtoolset/IntegrationClient.java",
        "core/src/main/java/com/google/adk/tools/applicationintegrationtoolset/ConnectionsClient.java"
      ]
    },
    {
      "id": "SURF-CREDENTIALS",
      "category": "secrets",
      "description": "GCP service account JSON and credential helpers",
      "files": [
        "core/src/main/java/com/google/adk/tools/applicationintegrationtoolset/CredentialsHelper.java",
        "core/src/main/java/com/google/adk/tools/applicationintegrationtoolset/GoogleCredentialsHelper.java"
      ]
    },
    {
      "id": "SURF-CLASSLOADING",
      "category": "dynamic_code",
      "description": "Runtime URLClassLoader agent loading from filesystem",
      "files": [
        "dev/src/main/java/com/google/adk/web/CompiledAgentLoader.java",
        "maven_plugin/src/main/java/com/google/adk/maven/WebMojo.java"
      ]
    },
    {
      "id": "SURF-STATIC-UI",
      "category": "static_content",
      "description": "Dev UI static assets served from classpath or configurable directory",
      "files": [
        "dev/src/main/java/com/google/adk/web/AdkW
```

## 4. Functional and Security Architecture
Agent Development Kit (ADK) providing agent orchestration, tool execution, session management, HTTP dev servers, and deployment integrations. Primary trust boundaries: HTTP API clients → server → agent runner → tools/MCP/subprocess.

## 5. Review Policy
# ADK-Java Security Review Policy

**Applies to:** Audit at revision `ec93f50f10125f5a3728d372e16be4530f12553f`  
**Output directory:** `/tmp/audit-20260722-020107/adk-java/`

## Objectives

1. Inventory the repository structure and security-sensitive Java surfaces.
2. Search version control history for security-relevant fixes.
3. Perform source-to-sink analysis only for **confirmed** vulnerabilities with file:line evidence.
4. Record coverage limitations and unresolved leads separately from confirmed findings.

## Scope

### In Scope
- All Java source under `core/`, `dev/`, `maven_plugin/`, `a2a/`, `contrib/`, `tutorials/`
- Maven parent POM dependency declarations
- Git history security keyword search
- Static pattern analysis for common vulnerability classes (injection, traversal, deserialization, auth bypass, SSRF, command execution)

### Out of Scope
- Bundled frontend assets (`dev/browser/*.js`) except git history references
- Runtime penetration testing against live deployments
- LLM prompt-injection exploit development
- Cloud infrastructure (Vertex AI, BigQuery) backend security beyond client usage
- Third-party dependency CVE verification when build tooling is unavailable

## Severity Classification

| Severity | Criteria |
|----------|----------|
| **Critical** | Unauthenticated RCE, credential theft, or full filesystem access in default secure deployment |
| **High** | Confirmed data exposure or code execution requiring misconfiguration or agent tool path |
| **Medium** | Information disclosure, auth gaps when server intentionally network-exposed |
| **Low** | Defense-in-depth improvements, permissive CORS on localhost-only server |

## Confirmed vs Lead Criteria

### Confirmed Finding (reported with source-to-sink)
- Static code path from untrusted input to dangerous sink is demonstrated.
- Vulnerability is reproducible in principle (code review + behavioral confirmation).
- Not solely a deployment misconfiguration or documented dev-only behavior **unless** default configuration is unsafe.

### Unresolved Lead
- Plausible risk without complete source-to-sink proof.
- Design-intentional capability (e.g., Docker code exec) needing deployment guidance.
- Blocked analysis (build failure, missing runtime).
- Security hardening recommendation without exploitable defect.

## Review Procedure

1. **Inventory** — Map modules, endpoints, dependencies, and sensitive APIs into `inventory.json`.
2. **Pattern search** — Ripgrep for auth, deserialization, process execution, file I/O, HTTP clients, CORS/WebSocket config.
3. **History mining** — `git log --grep` for security, CVE, oauth, CORS, auth, sanitize keywords; inspect relevant diffs.
4. **Deep dive** — Read controllers, loaders, tool implementations, transport builders.
5. **Source-to-sink** — Document only confirmed issues with exact file:line references in `leads.json` under `confirmed_findings`.
6. **Coverage ledger** — Record reviewed vs unreviewed areas and blockers in `coverage-ledger.json`.
7. **Threat model** — Document actors, assets, trust boundaries, STRIDE in `threat-model.md`.

## Evidence Standards

- All code references use repository-relative paths and line numbers at audited revision.
- Source-to-sink chains must name: source, sanitizers (if any), propagation, sink, impact.
- Behavioral claims require static proof or tool verification (e.g., jshell for `Path.resolve` semantics).
- Do not inflate severity for dev-only features that default to localhost binding.

## Tools Used

| Tool | Purpose |
|------|---------|
| `rg` / Glob / Read | Static code search and review |
| `git log`, `git show` | Security history |
| `jshell` | Path traversal behavior confirmation |
| `./mvnw test` | Attempted; **failed** due to Maven artifact resolution (network TLS reset) |

## Deliverables

| File | Contents |
|------|----------|
| `inventory.json` | Repo inventory and security surface catalog |
| `coverage-ledger.json` | Review coverage and limitations |
| `leads.json` | C

## 6. Threat Model
# ADK-Java Threat Model

**Revision audited:** `ec93f50f10125f5a3728d372e16be4530f12553f`  
**Date:** 2026-07-22

## System Overview

ADK-Java is a library and toolkit for building LLM agents in Java. The primary deployable attack surface is the **dev web server** (`dev` module), started via `mvn google-adk:web` or `AdkWebServer.main()`. The **core** module provides agent runtime, tools, session management, and integrations used both in dev and production agent deployments.

```
┌─────────────────────────────────────────────────────────────────┐
│                        External Actors                          │
├──────────────┬────────────────────┬─────────────────────────────┤
│ Developer    │ Browser / Dev UI   │ Remote LLM APIs (Gemini etc)│
│ (localhost)  │ (HTTP/WS client)   │                             │
└──────┬───────┴─────────┬──────────┴──────────────┬──────────────┘
       │                 │                         │
       v                 v                         v
┌──────────────┐  ┌──────────────────┐    ┌─────────────────────┐
│ Maven Plugin │  │  AdkWebServer    │    │  Core Agent Runtime │
│  WebMojo     │─>│  REST + WS API   │───>│  Runner, Tools, MCP │
│ (localhost)  │  │  (no auth)       │    │  Code Executors     │
└──────────────┘  └────────┬─────────┘    └──────────┬──────────┘
                           │                         │
                           v                         v
                    ┌──────────────┐         ┌──────────────────┐
                    │ InMemory     │         │ Filesystem,      │
                    │ Session/     │         │ Docker, Subproc, │
                    │ Artifact     │         │ Outbound HTTP    │
                    └──────────────┘         └──────────────────┘
```

## Assets

| Asset | Location | Sensitivity |
|-------|----------|-------------|
| Session state & conversation history | `InMemorySessionService`, Firestore contrib | High |
| Agent artifacts (files, media) | `InMemoryArtifactService` | High |
| GCP service account credentials | Application Integration toolset | Critical |
| Local filesystem (skills, agent classes) | `LocalSkillSource`, `CompiledAgentLoader` | High |
| Debug/trace telemetry | `ApiServerSpanExporter`, `DebugController` | Medium |
| LLM API keys (env/ADC) | Runtime configuration | Critical |
| Host Docker socket | `ContainerCodeExecutor` | Critical |

## Trust Boundaries

1. **Developer workstation → Dev server:** Trusted in default config (`host=localhost`). Broken if bound to `0.0.0.0` without network controls.
2. **Browser → Dev server:** Untrusted when server is network-reachable; no authentication today.
3. **End user / LLM → Agent tools:** Untrusted. Tool inputs (including skill paths, MCP args) must be validated.
4. **Agent → External services:** Semi-trusted. Outbound HTTP/MCP/Docker calls inherit agent configuration trust.
5. **Agent config files → Runtime:** Trusted at load time; compromise of config YAML equals code execution capability.

## Threat Actors

| Actor | Capability | Motivation |
|-------|------------|------------|
| Network attacker (dev server exposed) | HTTP/WS access to all APIs | Data theft, agent abuse, DoS |
| Malicious prompt / indirect injection | Influence LLM tool calls | File read, SSRF, subprocess spawn |
| Malicious skill package | Files on disk in skills directory | Path traversal, supply chain |
| Compromised dependency | JVM-level | RCE, data exfiltration |
| Insider developer | Full local access | Expected in dev; out of scope |

## STRIDE Analysis

### Spoofing
- **Risk:** No API authentication on dev server; any client can claim arbitrary `userId` in URL paths.
- **Mitigation (partial):** SessionController validates session belongs to claimed app/user (lines 89-100). WebSocket requires valid session_id but userId can be null causing connection failure rather than cross-user access.
- **Gap:** No identity verification at API boundary.

### Tampering
- **Risk:** Unauthenticated clie

## 7. Historical Security Evidence
Git history mined for auth, injection, path traversal, SSRF, and deserialization fixes. Historical issues projected onto current source; only verified current defects reported.

## 8. Campaigns and Coverage
```json
{
  "audit_revision": "ec93f50f10125f5a3728d372e16be4530f12553f",
  "audit_completed": "2026-07-22T02:07:00Z",
  "methodology": "static_analysis_and_pattern_search",
  "coverage_summary": {
    "modules_inventoried": 10,
    "modules_deep_reviewed": 4,
    "java_main_files_total": 311,
    "java_main_files_reviewed": 78,
    "security_surfaces_cataloged": 11,
    "confirmed_vulnerabilities": 1,
    "unresolved_leads": 8
  },
  "reviewed_areas": [
    {
      "area": "dev web REST API",
      "status": "reviewed",
      "files": [
        "dev/src/main/java/com/google/adk/web/controller/*.java",
        "dev/src/main/java/com/google/adk/web/AdkWebServer.java",
        "dev/src/main/java/com/google/adk/web/service/RunnerService.java"
      ],
      "techniques": ["endpoint_mapping", "authz_absence_verification", "input_validation_review"]
    },
    {
      "area": "WebSocket live endpoint",
      "status": "reviewed",
      "files": [
        "dev/src/main/java/com/google/adk/web/websocket/WebSocketConfig.java",
        "dev/src/main/java/com/google/adk/web/websocket/LiveWebSocketHandler.java"
      ],
      "techniques": ["origin_policy_review", "session_binding_review", "deserialization_review"]
    },
    {
      "area": "CORS configuration",
      "status": "reviewed",
      "files": [
        "dev/src/main/java/com/google/adk/web/config/AdkWebCorsConfig.java",
        "dev/src/main/java/com/google/adk/web/config/AdkWebCorsProperties.java"
      ]
    },
    {
      "area": "Skill filesystem access",
      "status": "reviewed_confirmed_vuln",
      "files": [
        "core/src/main/java/com/google/adk/skills/LocalSkillSource.java",
        "core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java",
        "core/src/main/java/com/google/adk/skills/AbstractSkillSource.java"
      ],
      "techniques": ["path_traversal_analysis", "prefix_bypass_verification", "jshell_path_behavior_confirmation"]
    },
    {
      "area": "Deserialization surfaces",
      "status": "reviewed",
      "files": [
        "core/src/main/java/com/google/adk/JsonBaseModel.java",
        "dev/src/main/java/com/google/adk/plugins/recordings/RecordingsLoader.java",
        "dev/src/main/java/com/google/adk/web/dto/*.java"
      ],
      "techniques": ["jackson_config_review", "gadget_class_search"]
    },
    {
      "area": "MCP transports",
      "status": "partial",
      "files": [
        "core/src/main/java/com/google/adk/tools/mcp/DefaultMcpTransportBuilder.java",
        "core/src/main/java/com/google/adk/tools/mcp/McpToolset.java"
      ],
      "techniques": ["transport_surface_mapping"],
      "notes": "SSRF/command-exec risk is agent-config-driven; no direct HTTP API sink traced"
    },
    {
      "area": "Code executors",
      "status": "partial",
      "files": [
        "core/src/main/java/com/google/adk/codeexecutors/ContainerCodeExecutor.java"
      ],
      "notes": "By-design LLM code execution in Docker; not classified as implementation defect"
    },
    {
      "area": "Dynamic agent loading",
      "status": "partial",
      "files": [
        "dev/src/main/java/com/google/adk/web/CompiledAgentLoader.java",
        "maven_plugin/src/main/java/com/google/adk/maven/WebMojo.java"
      ]
    },
    {
      "area": "Git security history",
      "status": "reviewed",
      "techniques": ["git_log_grep", "commit_diff_inspection"]
    }
  ],
  "not_reviewed_or_limited": [
    {
      "area": "contrib/samples and tutorials",
      "reason": "sample/demo code; lower production exposure",
      "files_estimate": 20
    },
    {
      "area": "dev/browser bundled frontend (JS)",
      "reason": "out of Java audit scope; OAuth fixes present in git history",
      "files": ["dev/browser/*.js", "dev/browser/index.html"]
    },
    {
      "area": "Dependency CVE scan",
      "reason": "Maven build failed (artifact registry/network TLS); no OWASP dependency-check run",
      "blocked_by": "mvn dependency resolution: Connection reset from repo.maven.apache.org"
    },
    {
      "area": "Dynamic/runtime testing of web server",
      "reason": "Could not compile/run full test suite due to Maven resolution failure",
      "mitigation": "jshell used to confirm Path.resolve traversal behavior"
    },
    {
      "area": "contrib/firestore-session-service",
      "reason": "time-bounded static review; persistence layer rules not exhaustively validated"
    },
    {
      "area": "a2a module remote agent protocol",
      "reason": "partial review; protocol auth delegated to A2A SDK"
    },
    {
      "area": "All 180 test files",
      "reason": "tests sampled for security assertions (LocalSkillSourceTest lacks traversal tests)"
    },
    {
      "area": "LLM prompt injection / agent logic abuse",
      "reason": "out of scope for implementation vulnerability audit; classified as operational risk"
    }
  ],
  "search_patterns_executed": [
    "security|CVE|vulnerab|sanitize|SSRF|XSS|injection|deserializ",
    "ProcessBuilder|Runtime.getRuntime|URLClassLoader|ObjectInputStream",
    "spring.security|SecurityFilterChain|@PreAuthorize",
    "setAllowedOrigin|CorsConfiguration|allowCredentials",
    "Paths.get|resolve|normalize|canonical",
    "enableDefaultTyping|@JsonTypeInfo|readObject",
    "HttpClient|OkHttp|WebClient|openConnection",
    "git log --grep security/CVE/oauth/CORS/auth"
  ]
}

```

## 9. Tools and Static Analysis
- Pattern search (exec, subprocess, auth, path, HTTP handlers)
- Git history security mining
- Source-to-sink manual tracing
- CodeQL/Semgrep: not run (not installed)

## 10. Confirmed Findings
- [HIGH] ADK-JAVA-001: Path traversal in LocalSkillSource allows reading files outside skill directory

## 11. Unresolved and Low-Priority Leads
Unresolved leads: 8. See audit artifacts in run output directory.

## 12. Rejected and Duplicate Leads
Documented in `leads.json` / `findings.json` rejected sections per repository.

## 13. Exploit-Chain Analysis
No confirmed multi-finding exploit chains demonstrated under completed coverage.

## 14. Overall Assessment
One confirmed high-severity path traversal in skill resource loading. Multiple unresolved auth/SSRF leads on dev server surfaces.

## 15. Coverage Limitations
Maven build/tests blocked (TLS); ~25% of Java files deeply reviewed; dependency CVE scan not run; frontend bundle out of scope.

## 16. Runtime, Resource, and Cleanup Metadata
- Audit output: `/tmp/audit-20260722-020107/adk-java/`
- Worktree: `/tmp/audit-20260722-020107/worktrees/adk-java/`
- Host: 8 CPU, 47Gi RAM; scanners not available
