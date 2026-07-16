# Choosing Flow Diagrams for the Domain Model

This skill decides *what* to diagram and *why*. For authoring and rendering Mermaid (syntax,
CLI, export), use the **`creating-mermaid-diagrams`** skill — don't reproduce its syntax
references here.

A diagram earns its place when it makes a relationship or a flow clearer than prose can, and
when a *wrong* mental model would visibly break against it. A picture of something obvious is
clutter. Two rules of thumb:

- Every reconstructed ADR gets **one companion diagram** — the decision seen in motion.
- The domain model as a whole gets **one relationship diagram** so the newcomer can hold the
  entity map in their head.

## Pick the type from what you're showing

| You're showing… | Use | Why |
|---|---|---|
| An interaction across components over time (request path, event cascade, "who calls what when") | **Sequence diagram** | Time flows top-down; makes ordering, sync/async, and round-trips legible |
| Branching decision/control logic ("if lapsed → this path, else that") | **Flowchart** | Branches and merges are the point |
| The shape of the data model — entities and cardinality | **ER diagram** | Shows one-to-many / many-to-many and ownership at a glance |
| A single entity's lifecycle over its states | **State diagram** | Makes legal transitions — and illegal ones — explicit |

When a decision spans two of these (e.g. a lifecycle *and* the service calls that drive it),
prefer the one that carries the ADR's core surprise; add the second only if it pays for
itself.

## Small domain-grounded examples

These show the *intent* per type; get exact syntax from `creating-mermaid-diagrams`.

**Entity relationships (ER)** — the backbone diagram for `DOMAIN-MODEL.md`:

```mermaid
erDiagram
    ACCOUNT ||--o{ SUBSCRIPTION : has
    SUBSCRIPTION ||--|{ INVOICE : generates
    INVOICE ||--o{ LINE_ITEM : contains
```

**State diagram** — an entity lifecycle, ideal companion to a "lifecycle" ADR:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted
    Submitted --> Approved
    Submitted --> Rejected
    Approved --> Archived
```

**Sequence diagram** — a flow across components, ideal for a "how does X propagate" ADR:

```mermaid
sequenceDiagram
    Client->>OrderService: cancel(orderId)
    OrderService->>DB: soft-delete Order
    OrderService->>DB: hard-delete LineItems
    OrderService-->>Client: 204
```

**Flowchart** — branching business logic:

```mermaid
flowchart TD
    A[Subscription lapses] --> B{Within grace period?}
    B -->|yes| C[Keep access until period end]
    B -->|no| D[Revoke access immediately]
```

## Keep diagrams grounded

Like every other claim in this skill, a diagram is an assertion about the code and must be
traceable to it. Two ways to keep them honest:

- Label nodes/participants with the real domain terms and the code symbols they map to, so a
  reader can jump from the box to the file.
- If part of a flow is inferred rather than observed, mark that edge/step (a note, a dashed
  line) rather than drawing speculation as fact — the same observed-vs-inferred discipline
  that governs the ADRs.
