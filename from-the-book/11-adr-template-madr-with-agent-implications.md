> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch09-architectural-stewardship.md` lines 260–298 (commit 3cb6f9f), when the restructured book cut it from the text.

```markdown
---
status: accepted
date: 2026-03-15
deciders: [@architecture-team, @payment-team]
consulted: [@security-team]
informed: [@oncall]
applies_to: [services/payment, services/orders]
---

# {ADR title}

## Context and Problem Statement

{2-4 sentences on the situation that forced this decision and the question it answers}

## Considered Options

* Option A: {brief description}
* Option B: {brief description}
* Option C: {brief description}

## Decision Outcome

Chosen option: "{Option X}", because {key reason}.

### Consequences

* Good: {positive consequences for the system or team}
* Bad: {trade-offs accepted by choosing this option}

## Pros and Cons of Each Option

{detailed comparison for archival reasoning; useful when revisiting the decision in 18 months}

## Agent Implications

{explicit constraints on future AI-generated code that interacts with this decision: what classes/modules/functions agents must use, what they must not introduce, what tests verify compliance, where the integration boundary sits}
```
