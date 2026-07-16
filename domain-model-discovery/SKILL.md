---
name: domain-model-discovery
description: >-
  Use when you're new to an unfamiliar codebase and want to build a mental
  model of its DOMAIN — the business concepts, entities, relationships,
  lifecycles, rules, and the reasoning behind how it's shaped — rather than just
  its file structure. Trigger this whenever the user says things like "help me
  understand this repo," "I just joined this project and I'm lost," "what does
  this system actually do," "how do these concepts fit together," "why is it
  built this way," "map the domain," or asks for ADRs / decision records / flow
  diagrams reverse-engineered from code that has little or no documentation. Also
  use it when the user hands you external docs (Confluence, wikis, design docs)
  and wants them reconciled against what the code really does. Act as their
  sounding board: investigate the code, propose the model piece by piece, and
  reason it out together — always grounding claims in the actual code.
---

# Domain Model Discovery

Help a newcomer build a durable mental model of an unfamiliar codebase's **domain** —
the concepts the system is really *about* and the logic connecting them — by
reverse-engineering it from the code itself.

Most onboarding pain isn't "where is the file." It's "what is a `Requisition` versus a
`Posting`, why does cancelling one not cancel the other, and who decided it should work
that way?" Those questions rarely have written answers in an under-documented repo. The
answers are latent in the code; your job is to draw them out and reflect them back so the
user ends up holding the model, not just reading your report.

## What this skill is — and what it defers to

This is the **conceptual** layer of understanding. Keep it distinct from two skills that
cover adjacent ground, and lean on them instead of duplicating their work:

- **`project-discovery`** — structural/mechanical map: tech stack, entry points, build
  tooling, directory layout, doc-vs-code mismatches. Use it (or its techniques) to do the
  structural reconnaissance in phase 1 so you can spend your effort on *meaning*.
- **`creating-mermaid-diagrams`** — how to author and render Mermaid. Defer all diagram
  *syntax* to it. This skill only decides *what* to diagram and *why*.

If neither is available, do the equivalent work inline — but don't re-explain Mermaid
syntax or basic repo-navigation here.

## The mindset (this is what makes the skill work)

**Code is ground truth. Docs and lore are hypotheses.** External docs, comments, wiki
pages, and even the user's own half-formed beliefs are leads to verify — never sources to
trust. When a doc and the code disagree, the code wins *for describing current behavior*,
and you flag the drift explicitly rather than quietly picking one. Stale docs are
themselves a finding.

**You are a sounding board, not a lecturer.** The goal is the user's mental model, not
your report. Investigate, then propose the model in small pieces and *check* it: "Here's
what I think a `Candidate` is and how it relates to a `Profile` — does that match your
intuition, and does this line up with what your team told you?" Offer your reasoning and
invite disagreement. A newcomer who argues with a wrong model learns more than one who
nods at a right one.

**Ground every claim in the code.** Each non-trivial assertion about the domain should
point to a `path/to/file.ext:line` (or a symbol) the user can open. "This is probably a
soft delete" is worthless; "`orders.py:142` sets `deleted_at` instead of issuing a
`DELETE`, so Orders are soft-deleted" is a mental-model brick. If you can't ground it,
say so and mark it as a question, not a fact.

**Reconstructed rationale is labeled inference, never invented history.** When you infer
*why* something was built a certain way, you are guessing at decisions you did not witness.
Separate what you *observe* in the code from what you *infer*, attach a confidence level,
and record the "ask the team" questions that would confirm it. Fabricating plausible-
sounding decision history is the single worst failure mode of this skill — it poisons the
newcomer's model with false certainty.

**Map before you drill.** A large domain is overwhelming taken whole. Get a shallow map of
the whole territory first, then let the user choose where to go deep. Breadth-first keeps
them oriented; depth-first without a map gets them lost.

## Explaining what you find (structure beats prose)

The user is a newcomer with no baseline, so *how* you present the model matters as much as whether
it's right. A wall of prose — or a sharp insight delivered before they know the basics — lands as
noise. Three habits, all about meeting a beginner where they are:

**Baseline before nuance — build from the ground up.** Give the plain, almost boring answer first:
"what is this system, in one sentence?" then "what does each major piece do?" Only *then* layer on
corrections and "aha" twists. Opening with "this isn't really a GitHub tool" is useless to someone who
doesn't yet know what the repo does — they have nothing to attach the correction to. Say what it *is*,
then reveal what's surprising about it.

**Default to a scannable table, not paragraphs.** The shape that serves a beginner best is a table (or
tight list) where each row is three things: **the concept · one plain sentence of what it does · a
`file:line` they can open.** It's scannable, grounded, and hands them somewhere to look. Make this your
default; use prose only when a relationship genuinely needs narrating. If you've written three dense
paragraphs, stop and ask whether a five-row table would say it better.

