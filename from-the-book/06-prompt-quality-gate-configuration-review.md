> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch07-generation-verification-review.md` lines 265–306 (commit 3cb6f9f), when the restructured book cut it from the text.

```markdown
## Quality Gate Configuration Review

Review the project's quality gate configuration against these requirements:

### Blocking Gates (must be present and enforced)
- [ ] Compilation / type-check passes with zero errors
- [ ] All unit tests pass (zero failures, zero skipped without documented reason)
- [ ] Security scan: zero CRITICAL, zero HIGH findings
- [ ] License scan: all dependencies in approved license list
- [ ] Architecture boundaries: no prohibited cross-module imports
- [ ] API contract: generated OpenAPI matches implementation signatures

### Advisory Gates (must be present, findings surfaced in PR)
- [ ] Code coverage: delta reported, threshold violations highlighted
- [ ] Complexity: functions exceeding [threshold] flagged
- [ ] Performance: benchmark regressions above [tolerance]% flagged
- [ ] Documentation: public APIs missing doc comments listed

### Informational Gates (must be present, logged to dashboard)
- [ ] LOC delta tracked
- [ ] Dependency inventory updated
- [ ] Test execution time recorded
- [ ] AI-generation metadata captured

### Async Gates (must be present; results required before merge, but the
synchronous pipeline does not block on them)
- [ ] Full integration / e2e test suite scheduled
- [ ] Performance regression benchmark vs. baseline scheduled
- [ ] SAST deep analysis scheduled
- [ ] License compliance + dependency vulnerability deep scan scheduled
- [ ] PR held in "pending ASYNC" state until results return; failure blocks merge

### Enforcement
- [ ] Blocking gates are configured as required status checks in branch protection
- [ ] Blocking gates CANNOT be bypassed by repository administrators without a
      documented override
- [ ] Advisory gate results appear in the PR review interface (not buried in CI logs)
- [ ] Informational gate data feeds the project metrics dashboard

Identify any gaps and recommend specific configurations to close them.
```
