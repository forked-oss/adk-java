# Cross-Session State Injection

## Summary
CallerStateGuard fix (30d81c5) not present in audited revision.

## Evidence
- adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/SessionController.java:178
- adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:88

## CWE and CVSS
CWE-639; CVSS 4.0: 5.3 Medium