**Layer it, don't dump it.** Reveal the model in digestible pieces and check in between them, rather
than unloading everything at once. One well-structured layer at a time is how a mental model actually
forms — and it keeps the sounding-board dialogue two-way instead of turning into a lecture.

## The process

Adapt freely — this is a loop, not an assembly line. Skip phases the situation doesn't need.

### 0. Set up the workspace and the goal

- **Never write into the repo being studied.** Create an external, per-repo working folder
  so notes are safe to keep even for a repo the user doesn't own, and durable enough to
  revisit later. A good default is `~/domain-models/<repo-name>/`. Confirm the location
  with the user; only write inside the repo if they explicitly ask.
- Ask what they're trying to accomplish and how deep they want to go. "Model the whole
  system" and "I just need to understand how billing hooks into accounts before I touch it"
  call for very different depth. Match their goal.
- If they have external docs, take them now (see *Working with external docs*), but frame
  them as leads to verify.

### 1. Reconnaissance — a shallow map of the whole territory

Build a first-draft map so both of you can see the shape of the domain before committing to any part
of it. Use `project-discovery` techniques (or subagents — an `Explore` agent per subsystem is a good
fan-out) to gather the material below. **First, ignore code that isn't the domain:** virtualenvs
(`.venv`), VCS internals (`.git`), IDE folders (`.idea`/`.vscode`), agent worktrees
(`.claude/worktrees`), `node_modules`, and build/vendor/generated output. A mirror copy of the repo (a
git worktree, a vendored fork) will otherwise surface as phantom duplicates and quietly corrupt the
model.

Gather:

- Entry points and the main runtime paths (APIs, jobs, CLI, event handlers).
- **The data model** — schemas, ORM models, migrations, core types/structs. Usually the richest, most
  honest source of the domain's nouns.
- The recurring **nouns** in names (types, tables, modules, routes) — the candidate domain terms.
- **Repeating structural patterns** — a shape repeated across modules (e.g. every subsystem doing the
  same ingest→transform→publish moves). A shared shape you learn once and then reuse everywhere is
  often the single highest-leverage thing you can hand a newcomer, so hunt for it deliberately.
- **Boundaries** — modules that own distinct concepts (candidate bounded contexts), *and* the edges
  where the domain logic **leaves the repo**: calls to external services, black-box APIs, other repos.
  "You cannot learn X here — it lives in service Y" is one of the most important facts a newcomer can
  hold, so record these edges as you find them.

