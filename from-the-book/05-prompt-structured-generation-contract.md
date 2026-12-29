> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch07-generation-verification-review.md` lines 129–185 (commit 3cb6f9f), when the restructured book cut it from the text.

```markdown
## Task
[One-sentence description of what to implement]

## Functional Requirements
- [ ] [Testable requirement 1]
- [ ] [Testable requirement 2]
- [ ] [Testable requirement 3]

## Constraints

### Interface
- Implement the interface defined in [file:line]
- Accept inputs as: [type definitions]
- Return outputs as: [type definitions]
- Error responses must follow [RFC 9457 / project error contract]

### Dependencies
- ALLOWED: [list of approved packages with version constraints]
- MUST-NOT introduce: [list of prohibited packages]
- MUST-NOT add new dependencies without documenting the rationale in IMPL_NOTES.md

### Patterns
- Follow [Hexagonal Architecture / Repository Pattern / etc.] as established in [reference file]
- Place business logic in [domain layer path]
- Place infrastructure concerns in [adapter layer path]

### Security
- All user input must be validated at the [boundary layer] before reaching domain logic
- [Specific auth/authz requirements]
- No secrets in source; use [environment variable / vault reference pattern]

### Performance
- Response latency budget: [Xms at p99]
- Memory allocation budget: [limit]

## MUST-NOT List
- MUST-NOT modify files outside [scope boundary]
- MUST-NOT change existing public API signatures
- MUST-NOT add global state or singletons
- MUST-NOT bypass the [error handling / logging / auth] middleware
- MUST-NOT use [specific anti-patterns relevant to context]

## Output Format
- Place implementation in: [directory path]
- Place tests in: [directory path]
- Include: unit tests for all public methods, integration test for the happy path
- Update IMPL_NOTES.md with: what you built, what tradeoffs you made, what you were uncertain about

## Review Criteria
The reviewer will evaluate:
1. Does the implementation satisfy every functional requirement?
2. Does it violate any constraint or MUST-NOT item?
3. Are edge cases (empty input, max-size input, concurrent access, network failure) handled?
4. Is the error handling consistent with the project's error contract?
5. Do the tests actually verify the requirements (not just exercise the code)?
```
