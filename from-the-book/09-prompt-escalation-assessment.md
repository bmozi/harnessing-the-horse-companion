> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch07-generation-verification-review.md` lines 607–647 (commit 3cb6f9f), when the restructured book cut it from the text.

```markdown
## Escalation Assessment

A quality gate has failed. Complete this assessment before any override is considered.

### Gate Failure Details
- Gate name: [which gate failed]
- Classification: [BLOCKING / ADVISORY]
- Finding: [specific finding with file:line reference]
- Severity: [CRITICAL / HIGH / MEDIUM / LOW]

### Root Cause
- Is this a false positive? [yes/no, with evidence]
- Is this a genuine issue? [yes/no, with description]
- Is this a tooling limitation? [yes/no, with explanation]

### Thrashing Check
- How long has the engineer been working on this issue? [duration]
- How many fix iterations have been attempted? [count]
- Is the issue converging toward resolution? [yes/no, with evidence]
- If duration >= 30 minutes OR iterations >= 3:
  STOP. Document and escalate to human. Do not iterate further.

### Override Assessment (if override is requested)
- Authority level required: [1 / 2 / 3 / 4-no-override]
- Business justification: [specific, not general]
- Risk assessment: [severity if the finding is real and ships to production]
- Mitigation: [what controls reduce the risk until remediation]
- Remediation plan: [ticket number, owner, deadline]
- Blast radius if the finding is real: [from the Standard 3 assessment]

### Decision
- [ ] Fix the issue (no override needed)
- [ ] Override with documentation (Level 1-3, with all required artifacts)
- [ ] Escalate to human (issue exceeds agent capability)
- [ ] Cannot override (Level 4 — must fix before shipping)

### Documentation
Record this escalation in ESCALATION.md with:
- Date, gate name, finding, decision, authority, remediation plan
```