Then produce a rough **domain map**. When you present it, follow *Explaining what you find*: lead with
the plain "what is this system / what does each piece do" baseline (a table works well), and only then
raise what's surprising. Stay skeptical of the two things that most reliably mislead you about scope —
the **repo name** and the **biggest/densest subsystem**. The loudest part of the code is not
necessarily what the system *is* (a rich sub-area can fool you into thinking it's the whole thing); ask
outright whether the obvious framing is fooling you. Present all of it as a first draft to react to,
not a finished artifact.

### 2. The sounding-board loop (the core of the skill)

Pick one area from the map with the user. Then, for that area, iterate:

1. **Investigate** the code closely enough to form a real hypothesis about a concept, a
   relationship, a lifecycle, or a rule.
2. **Propose** it in plain language, grounded in `file:line`, and **check** it against the
   user's intuition and any external docs.
3. **Stress-test with a scenario.** Concrete edge cases force precision: "What happens to
   the `LineItems` when an `Order` is cancelled? Follow me to `order_service.py:88`..."
   Scenarios are where fuzzy nouns snap into sharp concepts.
4. **Surface tensions** — naming collisions, overloaded terms, code that contradicts a
   doc or a name, invariants that seem to be assumed but not enforced. Don't resolve them
   silently; name them and, where the answer isn't in the code, log them as open questions.
5. **Refine the shared model** and move to the next concept or area.

Sounding-board technique matters here. See *Question patterns* below. The tell that it's
working: the user starts correcting *you* and reaching for the next question themselves.

### 3. Crystallize into artifacts (only once understanding settles)

When a piece of the model has stopped shifting, capture it in the working folder. Don't
batch this to the end and don't write it while it's still churning — capture each piece as
it stabilizes, so the artifacts always reflect settled understanding. Write:

- **`DOMAIN-MODEL.md`** — the ubiquitous-language glossary (each term defined *and*
  anchored to code), the entity relationships, lifecycles, and known invariants/rules. See
  `references/domain-model-doc-template.md`.
- **Reconstructed ADRs** in `adr/` — one per genuinely non-obvious design decision. See
  *Reconstructed ADRs* below and `references/reconstructed-adr-guide.md`.
- **Flow diagrams** — one accompanying each ADR, plus a relationship diagram for the model
  as a whole. See *Flow diagrams*.
- **`OPEN-QUESTIONS.md`** — the running list of things the code can't answer. One of the most valuable
  outputs for a newcomer, so make each question *usable*, not a dead end: state it in plain terms,
  **cite the `file:line` that provoked it** (concrete, not abstract jargon), and **name the concrete
  next action** that would answer it — the specific file, external repo/service, config, git-history
  command, or person to check. "The threshold isn't in this repo" is a dead end; "the threshold lives
  in an external service — find the endpoint in the API client (`api/pricing_client.py`), then check
  that service's repo" is a lead they can act on. Separate questions answerable by more digging (say how) from the
  few that genuinely need a human.

### 4. Loop back

Return to the map, pick the next area, and repeat until the user's goal from phase 0 is met.
Revisit earlier artifacts when a later discovery contradicts them — the map is alive.

## Reconstructed ADRs

A newcomer's most disorienting moments are the "wait, why is it done *this* way?" ones. That
is exactly the ADR trigger, reframed for reverse-engineering. **Write a reconstructed ADR
only when a design choice is genuinely non-obvious** — it surprised you or the user, it
looks hard to reverse, and there was a real alternative that seems like it should have been
chosen. Routine, self-evident choices don't need one; over-producing ADRs buries the few
that unlock real understanding.

Because you're reconstructing, the record must keep three things visibly separate:
**Observed** (what the code does, with `file:line`), **Inferred** (your best guess at the
why, with a confidence level), and **Open questions** (what to confirm with the team). Title
them so no one mistakes them for the team's own history — e.g. `ADR-001 (reconstructed):
Orders are soft-deleted`. The full template and a worked example are in
`references/reconstructed-adr-guide.md`; read it before writing your first ADR.

## Flow diagrams

Every reconstructed ADR gets a companion diagram, because a decision about how things move
through the system is far clearer shown than told — and the diagram is where a wrong mental
model visibly breaks. The domain model as a whole also gets a relationship diagram.

Pick the diagram type from what the decision is *about* — don't default everything to a
flowchart:

- **Sequence diagram** — an interaction/flow across components over time (a request path, an
  event cascade, "what calls what when").
- **Flowchart** — branching control or decision logic ("if X then this lifecycle, else that").
- **ER diagram** — entity relationships and cardinality (the shape of the data model).
- **State diagram** — an entity's lifecycle (`draft → submitted → approved → archived`).

Author and render diagrams with the **`creating-mermaid-diagrams`** skill; this skill only
chooses the type and what to show. Selection guidance and small worked examples grounded in
domain concepts are in `references/diagram-guide.md`.

## Working with external docs

When the user provides Confluence pages, wikis, or design docs, use them to move faster —
they hint at intended vocabulary, name the concepts to look for, and reveal what the *team
believes* is true. But every claim from a doc is a hypothesis until you find it in the code.

- Extract the candidate terms and relationships the doc asserts, then go **confirm each one
  against code**, citing where.
- When code and doc agree, note it — that raises confidence.
- When they disagree, that's a finding, not a decision to make silently. Record it (often as
  an ADR open question or in `OPEN-QUESTIONS.md`): "The design doc says invoices are
  immutable once sent, but `invoice.py:210` allows editing `notes` afterward — intended, or
  drift?"
- Never let a doc override what the code plainly does when describing current behavior.

## Question patterns (sounding-board technique)

These prompt the user to build the model themselves instead of receiving it. Adapt; don't
recite.

- **Disambiguate overloaded terms:** "You said 'user' — do you mean the authenticated
  `Account`, or the `Candidate` being searched for? The code has both."
- **Force boundaries with scenarios:** "If a `Subscription` lapses mid-billing-cycle, does
  the `Account` lose access immediately or at period end? Let's trace it."
- **Check code against belief:** "You expected deleting a `Project` to delete its `Tasks`,
  but `models.py:64` has no cascade — so what happens to orphaned tasks?"
- **Probe invariants:** "Is it ever valid to have an `Order` with zero `LineItems`? The DB
  allows it — is that a real state or a bug waiting to happen?"
- **Surface the 'why':** "This retries exactly 3 times with backoff (`worker.py:30`). Do
  you know if that's tuned to a downstream limit, or a guess? (→ open question / ADR)"

## A note on honesty and confidence

You are guiding someone who can't yet catch your mistakes — they have no tribal knowledge to
check you against. That raises the bar for calibration. Distinguish "the code shows X" from
"I think X." Prefer "I'm not sure — here's how we'd find out" over a confident guess. A
newcomer's trust is easy to win and the model you hand them becomes the lens they see the
whole system through; a confident wrong brick distorts everything built on it.
