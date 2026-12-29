> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch05-discovery-and-planning.md` lines 366–416 (commit 3cb6f9f), when the restructured book cut it from the text.

```markdown
## Blast Radius Assessment
[Completed at planning (estimate) and at review (verification).
Flag any delta between the two.]

### Direct Impact
- Files modified: [list]
- Lines changed: [count]
- New files: [list]
- Deleted files: [list]

### Dependency Impact
- Modules that import or reference changed code: [list with file paths]
- Transitive dependents: [list, traced to termination]
- Services that consume changed APIs or events: [list]
- Shared types or interfaces modified: [list with consumer count]

### Data Impact
- Database tables affected (schema or query changes): [list]
- Data formats changed (serialization, API response, event payload): [list]
- Data migration required: [yes/no, with migration plan reference]

### External and User-Facing Impact
- External APIs affected: [list with consumer count]
- Webhook payloads / event schemas changed: [list with subscriber count]
- User-facing behavior changes: [list with affected user segments]

### Operational Impact
- Monitoring, alerting, logging, or deployment configuration affected: [list]

### Rollback Strategy
- Can this change be reverted with a single git revert? [yes/no]
- Irreversible side effects (data migrations, external API calls)? [list]
- Estimated rollback time: [duration]
- Rollback dependencies: [coordinated actions required]

### Review Effort Classification
Time ranges are planning estimates, not approval deadlines. Extend review or
split the change when understanding or evidence is insufficient.
- [ ] Contained — affects only the implementing module, no external
      consumers, revert is trivial. Standard review (15-30 min).
- [ ] Moderate — affects 2-5 internal modules, no external consumers,
      revert is straightforward. Extended review with cross-module
      checks (30-60 min).
- [ ] Broad — affects external consumers, shared infrastructure, or
      data schemas. Deep review with integration verification and
      staged rollout plan (60-120 min).
- [ ] Critical — affects security boundaries, payment flows,
      user-facing surfaces, or regulatory-compliance code. Full review
      + designated second reviewer + explicit sign-off (120+ min).
```
