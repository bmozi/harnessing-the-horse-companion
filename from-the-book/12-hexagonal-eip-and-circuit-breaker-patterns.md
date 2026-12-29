> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch11-integration-patterns-for-agent-system-boundaries.md` lines 62–191 (commit 3cb6f9f), when the restructured book cut it from the text.

## 11.2 The Hexagonal Architecture in Agentic Systems

### Cockburn (2005): Ports and Adapters

Hexagonal Architecture — Ports and Adapters — was introduced by Alistair Cockburn in 2005, first documented on the Portland Pattern Repository wiki and Cockburn's own site, with a book-length treatment by Cockburn and Juan Manuel Garrido de Paz in 2024. The intent: let an application be driven equally by users, programs, tests, or scripts, and be developed in isolation from its runtime devices and databases. The hexagon is the core business logic; a port is an entry or exit point defined in the application's own terms; an adapter implements a port for a specific external technology. Primary adapters drive the application (a REST controller); secondary adapters are driven by it (a database client).

### Application: Agent-Facing Ports vs. System-Facing Adapters

Hexagonal Architecture answers two problems that plague AI-generated integrations.

*The vendor swap problem.* Agent-generated code that references HubSpot's `crm/v3/objects/contacts` endpoint throughout the business logic makes a vendor swap a business-logic rewrite. With a port defined in the application's terms — "create a contact with these properties" — the HubSpot adapter translates to HubSpot's API, a Salesforce adapter would translate to a different one, and the hexagon does not change. This is the central design choice in the Fieldstone CRM Hub: the CRM port is named generically (`CRMPort`, not `HubSpotPort`) and defined by what the Hub needs, not what HubSpot offers. Every agent session generates code against the port, which is stable; the adapter absorbs the vendor specificity the agent should never need to know.

*The testability problem.* Code that calls the vendor directly is testable only through fragile HTTP mocks or a slow, rate-limited, non-deterministic sandbox. Code that calls the port is testable against an in-memory test adapter, and the agent can generate implementation and tests together without access to the external system.

In a hexagonal system that agents both produce code for and consume as a tool, four adapter categories emerge: *human-facing primary adapters* (REST APIs, UIs, CLIs); *agent-facing primary adapters* (MCP servers and tool APIs, designed for machine consumption — Chapter 13 covers their design); *system-facing secondary adapters* (database clients, message bus publishers); and *vendor-facing secondary adapters* (the ACL-implementing adapters where the corruption of Section 11.1 is contained).

The discipline for agentic development is that agent-generated code targets ports, never adapters. An agent generating business logic should not know whether persistence is PostgreSQL or DynamoDB; an agent generating a workflow should not know whether the bus is Azure Service Bus or Kafka. The port defines the contract; the adapter implements it for a technology; generated business logic survives infrastructure changes without modification (see Figure 11.1).

![Figure 11.1: The hexagonal core behind its CRM port, with the HubSpot adapter as the Anti-Corruption Layer; notice that the vendor's typo, legacy alias, and mismatched vocabulary are translated at the adapter, with tests needed to verify the boundary.](figures/png/fig-11-01-acl-boundary.png)

**Extended description:** Business logic speaks domain terms through CRMPort. A HubSpot adapter translates those terms into vendor property names and lifecycle values before communicating with HubSpot. The boundary localizes translation; adapter tests must still establish that the mapping is correct and does not leak vendor assumptions into the domain.

**Concrete Example: CRM Port and Adapter**

The following TypeScript interfaces illustrate the port-adapter separation in the CRM Hub. The port is defined in domain terms; the adapter translates to vendor wire-format. Agent-generated business logic imports the port, never the adapter.

```typescript
// ports/crm.port.ts — the contract agents code against
export interface CRMPort {
  createContact(contact: DomainContact): Promise<ContactResult>;
  findContact(criteria: ContactQuery): Promise<DomainContact | null>;
  updateContact(id: string, patch: Partial<DomainContact>): Promise<ContactResult>;
}

export interface DomainContact {
  firstName: string;
  lastName: string;
  email: string;
  phone?: string;
  source: 'web' | 'phone' | 'referral';
}

// adapters/hubspot.adapter.ts — vendor-specific translation
export class HubSpotAdapter implements CRMPort {
  async createContact(contact: DomainContact): Promise<ContactResult> {
    // Translate domain model to HubSpot wire-format
    const hubspotPayload = {
      properties: {
        firstname: contact.firstName,     // HubSpot uses lowercase
        lastname: contact.lastName,
        email: contact.email,
        phone: contact.phone ?? '',
        lead_source: contact.source,      // HubSpot custom property
      },
    };
    const response = await this.client.post('/crm/v3/objects/contacts', hubspotPayload);
    return { id: response.id, success: true };
  }
  // ... findContact, updateContact follow the same translation pattern
}

