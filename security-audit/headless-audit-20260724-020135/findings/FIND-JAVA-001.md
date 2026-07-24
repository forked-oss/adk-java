# Path Traversal in LocalSkillSource Skill Resource Loading

## Summary
`LocalSkillSource.findResourcePath` resolves skill resource paths without canonicalization or base-directory containment checks, allowing arbitrary file reads outside the skills directory when combined with prefix-bypass paths like `references/../../../etc/passwd`.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature
Skill resource loading via `LoadSkillResourceTool` and `LocalSkillSource`.

## Threat Scenario
An attacker who can trigger agent execution (unauthenticated `/run` on dev server) causes the LLM to call `load_skill_resource` with a traversal path, reading arbitrary host files readable by the JVM process.

## Root Cause
`skillsBasePath.resolve(skillName).resolve(resourcePath)` at `LocalSkillSource.java:99` performs no `normalize()` or `startsWith(base)` containment check. The prefix guard in `LoadSkillResourceTool.java:124-128` is bypassable because `references/../../../etc/passwd` starts with `references/`.

## Entry Point and Evidence Trace
1. `POST /run` — `ExecutionController.java:65` (no auth)
2. LLM invokes `load_skill_resource` tool
3. `LoadSkillResourceTool.java:124-132` — prefix check passes for `references/../..`
4. `LocalSkillSource.java:98-104` — resolves outside skills base
5. File content returned to agent/attacker

Evidence: `adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104`

## Failed or Missing Protection
- No path normalization after resolve
- No containment check against `skillsBasePath`
- Prefix-only validation bypassable with `references/` + `../` segments
- Go/JS/Python implementations use `path.Clean` + prefix containment; Java does not

## Proof of Concept
Standalone path resolution test confirms traversal:
```
skillsBasePath.resolve("skill").resolve("references/../../../etc/passwd").normalize()
→ /etc/passwd (outside base)
```

## Impact
Arbitrary file read within JVM process permissions (secrets, keys, `/etc/passwd`, application configs).

## CWE and CVSS
- CWE-22: Improper Limitation of a Pathname to a Restricted Directory
- CVSS 4.0: `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N` — **High 8.2**
- AT:P: requires network access to unauthenticated dev server and agent with skill tools

## Audit Priority
High — confirmed divergence from sibling language implementations with explicit traversal tests elsewhere.

## Disposition and Maintainer Context
New finding. Dev server documented as local-only but ships without auth.

## Remediation
After resolve, call `path.normalize()` and verify `path.startsWith(skillDir.normalize())` or use `toRealPath()` containment. Add regression tests mirroring Go `filesystem_source_test.go`.

## References
- Protected equivalent: `adk-go` `filesystem_source.go:115-133`

## Limitations
PoC verified via path resolution logic; not executed against live JVM server.

## Structured Evidence Record
```json
{
  "id": "FIND-JAVA-001",
  "truth": "confirmed",
  "severity": "high",
  "attacker_privileges": "network access to dev server",
  "controlled_channel": "load_skill_resource tool path parameter",
  "entry_point": "POST /run → load_skill_resource",
  "sink": "LocalSkillSource.findResourcePath filesystem read",
  "evidence": ["adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104", "adk-java@ec93f50:core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java:124-128"]
}
```
