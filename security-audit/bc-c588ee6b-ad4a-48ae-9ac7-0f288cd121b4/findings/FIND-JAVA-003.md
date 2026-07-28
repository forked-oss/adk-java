# Unauthenticated ADK dev web server exposes agent execution API

## Summary
The Spring Boot dev web server (`AdkWebServer`, `mvn google-adk:web`) exposes `/run`, `/run_sse`, `/run_live`, session CRUD, artifacts, and debug endpoints without authentication or authorization middleware. Binding to non-localhost (supported via `-Dhost=0.0.0.0`) exposes full agent execution to the network.

## Affected Repository and Revision
- Repository: forked-oss/adk-java
- Revision: ec93f50f10125f5a3728d372e16be4530f12553f

## Affected Feature
`dev` module web server and Maven `google-adk:web` goal.

## Threat Scenario
Operator deploys dev server on a reachable host without reverse-proxy auth. Any network client can invoke agents, read/write sessions and artifacts, and access debug traces.

## Root Cause
No Spring Security or equivalent auth filter chain in `dev/pom.xml` / controllers.

## Technical Details
- `ExecutionController.java:65-97` — unauthenticated `POST /run`
- `WebSocketConfig.java:39` — `setAllowedOrigins("*")`
- `WebMojo.java:135-152` — host binding configurable to `0.0.0.0`

Evidence: `adk-java@ec93f50:dev/src/main/java/com/google/adk/web/controller/ExecutionController.java:65`

## Impact
Full unauthorized use of agent capabilities including tools (MCP, integrations, code executors when configured).

## CWE and CVSS
- CWE-306: Missing Authentication for Critical Function
- CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:N/SC:N/SI:N/SA:N (8.7 High)

## Remediation
Require authentication for production deployments; default bind to localhost; document mandatory network-layer controls for Cloud deployments.

## Limitations
Cloud Run production deploy may use IAM; this finding applies when dev server is network-exposed.
