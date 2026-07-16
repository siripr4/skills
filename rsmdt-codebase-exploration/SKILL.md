---
name: codebase-exploration
description: Explore an unfamiliar repo and produce a hands-on onboarding guide a beginner can act on. Use when onboarding to a codebase, getting started with a new project, setting up a repo locally, understanding how to run something, tracing dependencies, or mapping architecture. Whenever the user is new to a repo and asks "how do I run this", "help me get started", "how is this set up", "what does CI do", or wants a getting-started/setup guide, use this skill — the output should let them set up the env, run every entry point, follow the naming conventions, and know what CI does on their PR, all without having to ask a teammate.
---

# Codebase Exploration → Onboarding Guide

The point of exploring a repo is rarely the exploration itself. Usually someone is **new to the repo and needs to get productive**: clone it, run it, make a change, open a PR. This skill turns an unfamiliar codebase into a **hands-on onboarding guide** written for that person.

The search patterns here are the *means*. The **Onboarding Guide** (see Output Format) is the *deliverable*. Everything you investigate should feed one of these four questions a beginner will hit in their first hour:

1. **How do I run it?** — every entry point, with copy-pasteable setup + run steps (or an honest reason it can't run locally).
2. **What are these dependencies and where are they used?** — key libraries cited to real code, not described in the abstract.
3. **What conventions do I follow?** — naming/file rules captured as a table so they can add code that fits in.
4. **What happens when I push?** — exactly what CI/CD does on a PR and on merge to main.

## When to Use

- **Onboarding / getting started** — a new joiner needs to run and understand the repo
- **"How do I run this locally?"** — env setup and run commands for each entry point
- **"What does CI do on my PR?"** — build/test/deploy expectations
- **Tracing dependencies** — what a library is for and where it's actually used
- **Architecture analysis** — mapping structure, boundaries, conventions

## Workflow

Work in phases. Orient broadly first, then dig for the four things the guide needs. Don't try to read everything — read *enough to write each section truthfully*, and cite real paths so the beginner can verify.

**Phase 0 — Orient (fast).** Read `README*`, `CLAUDE.md`, `CONTRIBUTING*`, `docs/`. List the top level. Identify language(s), package manager(s), and rough architecture. Treat docs as *claims* — verify high-impact ones (build/run/test commands especially) against the code, and flag mismatches. Stale "how to run" docs are the single most common thing that blocks a beginner.

**Phase 1 — Entry points & how to run each.** Find every way the system is started, then work out the full local recipe for each: prerequisites → install deps → configure → run. See `references/onboarding-recipes.md` for where run commands and env setup live per ecosystem.

**Phase 2 — Dependencies + usage sites.** From the manifest/lockfile, pick the dependencies that actually shape the codebase (not every transitive package). For each, grep for a representative import/use and record the `file:line`. A citation beats a description.

**Phase 3 — Naming & file conventions.** Infer the rules a contributor must follow to add code that fits: file naming, class/function patterns, directory layout, test placement. Prefer conventions that are *enforced* (by a linter, a loader, a router, a discovery mechanism) over ones that are merely common.

**Phase 4 — CI/CD.** Find the CI config and trace it into a PR story and a merge-to-main story. See `references/onboarding-recipes.md` for where CI configs live and how to read them.

Then **assemble the Onboarding Guide** using the Output Format below and **write it to a Markdown file outside the target repo** (see "Where to write it").

## Investigation Toolkit

Condensed patterns oriented to the four goals. `examples/exploration-patterns.md` has a fuller catalog for finding implementations, tracing data flow, and debugging.

```bash
# Orient
ls -la
ls -la README* CLAUDE.md CONTRIBUTING* docs/ Makefile 2>/dev/null
```

```
# Entry points — how execution begins
Glob: **/{main,index,app,server,cli,manage,__main__}.{py,ts,js,go,rs,java}
Grep: (if __name__ == .__main__.|func main\(|def main\()      # program mains
Grep: ("scripts"|entry_points|console_scripts|\[project.scripts\])  # declared commands
Glob: **/{Dockerfile,docker-compose*,Makefile,Procfile}        # container/orchestration entry
Grep: (app\.(get|post|put|delete)|@(app|router)\.(get|post)|@(Get|Post|Route))  # web routes

# How to run / configure (env setup)
Glob: **/{package.json,requirements*.txt,pyproject.toml,go.mod,Cargo.toml,pom.xml,build.gradle*,Gemfile}
Glob: **/{.env*,*.env,config*.{json,yaml,yml,toml}}            # config + example env files
Grep: (os\.environ|process\.env|System\.getenv|ENV\[)          # required env vars

# Dependency usage sites (Phase 2) — swap <lib> for the package
Grep: (import .*<lib>|from <lib>|require\(.<lib>|use <lib>)  output_mode: files_with_matches

# Naming conventions (Phase 3) — look for what enforces them
Glob: **/{.eslintrc*,.ruff.toml,.flake8,.pre-commit-config.yaml,.editorconfig}
Grep: (class|interface|func|def)\s+\w+          # sample real names to infer patterns

# CI/CD (Phase 4)
Glob: **/{.github/workflows/*.yml,.gitlab-ci.yml,azure-pipelines.yml,Jenkinsfile,.circleci/config.yml,bitbucket-pipelines.yml}
```

## Output Format: the Onboarding Guide

Produce this structure. Adapt headings to the repo, but keep all seven sections and the two **table** formats (deps, conventions) and the **numbered run steps** — those are the parts a beginner acts on directly.

### Where to write it

Write the finished guide to a **Markdown file outside the target repo**, then tell the user the exact path. Keeping it external matters: a file inside the repo shows up in `git status` and gets committed by accident, and the guide is a personal aid, not a project artifact — it shouldn't become something the team has to maintain.

- **Default location:** the repo's parent directory — `../<repo-name>-onboarding.md`. If your environment provides a scratch/temp directory, that's fine too.
- **Never write inside the repo** unless the user explicitly asks you to (e.g. they want it checked in as `docs/`).
- Don't silently overwrite an existing guide — if one is there, mention it and confirm or version the name.
- Rendering the file to the user inline as well is fine, but the file is the deliverable; lead with its path.

```markdown
# Onboarding Guide: <repo>

## 1. Orientation (read this first)
<2-4 sentences: what the repo does, the stack, the architecture in one breath.>

## 2. Prerequisites
- **Language/runtime:** <e.g. Python 3.10> — pinned in `<file:line>`
- **System deps:** <e.g. JDK for Spark, Postgres client> — needed because <why>
- **Accounts / secrets:** <what credentials exist, and which entry points need them>

## 3. Entry points — set up & run locally
<One block PER entry point. Each block is self-contained so the reader can jump to the one they need.>

### `<entry point>` — <what it does in a phrase>
```bash
# 1. Install dependencies
<exact command>
# 2. Configure
<env vars to set / files to copy, e.g. cp .env.example .env>
# 3. Run
<exact command>
```
**Needs:** <env vars / services / secrets>. ⚠️ <If it can't run fully locally, say so and why — e.g. "requires cloud credentials; runs against a live service.">

## 4. Key dependencies (with where they're used)
| Dependency | Why it's here | Seen in |
|---|---|---|
| `<lib>` | <one-line purpose> | `<file:line>` |

## 5. Naming & file conventions
| Element | Convention | Example | Enforced by / notes |
|---|---|---|---|
| <e.g. Task files> | `<pattern>` | `<real example from repo>` | <linter / loader / router / "by convention only"> |

## 6. CI/CD — what happens when you push
**System:** <GitHub Actions / Azure Pipelines / …> — config in `<file>`
**On a PR to `main`:**
1. <trigger → job → what each step does → pass/fail gate>
**On merge to `main`:**
1. <build → artifact → deploy target, and whether it's automatic or manual>
**Gotchas:** <required checks, skipped/absent tests, secrets CI needs, auto-deploy risk — the things that surprise a first-time contributor.>

## 7. Your first change — checklist
- [ ] <e.g. "Add a new task as `taskd_<name>.py` with `@add_route()`">
- [ ] <run the relevant entry point locally to confirm>
- [ ] <run tests / linter the CI will run>
- [ ] <open PR; expect checks X and Y>
```

## Principles

- **Write for someone with zero context.** Assume they don't know the jargon, the internal service names, or which commands are safe. Spell out steps; don't say "just run the usual build."
- **Cite, don't assert.** Every run command, dependency, and convention should trace to a real file (ideally `path:line`) you actually looked at. Beginners can't tell a confident guess from a fact — so don't guess.
- **Be honest about what won't run locally.** Cloud creds, licensed services, big datasets — flag these loudly with ⚠️ and give the closest thing they *can* do. A guide that pretends everything runs locally erodes trust the moment step 3 fails.
- **Enforced > common.** When stating a convention, prefer ones a tool or loader actually requires; note when something is "by convention only" so the reader knows what's load-bearing.
- **Verify docs, then use them.** README/CONTRIBUTING commands are a great starting point but frequently drift. Confirm against the manifest/CI before repeating them, and flag mismatches — a wrong setup command is worse than none.
- **Scope to the deliverable.** Don't read vendored/`node_modules`/generated dirs. Read enough to fill each section truthfully, then stop.

## References

- `references/onboarding-recipes.md` — per-ecosystem detail: where run commands & env setup live (npm/pip/poetry/go/cargo/gradle/Docker/Make), how to read each CI system into a PR/merge story, and where naming conventions get enforced. **Read the section for the repo's stack before writing sections 3 and 6.**
- `examples/exploration-patterns.md` — fuller Glob/Grep catalog for finding implementations, tracing data flow, and investigating bugs.
