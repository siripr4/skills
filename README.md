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

## Installing a skill

**Option A — from source:** copy the skill folder into your personal skills directory:

```bash
cp -R domain-model-discovery ~/.claude/skills/
```

**Option B — from the packaged `.skill` file:** install `domain-model-discovery.skill`
through Claude Code's skill installer.

Then invoke it in Claude Code with `/domain-model-discovery`, or just describe the task
("help me understand this repo") and it will trigger on its own.
