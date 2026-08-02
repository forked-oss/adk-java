# ContainerCodeExecutor runs LLM-supplied code via docker exec

## JAVA-007 — ContainerCodeExecutor runs LLM-supplied code via docker exec

| Field | Value |
|-------|-------|
| **Severity** | Medium |
| **CWE** | CWE-78: Improper Neutralization of Special Elements used in an OS Command |
| **CVSS 4.0** | `CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N` → **6.8** |

### Description

When agents use `ContainerCodeExecutor`, model-generated Python is passed directly to `python3 -c` inside a Docker container. Container isolation depends entirely on Docker configuration; misconfiguration or socket exposure enables host compromise.

### Evidence

- `core/src/main/java/com/google/adk/codeexecutors/ContainerCodeExecutor.java:132-137` — `.withCmd("python3", "-c", codeExecutionInput.code())`
- `core/src/main/java/com/google/adk/codeexecutors/ContainerCodeExecutor.java:104-110` — optional remote Docker `baseUrl`

### Trace

```
LLM emits Python in code block
  → CodeExecution flow
  → ContainerCodeExecutor.executeCode()
  → docker exec python3 -c <untrusted code>
```

### Remediation

Use gVisor/seccomp/AppArmor; never expose Docker socket; sandbox network egress; timeout/resource limits.