// adapters/test.adapter.ts — in-memory adapter for agent-generated tests
export class InMemoryCRMAdapter implements CRMPort {
  private contacts: Map<string, DomainContact> = new Map();
  async createContact(contact: DomainContact): Promise<ContactResult> {
    const id = crypto.randomUUID();
    this.contacts.set(id, contact);
    return { id, success: true };
  }
  // ... no network calls or vendor dependency; inject an ID factory
  // when tests need deterministic identifiers
}
```

The structural property that matters: an agent generating a new contact-creating workflow imports `CRMPort` and codes against `DomainContact`. It never sees `firstname` vs. `firstName`, never encounters HubSpot's property naming, and never generates code that breaks when the vendor changes. The adapter is a containment boundary for vendor specificity.

---

## 11.3 Enterprise Integration Patterns in Agent Pipelines

*Enterprise Integration Patterns* by Gregor Hohpe and Bobby Woolf (Addison-Wesley, 2003, ISBN 978-0321200686) remains the canonical catalog of messaging patterns for distributed systems. Four patterns from it carry specific weight in agentic development.

**Message Bus: Decoupling Agent-Generated Components**

The Message Bus connects systems through shared messaging infrastructure, decoupling senders from receivers. In agentic development it is the integration backbone between independently-generated components: Component A publishes "contact created"; Component B subscribes and acts; neither references the other, and neither needs to be in the other's context window during generation. This decoupling is valuable in any system but structurally necessary under the session isolation of Standard 2 (Chapter 5) — each agent session generates code scoped to a single task, and the bus is how those independently-scoped tasks compose into a system.

**Idempotent Receiver: Handling At-Least-Once in Agent Workflows**

The Idempotent Receiver (Hohpe & Woolf, Chapter 10) ensures a message can be processed multiple times without duplicate side effects. Idempotency is a constraint, not an instruction — precisely the kind of requirement the optimization principle predicts agents will omit — so it must be specified in the acceptance criteria (Standard 1, Chapter 5) and checked in review (Standard 7, Chapter 7). Three implementations serve different contexts: naturally idempotent operations (setting a field to a value) need no mechanism; deduplication against a store of processed message identifiers is the common choice for webhook handlers; versioning (apply only if the version matches the expected next value) suits ordered event streams. The Stripe-style variant — deduplication plus a cached copy of the original response, returned verbatim on a duplicate — matters for vendor-facing APIs because the vendor cannot distinguish an original response from a retry. The Fieldstone CRM Hub's composite-key idempotency store implements it, following Brandur Leach's canonical guide ("Implementing Stripe-like idempotency keys in Postgres," brandur.org, 2017).

**Dead Letter Channel: When Generated Handlers Meet Unanticipated Messages**

The Dead Letter Channel gives unprocessable messages a destination instead of letting them block the queue. For agent-generated handlers it serves an additional purpose: it captures the failure modes the generating session did not anticipate — the type mismatch, the unexpected null, the unknown payload version. The operational discipline is to treat dead-letter contents as test cases. Every message there represents a scenario the specification did not cover; the fix is to update the specification and regenerate the handler, not to patch the message.

**Content-Based Router: Directing Agent Work**

The Content-Based Router inspects a message and routes it by content. In multi-agent orchestration it is the dispatcher: a coordinator reads a work item's metadata (risk level, module, required expertise) and routes it to the appropriate track — Full for new features and high-risk or boundary changes, Standard for known contained fixes and enhancements, and Hotfix only for contained reversible production emergencies within Chapter 4's eligibility limits. The value is the separation of routing from processing, letting each evolve independently.

---

At a busy lunch counter, how many times would you call a kitchen that stopped
answering before you stopped taking new orders for it? A *circuit breaker*
does something similar for a service. After enough trouble it lets calls fail
quickly. The customer still needs a useful answer. Write the words you’re
willing to put on the screen while the kitchen is unavailable.

## 11.4 The Circuit Breaker for Agent-Vendor Interactions

### Nygard (2007): Release It!

The Circuit Breaker was codified by Michael Nygard in *Release It! Design and Deploy Production-Ready Software* (Pragmatic Bookshelf, 2007, ISBN 978-0978739218), with a complementary write-up by Martin Fowler on his bliki in 2014. When failures exceed a threshold, the breaker trips and subsequent calls fail fast, giving the downstream time to recover. Three states: Closed (normal operation, failures tracked), Open (fail fast), Half-Open (after a cool-down, test calls probe for recovery).

### Application: Rate Budgets and the Centrifuge Pattern

Agent-generated components calling vendor APIs operate at a trust boundary — a point where your code interacts with a system you do not control — and they create a specific failure mode the breaker addresses: the retry storm. A component that retries transient failures without understanding the vendor's rate limits consumes the shared rate budget, triggers 429 responses, and degrades every other component on the same vendor account. A generated synchronization job will process records as fast as it can — one API call per record, in a tight loop — because throughput is the instruction and the shared quota is the constraint. This is the optimization principle at its most expensive.

The Fieldstone CRM Hub applies the breaker at two boundaries. At the vendor boundary, the HubSpot adapter's HTTP client tracks recent failures; if more than 50% of the last 20 calls return 5xx, the breaker opens, workflow steps fail fast and reschedule with backoff, and after 30 seconds the breaker goes half-open. At the publisher boundary, the Hub implements the inverse: when a source's queue depth exceeds threshold, it emits a backpressure signal publishers can subscribe to. This is the Centrifuge pattern (Segment, 2018) — per-source virtual queues with isolated rate budgets.

The Centrifuge addresses what the basic breaker does not: fair allocation across multiple sources sharing a rate-limited downstream. HubSpot applies private-app burst limits by account tier — Professional and Enterprise accounts are documented at 190 requests per 10 seconds as of August 2026 — which means the quota is still a shared operational constraint the architecture must respect. Without the Centrifuge, one misbehaving source can exhaust the rate budget for every integration. With it, each source gets its own token bucket with steady-rate and burst parameters, and one source's exhaustion affects no one else — the blast radius of a misbehaving integration is contained to that integration.

Both patterns externalize the operational constraint from the generated code into the infrastructure — the hexagonal principle applied to operations. The port says "call the vendor"; the adapter decides how, with rate limiting, circuit breaking, and backpressure included. The generated code does not need to know about rate limits because the architecture handles them.

---

Go back to the two slips. Suppose you save the new address and then the lights
go out before you can tell the warehouse. The *transactional outbox* keeps a
note to notify the warehouse in the same saved change as the address. Either
both are recorded or neither is. Someone still has to deliver the note. What
if that person delivers it twice? Now you know why the warehouse still needs
the receipt number.
