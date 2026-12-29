> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch12-migration-at-scale-with-ai-agents.md` lines 105–136 (commit 3cb6f9f), when the restructured book cut it from the text.

```markdown
# Phase Gate Checklist: [Phase Name] → [Next Phase]

## Pre-Conditions (all must be TRUE to proceed)
- [ ] Observation window completed: [N] days with no unresolved divergence outside the agreed lag/tolerance policy
- [ ] Data reconciliation: identities and critical fields agree at a common watermark under the phase's mismatch policy; counts alone are insufficient
- [ ] Feature flag: new path is serving [X]% of traffic via gradual rollout
- [ ] Phase-specific recovery rehearsed within [N] seconds: flag/code rollback only inside its tested compatibility and data-state horizon; approved restore or forward repair after contraction
- [ ] Performance baseline: p99 latency within [N]ms of old path

## Acceptance Criteria
- [ ] All SPEC.md acceptance criteria for this phase are met
- [ ] Adversarial review (REVIEW.md) completed with zero critical findings
- [ ] Integration tests passing against new path (not just old path)
- [ ] Monitoring dashboards show no error rate increase above baseline

## Containment and Recovery Triggers (any one = stop expansion)
- [ ] Error rate exceeds [X]% for [N] minutes
- [ ] Data divergence outside the agreed lag/tolerance policy at a common watermark
- [ ] Customer-reported issue attributable to migration
- [ ] Performance degradation exceeding [N]ms p99

Contain affected work and use the phase-specific recovery plan. Roll back only
while the tested compatibility and data-state conditions hold. Otherwise fence
writes, isolate and reconcile pending effects, then use approved restore or
forward repair. Allowed propagation lag stays under observation; it is not
itself a recovery trigger.

## Sign-Off
- [ ] Engineer: _____________ Date: _______
- [ ] Architect review (for cross-boundary migrations): _____________ Date: _______
```
