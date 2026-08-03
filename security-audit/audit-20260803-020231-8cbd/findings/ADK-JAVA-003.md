# Path traversal in LocalSkillSource allows reading arbitrary host files

## Summary
LocalSkillSource resolves skillName and resourcePath using Path.resolve() without verifying the normalized result remains under skillsBasePath. findResourcePath (line 99) computes: skillsBasePath.resolve(skillName).resolve(resourcePath). Java Path.resolve() follows '..' segments, allowing escape from the skills base directory. LoadSkillResourceTool validates resourcePath starts with references/, assets/, or scripts/ but does not block embedded traversal (e.g. references/../../../../etc/passwd). No path confinement exists in listResources (lines 48-53) or findSkillMdPath (lines 108-109) either.

**Severity:** HIGH | **CWE:** CWE-22 | **CVSS 4.0:** N/A

## Affected Repository and Revision
- Repository: https://github.com/forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature
core

## Threat Scenario
An unauthenticated network attacker (or malicious web page via CORS/WebSocket) reaches the ADK development or production HTTP server and exploits missing authentication and/or state-scope controls.

## Root Cause
Server endpoints accept client-supplied identity (`user_id`, `session_id`) and state mutations without binding to an authenticated principal or validating state key scopes.

## Technical Details
LocalSkillSource resolves skillName and resourcePath using Path.resolve() without verifying the normalized result remains under skillsBasePath. findResourcePath (line 99) computes: skillsBasePath.resolve(skillName).resolve(resourcePath). Java Path.resolve() follows '..' segments, allowing escape from the skills base directory. LoadSkillResourceTool validates resourcePath starts with references/, assets/, or scripts/ but does not block embedded traversal (e.g. references/../../../../etc/passwd). No path confinement exists in listResources (lines 48-53) or findSkillMdPath (lines 108-109) either.



## Entry Point and Evidence Trace
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:48-53`
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104`
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java:124-132`

## Failed or Missing Protection
- No inbound authentication middleware on HTTP/WebSocket routes
- No rejection of `app:`/`user:` prefixed keys from HTTP-supplied `stateDelta`/`state`
- No server-side binding of `userId` to authenticated identity

## Proof of Concept
Static source verification only. Dynamic PoC not executed in this audit run.
**Suggested reproduction:** Configure agent with LocalSkillSource pointing to /app/skills. Invoke load_skill_resource with skill_name='../../../etc' and file_path='passwd', or file_path='references/../../../../etc/passwd'. Resolved path escapes skills base and Files.newByteChannel opens the target file.

## Impact
When an agent uses SkillToolset with LocalSkillSource, a prompt-injected or attacker-controlled tool call to load_skill_resource can read arbitrary readable files on the host filesystem (e.g. /etc/passwd, application secrets, SSH keys).

## CWE and CVSS
- **CWE:** CWE-22
- **CVSS 4.0:** N/A
- **Attacker prerequisites:** Network-reachable ADK HTTP server without perimeter authentication

## Audit Priority
High — affects default network-exposed deployment patterns (bind 0.0.0.0, Cloud Run without IAM).

## Disposition and Maintainer Context
New finding. ADK HTTP servers are documented primarily for local development; production deployments are expected to use perimeter authentication (Cloud Run IAM, API gateway). The framework does not enforce this at the application layer.

## Remediation
After resolve(), call toRealPath() or normalize() and verify result.startsWith(skillsBasePath.toRealPath()). Reject skillName and resourcePath containing '..' or absolute paths. Add negative unit tests for traversal attempts.

## References
- Evidence files under `/tmp/audit-20260803-020231-8cbd/evidence/adk-java/`

## Limitations
Static analysis only; no dynamic exploitation performed.

## Structured Evidence Record
```json
{
  "id": "ADK-JAVA-003",
  "title": "Path traversal in LocalSkillSource allows reading arbitrary host files",
  "severity": "high",
  "cwe": "CWE-22",
  "evidence": [
    "adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:48-53",
    "adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104",
    "adk-java@ec93f50f:core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java:124-132"
  ]
}
```
