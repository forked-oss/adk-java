# Skill Path Traversal in LocalSkillSource

## Summary

`LocalSkillSource.findResourcePath` resolves `skillsBasePath.resolve(skillName).resolve(resourcePath)` without canonicalization or containment checks, allowing `../` in `skillName` or `resourcePath` to escape the skills base directory.

## Affected Repository and Revision

- Repository: forked-oss/adk-java
- Revision: `ec93f50f10125f5a3728d372e16be4530f12553f`

## Affected Feature

Skill resource loading (`core/.../skills/LocalSkillSource.java`)

## Threat Scenario

LLM or attacker invoking `load_skill_resource` with `skillName=../../etc` and `resourcePath=passwd` (after prefix bypass) reads files outside the skills directory.

## Root Cause

No `normalize()`, `toRealPath()`, or `startsWith(skillsBasePath)` validation.

Evidence: `adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104`

`LoadSkillResourceTool` checks prefix only (`references/`, `assets/`, `scripts/`) — insufficient against `references/../../outside`.

## Impact

Arbitrary file read within process filesystem permissions when skill tools are enabled.

## CWE and CVSS

- **CWE:** CWE-22 (Path Traversal)
- **CVSS 4.0:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N` — **6.9 (Medium)** — **High** audit priority due to direct file read.

## Remediation

Canonicalize paths; verify resolved path starts with `skillsBasePath`; reject `..` in skill names.

## Structured Evidence Record

```json
{"id": "FIND-JAVA-003", "truth": "confirmed", "sink": "Files.read from escaped path", "evidence": ["adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104"]}
```
