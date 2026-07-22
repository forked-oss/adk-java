# Path traversal in LocalSkillSource allows reading files outside skill directory

## Summary
`load_skill_resource` accepts paths like `assets/../../secret.txt`. Prefix check does not block `..` segments; `Path.resolve` escapes skill directory.

## Evidence
- `adk-java@ec93f50:core/src/main/java/com/google/adk/tools/skills/LoadSkillResourceTool.java:116,124-129`
- `adk-java@ec93f50:core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104,121-122`

## Impact
Arbitrary file read within JVM read permissions.

## CWE and CVSS
- CWE-22 — CVSS 7.1 High

## Remediation
Normalize resolved path and verify `file.toRealPath().startsWith(skillDir.toRealPath())`. Add regression tests per adk-python `test_skill_path_traversal.py`.
