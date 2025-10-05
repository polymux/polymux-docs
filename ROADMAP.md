# Roadmap

## M0 — PoC (end-to-end happy path)

- Polymux Core
    - Configuration
        - JSON Schema for: polymux.yaml, repos.yaml, etc
        - Support `refs/<repo>` files (commit, branch) + loader
    - CLI
        - `init`: scaffold central repo structure
        - sync: write/update refs/<repo> locally (idempotent, atomic)
        - affected: compute impacted nodes from graph.yaml
        - workspace: sparse/partial checkout, profiles, symlinks/vendor
        - plan: print CI matrix from changed refs / git diff
        - Quality: structured logs (--json), exit codes, shell completions
- Git/GitHub
    - GitHub App / PAT config (least-privilege scopes)
    - Branch scheme `polymux/<source>/<branch>` creation & protection
    - Commit signing (optional) + conventional commit msg format
- CI
    - GitHub Actions
        - Source repo: "sync to central (PR-per-branch)" workflow
        - Auto-merge on source main push if checks pass
        - Central repo: on `pull_request` → run plan → build affected
    - Status checks
        - Required checks: polymux/plan, polymux/build, polymux/test
- Build System: minimal adapters
    - Node (npm/pnpm/yarn): simple "build/test" adapter
    - Java (Maven/Gradle): detect modules, run subset by path
- Docs (PoC)
    - README: quickstart (central + one source repo)
    - "Workflows with Polymux" page (PR-per-branch flow)
    - "Graph & Pins" basics
- Example Repos
    - central + app + lib-a showing affected-graph build

## M1 — Developer Experience & Robustness

- Workspace UX
    - Profiles
    - Cache dir .polymux/ (downloaded repos, tool shims)
    - Cross-platform: macOS/Linux/Windows path/link handling
    - Tooling bootstraps: Node, Java, Go (detect/install or verify)
    - Editor helpers: VS Code workspace, IntelliJ modules map
- Graph & Change Detection
    - Path-based rules + repo-to-repo edges
    - "From SHA A..B" diff support (PR head/base)
    - Output frontier & topological order; `--only-affected`
- Failure handling
    - Retries with backoff (API push/update)
    - Conflict resolution for central branch (rebase/update-on-conflict)
    - Dry-run modes for all mutating commands
- Security
    - Least-privilege token recipe + rotation doc
    - Secrets usage policy (no logs), redaction
    - Optional: CODEOWNERS on `refs/**`
- Observability
    - CLI metrics (opt-in): command timings, failure reasons
    - Trace IDs across source run ↔ central PR ↔ CI job
- Docs
    - "Getting Started" (source & central)
    - "CI Integration" (GH Actions templates)
    - "Configuration reference" (schema + examples)

## M2 — Ecosystem Integrations

- CI Providers
    - GitHub Actions: reusable workflow
    - CircleCI: Orb for plan/affected + checkout strategy
    - (Optional) GitLab template
- Build System Plugins
    - Maven/Gradle: lightweight "affected modules" plugin
    - pnpm/npm/yarn: workspace map + `--filter` guidance
    - Python (pip/uv): editable installs + path mapping
    - Go/Cargo/Bazel/NuGet: docs + thin adapters (TBD)
- Caching & Artifacts
    - CI cache keys per node (repo@commit)
    - Remote artifact handoff between nodes (e.g., libs → app)
- Policy
    - Require green central PR before source can merge (optional)
    - Auto-merge central PR after checks (configurable)

## M3 — Productization & Scale

- Performance
    - Repo mirror cache; shallow & sparse optimization
    - Parallel graph execution with limits
- Reliability
    - Idempotent Content API writes (If-Match sha)
    - Rate limit handling & retries
- Extensibility
    - Plugin hook points: `pre-plan`, `pre-build`, `post-build`
    - Config import/overrides (env/profiles)
- Migration
    - "Adopt polymux in an hour" guide
    - Monorepo <→ polyrepo interop patterns
- Release & Versioning
    - SemVer for CLI; schema version gates & migration tool
    - Backcompat policy & deprecation warnings
- Docs (Complete)
    - Monorepo vs Polyrepo vs Virtual Monorepo
    - Graph
    - Pins & Lockfile
    - Cache
    - Build system integration
    - CI integration
    - Configuration
    - Troubleshooting & FAQs
