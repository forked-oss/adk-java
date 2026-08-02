# LocalSkillSource path traversal via unchecked Path.resolve()

## JAVA-003 — LocalSkillSource path traversal via unchecked Path.resolve()

| Field | Value |
|-------|-------|
| **Severity** | High |
| **CWE** | CWE-22: Improper Limitation of a Pathname to a Restricted Directory |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N` → **7.1** |

### Description

`LocalSkillSource` resolves `skillName`, `resourceDirectory`, and `resourcePath` using `Path.resolve()` without normalizing or verifying the result remains under `skillsBasePath`. Attackers controlling skill names or resource paths (via agent tools) can read arbitrary files readable by the JVM process.

### Evidence

- `core/src/main/java/com/google/adk/skills/LocalSkillSource.java:48-53` — `skillDir = skillsBasePath.resolve(skillName)`; `resourceDir = skillDir.resolve(resourceDirectory)`
- `core/src/main/java/com/google/adk/skills/LocalSkillSource.java:98-104` — `file = skillsBasePath.resolve(skillName).resolve(resourcePath)`; only `Files.exists(file)`
- `core/src/main/java/com/google/adk/skills/LocalSkillSource.java:67-68` — lists files under escaped `resourceDir`
- `core/src/test/java/com/google/adk/skills/LocalSkillSourceTest.java` — **no** traversal test cases (contrast Python `test_skill_path_traversal.py`)

### Trace

```
loadResource("my-skill", "../../etc/passwd")
  → findResourcePath()
  → skillsBasePath.resolve("my-skill").resolve("../../etc/passwd")
  → normalizes to /etc/passwd (verified via JShell)
  → Files.newByteChannel(path) reads host file
```

### Proof (path algebra)

```
skillsBasePath = /tmp/skills
resolve("myskill").resolve("../../../etc") → normalizes to /etc
```

### Remediation

After `resolve()`, call `path.normalize()` and assert `path.startsWith(skillsBasePath.normalize())`; reject `..` segments in skill names and resource paths.
