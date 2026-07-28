# Path traversal in LocalSkillSource skill resource loading

## Summary
`LoadSkillResourceTool` validates only that `file_path` starts with `references/`, `assets/`, or `scripts/`. `LocalSkillSource.findResourcePath` resolves the path with `Path.resolve()` without canonical containment checks, allowing `references/../../` sequences to escape the skill directory and read arbitrary host files reachable by the server process.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: ec93f50f10125f5a3728d372e16be4530f12553f

## Affected Feature
Skill resource loading (`load_skill_resource` tool) when agents use `LocalSkillSource` with filesystem-backed skills.

## Threat Scenario
An attacker who can invoke agent tools (directly via unauthenticated dev API or indirectly by steering the LLM) supplies `file_path` such as `references/../../etc/passwd`. The prefix check passes; path resolution escapes the skill directory; file content is returned to the agent and HTTP client.

## Root Cause
Prefix-only validation in `LoadSkillResourceTool` combined with unnormalized path resolution in `LocalSkillSource.findResourcePath`.

## Technical Details
- `LoadSkillResourceTool.java:124-128` checks string prefix only.
- `LocalSkillSource.java:98-104` uses `skillsBasePath.resolve(skillName).resolve(resourcePath)` without `normalize()` and without verifying the result remains under the skill directory.

## Entry Point and Evidence Trace
1. HTTP `POST /run` (or tool invocation during agent run) reaches `LoadSkillResourceTool.runAsync`.
2. Attacker-controlled `file_path` passes prefix validation.
3. `LocalSkillSource.findResourcePath` resolves traversal segments.
4. `openChannel` reads the escaped path.

Evidence: `adk-java@ec93f50:core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java:124`, `adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98`

## Failed or Missing Protection
No canonical path confinement after resolve; prefix check does not block embedded `../` segments.

## Proof of Concept
Not executed in this audit. Source trace confirms path construction allows escape when a filesystem skill source is configured.

## Impact
Arbitrary file read within process filesystem permissions; disclosure of secrets, credentials, or source code on the host.

## CWE and CVSS
- CWE-22: Improper Limitation of a Pathname to a Restricted Directory
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N (7.7 High)

## Audit Priority
High — unique filesystem traversal in Java skill loader; other language SDKs use in-memory maps or `path.Clean` with stronger checks.

## Disposition and Maintainer Context
No documented acceptance of this behavior. Go implementation uses `path.Clean` and rejects cleaned paths outside allowed prefixes.

## Remediation
Normalize resolved paths and verify `resolvedPath.startsWith(skillDir.normalize())` (or use `toRealPath()` with base-directory jail). Reject any `..` segments after normalization.

## References
- Evidence: adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104

## Limitations
PoC not run. Impact assumes filesystem `LocalSkillSource` in production agent configuration.

## Structured Evidence Record
- Attacker: network client or LLM-steered tool caller
- Channel: `file_path` tool argument
- Entry: `LoadSkillResourceTool.runAsync`
- Sink: `Files.newByteChannel(path)`
- Guards: prefix-only (insufficient)
