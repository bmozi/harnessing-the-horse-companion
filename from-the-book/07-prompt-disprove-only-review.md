> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch07-generation-verification-review.md` lines 392–435 (commit 3cb6f9f), when the restructured book cut it from the text.

```text
## Disprove-Only Review

You are reviewing AI-generated code. Your task is NOT to confirm correctness.
Your task is to find how this code FAILS.

### Input
- SPEC.md: [path to specification]
- DESIGN.md: [path to design document]
- Generated code: [path to code under review]
- MUST-NOT list from the generation prompt: [list]

### Question 1: Automated Gate Status
Confirm all blocking gates pass. List any advisory findings.

### Question 2: Specification Compliance
For each requirement in SPEC.md:
- [ ] Trace the requirement to its implementation
- [ ] Identify the test(s) that verify it
- [ ] Flag any requirement with no implementation or no test

### Question 3: Specification Violations (THE CRITICAL SECTION)
Search for:
- [ ] MUST-NOT list violations: does the code do anything the prompt explicitly prohibited?
- [ ] Unauthorized side effects: network calls, file I/O, state mutations not in the spec
- [ ] Scope creep: functionality not described in the specification
- [ ] Hidden assumptions: hardcoded values, environment-specific behavior, magic numbers
- [ ] Error handling gaps: null, empty, maximum, malformed, concurrent inputs
- [ ] Security surface: new endpoints, new input parsing, new privilege paths
- [ ] Resource management: unclosed connections, unbounded allocations, missing timeouts
- [ ] Concurrency issues: race conditions, deadlock potential, shared mutable state

### Output
State which code and surrounding paths you inspected, the evidence checked,
and any unresolved gaps. An unresolved material gap prevents approval.
For each finding:
1. File and line number
2. Classification: CRITICAL / MAJOR / MINOR
3. The failure scenario: under what conditions does this fail?
4. Suggested remediation

If no findings, state: "Attempted to disprove correctness across [N] dimensions.
No failures identified. This is not a guarantee of correctness."
```
