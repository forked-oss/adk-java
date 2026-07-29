# Path traversal in LocalSkillSource skill resource loading

## Summary
`LocalSkillSource` resolves skill and resource paths using `Path.resolve()` without normalizing or confining paths to `skillsBasePath`, allowing `../` sequences in `skillName` or `resourcePath` to escape the intended directory.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: ec93f50f10125f5a3728d372e16be4530f12553f

## Affected Feature
`LocalSkillSource.listResources`, `findResourcePath`, `findSkillMdPath`

## Threat Scenario
Agent or attacker controlling skill tool arguments supplies `skillName` like `../../etc` or `resourcePath` with `../` to read files outside the skills directory.

## Root Cause
Missing `normalize()` + base-directory containment check after `resolve()`.

## Technical Details
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:48-53` — `skillsBasePath.resolve(skillName)` without traversal check
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:99` — `skillsBasePath.resolve(skillName).resolve(resourcePath)`
- `adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:109` — `findSkillMdPath` same pattern
- Contrast: Go implementation uses `path.Clean` + prefix allowlist; JS uses in-memory skill maps

## Entry Point and Evidence Trace
Skill tool invocation → `LocalSkillSource.findResourcePath(skillName, resourcePath)` → `Files` read without containment validation

## Failed or Missing Protection
No `startsWith(skillsBasePath.normalize())` check. No `toRealPath()` validation. No traversal tests in `LocalSkillSourceTest`.

## Impact
Arbitrary file read within process filesystem permissions when skill filesystem source is enabled.

## CWE and CVSS
- CWE-22: Improper Limitation of a Pathname to a Restricted Directory
- CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N — 7.1 (High)

## Audit Priority
High — Java-specific gap; sibling SDKs mitigated differently.

## Remediation
Normalize resolved path and verify `resolved.startsWith(skillsBasePath.toRealPath())`; reject `..` in skillName and resourcePath.

## References
- Evidence: `adk-java@ec93f50f:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:99`

## Limitations
Reachability requires skill tools enabled and attacker control of skillName/resourcePath arguments.

## Structured Evidence Record
- Attacker: agent tool caller or HTTP client driving agent
- Controlled value: `skillName`, `resourcePath`
- Entry point: skill resource load APIs
- Sink: `Files` read via resolved path
- Guards evaluated: directory existence only (insufficient)
