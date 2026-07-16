# skills

A personal collection of [Claude Code](https://claude.com/claude-code) skills.

## Skills

### [`domain-model-discovery`](./domain-model-discovery)

Build a durable mental model of an unfamiliar codebase's **domain** — its business
concepts, entities, relationships, lifecycles, rules, and the *reasoning* behind how it's
shaped — by reverse-engineering it from the code itself. Acts as a Socratic sounding board
for a newcomer with no tribal knowledge: it recons the repo, proposes the model piece by
piece, stress-tests it with scenarios, and crystallizes the settled understanding into a
`DOMAIN-MODEL.md`, reconstructed ADRs (honestly separating *observed* from *inferred*, with
confidence levels), companion flow diagrams, and an actionable `OPEN-QUESTIONS.md`.

Code is treated as ground truth; external docs (Confluence, wikis) are hypotheses to verify
against it. Nothing is written into the repo being studied.

### [`rsmdt-codebase-exploration`](./rsmdt-codebase-exploration)

Explore an unfamiliar repo and turn it into a **hands-on onboarding guide a beginner can act
on**. Beyond mapping structure, it produces a runnable getting-started doc: step-by-step setup
and run instructions for *every* entry point (honest about what can't run locally), a
key-dependency table that cites the actual code using each library, naming/file conventions
captured as a table (flagging which are *enforced* vs. mere house style), and a CI/CD
walkthrough of exactly what happens on a PR and on merge to `main`.

The finished guide is written to a Markdown file **outside** the repo being studied, so it
never pollutes `git status` or gets committed by accident.

## Installing a skill

**Option A — from source:** copy the skill folder into your personal skills directory:

```bash
cp -R domain-model-discovery ~/.claude/skills/
```

**Option B — from the packaged `.skill` file:** install `domain-model-discovery.skill`
through Claude Code's skill installer.

Then invoke it in Claude Code with `/domain-model-discovery`, or just describe the task
("help me understand this repo") and it will trigger on its own.
