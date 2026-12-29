> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch17-security-in-the-agentic-era.md` lines 243–253 (commit 3cb6f9f), when the restructured book cut it from the text.

### Security Review Checklist for Agent-Generated Code

The complete checklist, organized by the vectors above:

*Dependency verification:* Every import refers to a package in the dependency manifest. No new dependencies without justification. All dependencies scanned for known vulnerabilities. No dependencies below a configurable download threshold without security team approval.

*Vulnerability scan:* No SQL queries built by string concatenation. Use context-appropriate output encoding and sanitize permitted rich HTML. Validate untrusted serialized input against a schema; do not enable unsafe object construction. No hardcoded credentials, keys, or secrets. No overly permissive CORS, CSP, or security header configurations.

*Authentication and authorization:* All new endpoints require authentication unless explicitly public. Authorization checks present for all resource access. No privilege escalation paths introduced. No tool definitions accepting unconstrained input types.

*Agent-specific controls:* All tool calls logged with session correlation. All write operations default to dry-run. All external data processing wraps input in structured containers. All memory writes screened against declared content policies and held to their authority boundary. All escalation triggers documented and enforced.
