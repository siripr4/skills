# DOMAIN-MODEL.md Template

The living record of the shared understanding. It should let a *different* newcomer get
oriented in minutes, and let this newcomer come back in a month and reload their mental
model. Every term and rule is anchored to code so the doc can't silently rot away from
reality — an unanchored claim is exactly the kind of stale lore this skill exists to replace.

Fill only the sections the domain actually has. Better a short, true doc than a padded one.

```markdown
# Domain Model: <repo / bounded-context name>

_Reconstructed from code by <you>, <!-- date -->. Grounded in code; external docs noted where
used. Open questions live in OPEN-QUESTIONS.md._

## One-paragraph orientation
What this system is *about*, in plain language — the elevator answer to "what domain is
this?" Name the 3–5 concepts everything else hangs off of.

## Glossary (ubiquitous language)
Each term defined precisely and anchored to code. Note synonyms/overloads explicitly — they
are the #1 source of newcomer confusion.

| Term | Means | Anchored in | Notes / aliases |
|---|---|---|---|
| Account | The paying organization, not an individual login | `models/account.py:12` | NOT the same as `User`; a User belongs to an Account |
| Requisition | An open job to fill | `models/req.py:8` | Called "job" in the UI and in older docs |

## Entities & relationships
The core entities, what each owns, and how they relate. Include the relationship diagram
(see references/diagram-guide.md) and describe cardinality and ownership in words too.

- `Account` 1—* `Subscription` — an Account can hold several over time; only one active
  (`subscription.py:30` enforces via `is_active`)
- ...

<!-- embed or link the ER diagram: diagrams/domain-er.mmd -->

## Lifecycles
For entities that move through states, the states and legal transitions, anchored to where
transitions happen. Link the state diagram(s).

- `Invoice`: draft → sent → paid | void. Transition logic in `invoice_service.py:55–120`.

## Rules & invariants
The business rules the system assumes or enforces — and, importantly, which are actually
*enforced* vs. merely *assumed*. An assumed-but-unenforced invariant is a finding worth an
open question.

- (enforced) An Order must have ≥1 LineItem — checked in `order_service.py:20`.
- (assumed, NOT enforced) A Subscription's end date is after its start date — nothing in the
  DB or code prevents the reverse. → see OPEN-QUESTIONS.md

## Boundaries / bounded contexts
If the system splits into areas that own distinct concepts, name them and what each owns.
Note where the same word means different things across boundaries (e.g. "user" in `billing`
vs. `search`). Also record where the domain logic **leaves the repo** — external services,
black-box APIs, or other repos the code delegates to — and state plainly what a reader
*cannot* learn from this codebase alone (e.g. "the match threshold lives in service X").

## Decisions
Index of reconstructed ADRs (adr/), each with its confidence and a one-line summary. These
capture the "why is it like this?" moments.

- ADR-001 (Medium): Orders soft-deleted, LineItems hard-deleted
- ADR-002 (Low): Retry count fixed at 3 — reason unknown

## Sources
- Code: primary and authoritative for current behavior.
- External docs consulted: <list>, treated as hypotheses and verified against code.
```
