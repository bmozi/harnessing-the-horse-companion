> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch04-foundations.md` lines 282–415 (commit 3cb6f9f), when the restructured book cut it from the text.

## 4.3 Architecture as First-Class Artifact

### Mermaid Diagrams as Executable Context

Architecture diagrams in most organizations live in Confluence pages, Miro boards, and PowerPoint decks — created during design, presented in meetings, never updated again. Six months later the diagram shows four services and the system has seven; the synchronous call it shows between Service A and Service B became an event queue in sprint 14. The diagram is wrong the way an expired map is wrong: it describes a territory that no longer exists. This has always been a problem. In the agentic era, it becomes a crisis.


When an AI agent generates code, it makes decisions about module boundaries, data flows, integration points, and deployment topology. With no architecture context, it makes these decisions from training-data patterns — reasonable in general, wrong for your system: a direct HTTP call where a queue was required, an import across the strict boundary between `payments` and `notifications`. Architecture that exists only in someone's head is architecture the agent cannot respect.

The solution is architecture diagrams stored as code — Mermaid files (`.mmd`) checked into the repository and referenced from the context file. Mermaid is a text-based diagramming language that renders to SVG, and its critical advantage for agentic development is dual use: it renders as a visual diagram for human review, and it parses as structured text for AI consumption. The agent reads a Mermaid file and understands the system's structure, boundaries, and data flows as effectively as a human reads the rendered diagram.

Store Mermaid files in a `diagrams/` directory at the repository root. Reference them from the context file's Architecture Boundaries section. Update them in the same PR that changes the architecture they describe. Treat them as code, because that is what they are.

### The Four Minimum Diagrams

Every project using agentic development needs at minimum four diagrams, each serving a specific purpose in the agent's context:

**1. System Context Diagram**

Answers: "What is this system, and what does it interact with?" It shows the system as a single box surrounded by the external actors — users, other systems, third-party services — that interact with it.

```mermaid
graph TB
    User[Field Technician<br/>Mobile App]
    Admin[Operations Manager<br/>Web Portal]
    CRMHub[CRM Hub<br/>Internal Service]
    HubSpot[HubSpot<br/>CRM Platform]
    FieldRoutes[FieldRoutes<br/>Field Service Management]
    Genesys[Genesys<br/>Contact Center]

    User -->|REST API| CRMHub
    Admin -->|REST API| CRMHub
    CRMHub -->|REST API| HubSpot
    CRMHub -->|REST API| FieldRoutes
    CRMHub -->|WebSocket| Genesys
```

The system context diagram prevents the agent from treating external systems as internal modules (importing their types directly, calling their endpoints without an adapter layer) or creating external integrations the specification did not authorize.

**2. Component Diagram**

Answers: "What are the major pieces inside the system, and how do they relate?" It shows internal modules, their responsibilities, and the dependencies between them — the lines the agent must not cross.

```mermaid
graph TB
    subgraph "CRM Hub"
        Handlers[HTTP Handlers<br/>Request/Response]
        Domain[Domain Logic<br/>Business Rules]
        Ports[Port Interfaces<br/>Contracts]
        HubSpotAdapter[HubSpot Adapter]
        FieldRoutesAdapter[FieldRoutes Adapter]
        GenesysAdapter[Genesys Adapter]
        EventBus[Event Bus<br/>Internal Messaging]
    end

    Handlers --> Domain
    Domain --> Ports
    Ports -.->|implements| HubSpotAdapter
    Ports -.->|implements| FieldRoutesAdapter
    Ports -.->|implements| GenesysAdapter
    Domain --> EventBus
```

The component diagram prevents the agent from violating dependency direction (handlers importing from adapters, domain importing from infrastructure), creating circular dependencies, or placing code in the wrong module.

**3. Data Flow Diagram**

Answers: "How does data move through the system?" It traces key data entities from ingestion through processing to storage and output. Data flow violations are among the subtlest and most expensive defects in generated code.

```mermaid
sequenceDiagram
    participant WH as HubSpot Webhook
    participant H as Handler
    participant D as Domain
    participant DB as Database
    participant Q as Event Queue
    participant A as Adapter

    WH->>H: POST /webhooks/hubspot
    H->>H: Validate signature
    H->>D: Process event
    D->>DB: Check idempotency key
    alt New event
        D->>DB: Store event
        D->>Q: Publish domain event
        Q->>A: Route to adapters
        A->>A: Transform and forward
    else Duplicate event
        D->>H: Return 200 (already processed)
    end
```

The data flow diagram prevents the agent from short-circuiting the flow (writing directly to the database from a handler, skipping the idempotency check), creating data paths that bypass validation or authorization, or introducing transformations at the wrong layer.

**4. Deployment Diagram**

Answers: "How is this system deployed, and what are the runtime boundaries?" It shows containers, services, databases, queues, and the network topology connecting them.

```mermaid
graph TB
    subgraph "AWS VPC"
        subgraph "ECS Cluster"
            API[API Service<br/>2-4 instances]
            Worker[Worker Service<br/>1-2 instances]
        end
        RDS[(PostgreSQL<br/>RDS)]
        SQS[Event Queue<br/>SQS]
        Redis[Cache<br/>ElastiCache]
    end

    LB[Application Load Balancer] --> API
    API --> RDS
    API --> Redis
    API --> SQS
    SQS --> Worker
    Worker --> RDS
```

The deployment diagram prevents the agent from assuming co-located services (shared filesystem, shared memory), making synchronous calls where the topology requires asynchronous communication, or ignoring operational constraints — connection pools, timeout budgets, scaling characteristics — that the topology imposes.

### Maintaining Architecture Diagrams

Diagrams, like context files, are only valuable when they reflect reality, and the maintenance discipline is identical: every PR that changes the architecture updates the affected diagrams. Add a checklist item to your PR template:

```markdown
## Architecture Impact
- [ ] This change does not affect system boundaries, components, data
      flows, or deployment topology
- [ ] This change affects: [list affected diagrams]
  - [ ] Diagrams updated in this PR
  - [ ] Context file updated if architecture boundaries changed
```

This gate costs thirty seconds for most PRs. For the PRs that do change the architecture, it keeps the diagrams current. Without it, diagrams drift from reality within weeks — and drifted diagrams actively misinform the agent.
