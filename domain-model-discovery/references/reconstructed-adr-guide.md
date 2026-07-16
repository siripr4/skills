# Writing Reconstructed ADRs

A normal ADR (Architecture Decision Record) is written *by the people who made a decision*,
at the time they made it. A **reconstructed** ADR is different: you are a newcomer inferring,
after the fact, a decision you didn't witness, from code that may not explain itself. That
gap is the whole reason for the care below. The value of a reconstructed ADR is that it turns
a newcomer's "why on earth is it like this?" into a testable hypothesis with evidence — not
that it fills a compliance checkbox.

## When to write one

Write a reconstructed ADR only when a design choice clears all three bars:

1. **Non-obvious / surprising** — it made you or the user stop and ask "why this way?"
2. **Costly to reverse** — schema shapes, sync-vs-async boundaries, auth models, data
   ownership. Not "they used a for-loop here."
3. **A real alternative existed** — a reasonable engineer might plausibly have chosen
   differently. If there was only one sane option, there's no decision to record.

If it doesn't clear all three, it belongs in `DOMAIN-MODEL.md` as a plain fact, not an ADR.
Restraint matters: five sharp ADRs about the genuinely confusing choices are worth more to a
newcomer than thirty that document the obvious.

## The non-negotiable rule: separate observation from inference

You did not see this decision get made. So the record must never blur:

- **Observed** — what the code demonstrably does, each point anchored to `file:line`. A
  reader can independently verify every line of this section.
- **Inferred** — your reasoning about *why*, explicitly marked as a hypothesis, with a
  confidence level. This is where you're guessing; say so.
- **Open questions** — what would confirm the inference, phrased as a *concrete next action*: the
  specific file, external service/repo, git-history command, config, or person to check — not a vague
  "ask the team." A question a newcomer can act on beats one they can only worry about.

Inventing confident decision history is the worst thing this artifact can do: the newcomer
has no way to catch the error and will build their whole mental model on it. When unsure,
lower the confidence and widen the open questions — never sand off the uncertainty to make
the doc read cleanly.

## Confidence levels

- **High** — the code strongly implies the rationale, or a comment/commit/test states it.
  Multiple signals agree.
- **Medium** — a reasonable inference from the code, but alternative explanations survive.
- **Low** — a guess worth recording so someone can confirm or kill it. Most reconstructed
  rationale starts here until verified with a human.

## Template

```markdown
# ADR-<NNN> (reconstructed): <short decision title>

- **Status:** Reconstructed by <you>, <!-- date --> — NOT confirmed by the team
- **Confidence:** High | Medium | Low
- **Area:** <bounded context / module this concerns>

## Context (observed)
What the code does that raises the question. Anchor every claim:
- `billing/invoice.py:210` — invoices can still be edited after `sent_at` is set
- `billing/models.py:44` — `Invoice.status` has no `LOCKED` state

## Decision (observed)
The choice as it manifests in the code, stated plainly:
> Invoices remain mutable after being sent; there is no immutability enforcement.

## Rationale (inferred — confidence: Medium)
Best guess at *why*, clearly flagged as inference:
> Likely intentional: the `notes` field (`invoice.py:214`) looks meant for post-send
> corrections, suggesting mutability was a feature, not an oversight. But the absence of an
> audit trail (no `invoice_history` table) leaves room that this is simply unfinished.

## Alternatives that seem to have been rejected (inferred)
- Immutable invoices + credit-note corrections (common in finance systems)
- Locking all fields except `notes`

## Consequences (observed where possible, else inferred)
- (observed) No historical record of what an invoice said when sent — `grep` finds no
  versioning.
- (inferred) Downstream reports may not be reproducible if invoices change after the fact.

## Open questions
Each entry: the plain question, the `file:line` that raised it, and the concrete next step to answer
it (a file, an external service/repo, a git command, or a person).
- Is post-send editing intended, or leftover from a planned-but-dropped lock? (`invoice.py:210`)
  → `git log -p invoice.py` around `sent_at` for a reverted lock; if inconclusive, ask the billing owner.
- Is there an external audit system making in-app immutability unnecessary? (no `invoice_history` table found)
  → grep this repo for an audit/event publisher; if none, ask whether audit lives in another service.

## Companion diagram
`diagrams/adr-<NNN>-invoice-lifecycle.mmd` (state diagram)
```

## Worked example (abridged)

> **ADR-001 (reconstructed): Orders are soft-deleted, LineItems are hard-deleted**
> **Confidence: Medium**
> *Context (observed):* `orders.py:142` sets `deleted_at`; the delete endpoint never issues
> a SQL `DELETE` for orders. But `order_service.py:88` calls `session.delete(line_item)` in
> a loop — hard delete. *Decision (observed):* Orders are retained (soft delete) while their
> LineItems are physically removed. *Rationale (inferred, Medium):* Orders are probably kept
> for reporting/audit, while LineItems are treated as disposable detail. The asymmetry is
> surprising and looks deliberate rather than accidental. *Open question:* Does any report
> or export rely on a soft-deleted Order still having its LineItems? If so, this is a latent
> bug, not a decision.

Note how the surprising asymmetry — the exact thing that would confuse a newcomer — is
preserved as the point of the ADR, with the "is this a decision or a bug?" tension left open
rather than resolved by guesswork.
