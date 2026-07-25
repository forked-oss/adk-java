# Skill Resource Path Traversal Enables Arbitrary File Read

## Summary

`LocalSkillSource.findResourcePath` resolves skill resource paths without normalization or containment checks. The prefix guard in `LoadSkillResourceTool` is bypassable with `references/../../../` sequences.

## Affected Repository and Revision

- Repository: forked-oss/adk-java @ `ec93f50f10125f5a3728d372e16be4530f12553f`

## Threat Scenario

Attacker invokes agent via unauthenticated `/run`, agent calls `load_skill_resource` with `references/../../../etc/passwd`, reads arbitrary files accessible to the JVM process.

## Root Cause

`skillsBasePath.resolve(skillName).resolve(resourcePath)` without `normalize()` or `startsWith(skillDir)` verification.

## Entry Point and Evidence Trace

1. `adk-java@ec93f50:core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java:124` — prefix check passes `references/../../../`
2. `adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98` — unsafe resolve
3. `adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:121` — `Files.newByteChannel(path)` read

**Contrast (mitigated in Go):** `adk-go` uses `path.Clean` + prefix check in `filesystem_source.go:120-123`.

## Failed or Missing Protection

Prefix-only validation does not prevent directory traversal after prefix. No post-resolve containment check.

## Impact

Arbitrary file read within process permissions; sensitive config/credential exposure.

## CWE and CVSS

- CWE-22: Improper Limitation of a Pathname to a Restricted Directory
- CVSS 4.0: `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N` — **High (8.2)**

## Remediation

```java
Path skillDir = skillsBasePath.resolve(skillName).normalize();
Path file = skillDir.resolve(resourcePath).normalize();
if (!file.startsWith(skillDir)) throw new SkillSourceException(...);
```

Add traversal regression tests.

## Structured Evidence Record

```json
{"id": "FIND-JAVA-001", "truth": "confirmed", "severity": "high", "cwe": "CWE-22"}
```
