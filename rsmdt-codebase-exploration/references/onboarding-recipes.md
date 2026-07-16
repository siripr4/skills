# Onboarding Recipes

Per-ecosystem detail for writing sections 3 (run locally), 5 (conventions), and 6 (CI/CD) of the Onboarding Guide. Read the section matching the repo's stack before writing those parts. The goal is always the same: turn what you find into a copy-pasteable recipe and an accurate CI story.

## Table of contents
- [Finding run commands & env setup](#finding-run-commands--env-setup) — per language
- [Reading CI/CD into a PR/merge story](#reading-cicd-into-a-prmerge-story) — per system
- [Where naming conventions get enforced](#where-naming-conventions-get-enforced)

---

## Finding run commands & env setup

For each entry point, a complete recipe = **prerequisites → install → configure → run**. Sources below, per ecosystem. Always prefer the command declared in the manifest/CI over one you infer.

### Node.js / TypeScript
- **Install:** `npm ci` (lockfile present) / `npm install`; `pnpm i`; `yarn`. Lockfile picks the manager (`package-lock.json`→npm, `pnpm-lock.yaml`→pnpm, `yarn.lock`→yarn).
- **Run:** `package.json` → `"scripts"` (`dev`, `start`, `build`, `test`). Report the actual script, e.g. `npm run dev`.
- **Configure:** `.env.example`/`.env.sample` → `cp .env.example .env`. Grep `process.env.` for required vars.
- **Prereqs:** `engines.node` in `package.json`, or `.nvmrc`/`.node-version`.

### Python
- **Install:** `pip install -r requirements.txt`; Poetry `poetry install`; Pipenv `pipenv install`; `pip install -e .` when `pyproject.toml`/`setup.py` defines the package. Always inside a venv (`python -m venv .venv && source .venv/bin/activate`).
- **Run:** console scripts in `pyproject.toml` `[project.scripts]` or `setup.py` `entry_points={"console_scripts": [...]}`; else `python -m <pkg>` or `python path/to/main.py`; framework servers: `uvicorn app:app`, `flask run`, `python manage.py runserver`.
- **Configure:** `.env` + `python-dotenv`/`pydantic-settings`; grep `os.environ`/`os.getenv`. Settings classes (pydantic `BaseSettings`) list required vars and their env names.
- **Prereqs:** `python_requires` in setup.py, `requires-python` in pyproject.toml, `.python-version`. Note native/system deps (JDK for PySpark, `libpq` for psycopg2, etc.).

### Go
- **Install/build:** `go mod download`, `go build ./...`. **Run:** `go run ./cmd/<name>` or the built binary; entry = `package main` + `func main()` (usually under `cmd/`). **Configure:** grep `os.Getenv`. **Prereqs:** `go` directive in `go.mod`.

### Rust
- **Build/run:** `cargo build`, `cargo run --bin <name>`. Binaries = `src/main.rs` and `[[bin]]` in `Cargo.toml`. **Configure:** grep `std::env::var`. **Prereqs:** `rust-version`/`edition` in `Cargo.toml`.

### JVM (Java/Kotlin)
- **Maven:** `mvn install`, run via `mvn spring-boot:run` or `java -jar target/*.jar`. **Gradle:** `./gradlew build`, `./gradlew bootRun` / `./gradlew run`. Entry = `public static void main` or Spring `@SpringBootApplication`. **Configure:** `application.properties`/`application.yml`, env overrides. **Prereqs:** JDK version in `pom.xml`/`build.gradle` or `.sdkmanrc`.

### Ruby
- **Install:** `bundle install`. **Run:** `bin/rails server`, `rackup`, `ruby bin/<name>`. **Configure:** `.env` + dotenv, `config/`. **Prereqs:** `.ruby-version`, `ruby` in Gemfile.

### Docker / Compose / Make (cross-cutting — often the real answer)
- **Docker:** `docker build -t app . && docker run app`; entry = `CMD`/`ENTRYPOINT`. **Compose:** `docker compose up`; each service's `command`/`ports`/`environment` is a runnable unit — often the *fastest* local path since it wires up dependencies (DBs, queues). **Make:** `Makefile` targets (`make setup`, `make run`, `make test`) are frequently the blessed commands — prefer them and report the target names.

### When it can't run locally
Flag with ⚠️ and explain. Common causes: cloud SDK credentials (AWS/Azure/GCP), managed services (hosted DB, search, queues) with no local emulator, licensed data, or platform-specific runtimes (e.g. Databricks/Spark cluster). Give the closest safe action — a dry-run/`--help`, a `ping`/health command, a unit-test subset, or a compose file that stubs the externals.

---

## Reading CI/CD into a PR/merge story

The beginner needs two narratives: **what runs on my PR** (gates I must pass) and **what happens when it merges to main** (does it deploy?). For each job, translate steps into plain outcomes ("runs the linter", "builds a wheel", "deploys to staging"), and call out **required checks**, **skipped/commented-out steps**, and **auto-deploy**.

### GitHub Actions (`.github/workflows/*.yml`)
- **Triggers:** `on:` — `pull_request` (branches filter) = the PR story; `push: branches: [main]` = the merge story. `workflow_dispatch` = manual.
- **Read:** each `jobs.<id>` → `steps`. Note `needs:` (ordering), matrix (multiple versions), `environment:` + `secrets` (deploy gates, may need approval).
- **Required checks:** branch protection isn't in the YAML — note "these jobs likely gate merge if branch protection requires them" and, if the repo is on GitHub, they can confirm in Settings → Branches.

### GitLab CI (`.gitlab-ci.yml`)
- **Stages:** `stages:` runs in order; each job's `stage:` places it. `rules:`/`only:`/`except:` decide PR (`merge_request_event`) vs `main`. `environment:` + `when: manual` = manual deploy gates.

### Azure Pipelines (`azure-pipelines.yml`)
- **Triggers:** `trigger:` = CI on push (list branches, e.g. `main`); `pr:` = validation on PRs. **Read:** `stages`/`jobs`/`steps`; `task:`/`bash:` steps are the work. `condition:` gates steps. Publishing steps (`PublishBuildArtifacts`, `ArchiveFiles`) = the artifact story; note where it deploys (or that deploy is a separate release pipeline not in this file).

### Jenkins (`Jenkinsfile`)
- `pipeline { stages { stage('…') } }`; `when {}` conditions branch behavior; `agent` = where it runs. Deploy stages often gated by `input` (manual approval).

### CircleCI (`.circleci/config.yml`)
- `workflows` wire `jobs` with `filters` (branches) and `requires` (order). Approval jobs (`type: approval`) gate deploys.

### Always surface these "gotchas"
- **Tests that don't actually run** (commented out, `continue-on-error`, `allow_failure`, `|| true`) — the beginner will *think* CI has their back when it doesn't.
- **Auto-deploy on merge** — a merge that ships to production is the scariest surprise; state it plainly.
- **Secrets/vars CI needs** that a fork won't have (PRs from forks may skip jobs).
- **Long/expensive jobs** and any manual-approval gate between merge and deploy.

---

## Where naming conventions get enforced

State conventions as a table (Element | Convention | Example | Enforced by). Prefer **enforced** rules — they're load-bearing; breaking them breaks the build or the code silently doesn't get picked up. Distinguish them from mere house style ("by convention only").

Sources, strongest first:
- **Loaders / discovery / routing** — the strongest kind: a runtime that globs files by prefix/suffix or scans decorators/annotations. Break it and your code simply won't load. Examples: a file-prefix task loader, `pytest` collecting `test_*.py`, Next.js file-based routing, Spring component scanning, `@Controller`/`@add_route`-style decorators. Grep the discovery/registration code to learn the exact rule.
- **Linters / formatters** — `.eslintrc*`, `.ruff.toml`/`.flake8`/`pyproject.toml [tool.ruff]`, `.prettierrc`, `.editorconfig`, `.pre-commit-config.yaml`, checkstyle. These are enforced *if* CI runs them (cross-check Phase 4).
- **Framework/build config** — path aliases, module boundaries, generated-code locations.
- **Repeated patterns in the tree** — infer from real filenames (`*.service.ts`, `*_test.go`, `Test*.java`, `taskd_*.py`). Always give a real example pulled from the repo, and mark it "by convention only" unless a tool enforces it.
