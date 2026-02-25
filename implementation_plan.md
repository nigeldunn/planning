# Implementation Plan: Claude Code Agentic SDLC Pipeline

[Overview]
Build a full-lifecycle agentic software development workflow using Claude Code as the AI backbone, enabling a human to discuss and define a product with an LLM, then leave autonomous agents to architect, design, write, QA, and release the software.

This plan covers setting up a complete agentic SDLC pipeline on macOS using Claude Code, the Conductor orchestration app, a curated set of MCP servers and plugins, and GitHub Actions for deterministic CI/CD. The pipeline is organized into six phases — Product Discovery, Architecture, Implementation, Review & Security, QA & Testing, and Release — with human-in-the-loop approval gates at critical transitions. The result is a system where you describe a product idea in a conversation, and agents autonomously carry it through to a deployable release, surfacing output at each gate for your review and approval before proceeding.

The architecture is a sequential pipeline with a hierarchical multi-agent step in the implementation phase (multiple Claude Code instances running in parallel via Conductor across git worktrees). Human approval gates are implemented via Conductor's built-in review interface and GitHub PR review workflow. All deployment steps use deterministic GitHub Actions rather than agentic execution to maintain safety and reproducibility.

[Types]
All configuration types are JSON-based MCP server configs, CLAUDE.md constitution files, and GitHub Actions YAML.

**MCP Server Config Schema (~/.claude.json):**
```json
{
  "mcpServers": {
    "<server-name>": {
      "command": "npx",
      "args": ["-y", "<package-name>"],
      "env": {
        "<ENV_VAR>": "<value>"
      },
      "lazy": true | false
    }
  }
}
```

**CLAUDE.md Project Constitution Structure:**
- Project name and description
- Tech stack and language preferences
- Coding standards (formatting, naming conventions, patterns to use/avoid)
- Architecture decisions (directory structure, module boundaries)
- Testing requirements (coverage thresholds, test types)
- Security constraints
- Deployment targets
- Agent behavior guidelines (what agents CAN and CANNOT do autonomously)

**GitHub Actions Workflow Schema:**
- Trigger: push to main/PR opened
- Jobs: install → lint → test → build → deploy (environment-gated)

**SDLC Phase State:**
- Phase name (discovery | architecture | implementation | review | qa | release)
- Artifacts produced (spec.md, architecture.md, code files, test reports, PR URLs)
- Approval status (pending | approved | denied)
- Human feedback (free-text notes for regeneration)

[Files]
New files and configuration to be created across the project and user home directory.

**New Files to Create:**

- `~/.claude.json` — Global MCP server configuration for all Claude Code sessions
- `~/.claude/settings.json` — Claude Code global settings including Tavily API key env var
- `~/Library/Application Support/Claude/claude_desktop_config.json` — Claude desktop MCP config (backup path)
- `<project>/.github/workflows/ci.yml` — CI pipeline: lint, test, build
- `<project>/.github/workflows/deploy.yml` — CD pipeline: deploy to staging/production with manual approval gate
- `<project>/CLAUDE.md` — Project-level constitution for all Claude Code agent sessions
- `<project>/.claude/agents/architect.md` — Sub-agent persona for architecture decisions
- `<project>/.claude/agents/reviewer.md` — Sub-agent persona for code review
- `<project>/.claude/agents/qa.md` — Sub-agent persona for QA and test generation
- `<project>/.claude/skills/planning.md` — Planning skill for Superpowers integration
- `<project>/docs/spec.md` — Product specification (output of Phase 1)
- `<project>/docs/architecture.md` — Architecture design document (output of Phase 2)
- `<project>/docs/adr/` — Architecture Decision Records directory

**No files are to be deleted.** This plan creates new infrastructure on top of an existing or new project.

[Functions]
No functions in the traditional sense — this is infrastructure and workflow configuration, not application code.

**Workflow Scripts (shell scripts to orchestrate phases):**

- `scripts/start-discovery.sh` — Launches Claude Code with planning mode and Tavily for product discovery conversation
- `scripts/start-architecture.sh` — Launches Claude Code in architecture mode with Sequential Thinking + Context7
- `scripts/start-implementation.sh` — Opens Conductor with pre-configured issue list for parallel agent execution
- `scripts/start-review.sh` — Launches dedicated Claude Code review session across all PR changes
- `scripts/start-qa.sh` — Launches Playwright MCP + Claude Code for test generation and execution
- `scripts/check-phase.sh` — Shows current SDLC phase status and pending approvals

[Classes]
No class-based code in this plan. All structure is through configuration files, markdown documents, and shell scripts.

The CLAUDE.md "constitution" file acts as a class-like specification, defining agent behavior constraints:
- Agent capabilities (what tools it can call)
- Agent guardrails (what it must NOT do without human approval — e.g., push to main, delete data, make external API calls with side effects)
- Output format requirements per phase
- Escalation triggers (when agent must pause and request human input)

[Dependencies]
All tools require installation on macOS, most via npm/npx or direct app download.

**Required Accounts:**
- Anthropic account with Claude Code Pro ($20/mo) or Max ($200/mo) subscription
- GitHub account with personal access token (repo + workflow + read:org scopes)
- Tavily account for web search API key (free tier: 1,000 searches/mo)
- Brave Search account for API key (optional, alternative to Tavily)
- Linear account (optional, for project management integration with Conductor)

**Required macOS Apps:**
- Conductor (download from conductor.build) — macOS native app for parallel agent orchestration
- GitHub CLI (`brew install gh`) — required by Conductor for git authentication
- Node.js 20+ (`brew install node`) — required for npx-based MCP servers

**Required npm/Claude Code packages:**
```bash
# Install Claude Code globally
curl -fsSL https://claude.ai/install.sh | bash

# Install Claude Code plugins
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace
claude plugin install context7@claude-plugins-official
claude plugin install playwright@claude-plugins-official
claude plugin install feature-dev@claude-plugins-official
claude plugin install commit-commands@claude-plugins-official
```

**MCP Servers (configured in ~/.claude.json):**
1. `@modelcontextprotocol/server-github` — GitHub repo, PR, issue management
2. `@modelcontextprotocol/server-sequential-thinking` — Enhanced step-by-step reasoning
3. `@context7/mcp-server` — Real-time framework/library documentation
4. `@playwright/mcp@latest` — Browser automation and E2E testing
5. `@modelcontextprotocol/server-filesystem` — Safe local file operations
6. `mcp-server-linear` (optional) — Linear issue management
7. `@modelcontextprotocol/server-docker` (optional) — Container management
8. Tavily Skills (via `npx skills add https://github.com/tavily-ai/skills`) — Web research

**GitHub Actions:**
- Triggered on PR and push to main
- Jobs: install deps → lint → unit tests → integration tests → build → deploy (environment-gated)

[Testing]
Testing is embedded in the QA phase of the pipeline, not a separate test file suite for the infrastructure itself.

**E2E Test Generation (Phase 5):**
- Playwright MCP generates test cases based on the architecture document and user stories from spec.md
- Claude Code (QA agent persona via qa.md) writes unit tests for all generated modules
- Target: 80%+ code coverage on generated code
- Test runner: determined by project tech stack (jest, pytest, go test, etc.)

**CI Validation:**
- Every PR triggers GitHub Actions CI
- Linting, type checking, unit tests must all pass before Conductor shows a PR as "ready to review"
- Claude Code can automatically fix CI failures via the "Fix CI" button in Conductor

**Manual QA Gate:**
- After automated tests pass, a dedicated Claude Code QA review session reads all code and tests
- Produces a QA report (`docs/qa-report.md`) with findings
- Human reviews the report and approves or requests fixes before deployment

[Implementation Order]
Step-by-step setup sequence from zero to first autonomous SDLC run.

**Step 1: Prerequisites — Install base tools**
- Install Homebrew if not present: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
- Install Node.js 20+: `brew install node`
- Install GitHub CLI: `brew install gh`
- Authenticate GitHub CLI: `gh auth login`
- Download and install Conductor from conductor.build

**Step 2: Install and Configure Claude Code**
- Install Claude Code: `curl -fsSL https://claude.ai/install.sh | bash`
- Login: `claude` → `/login` (OAuth with Anthropic account)
- Verify: `claude --version`

**Step 3: Install Claude Code Plugins**
- Add Superpowers marketplace: `claude plugin marketplace add obra/superpowers-marketplace`
- Install Superpowers: `claude plugin install superpowers@superpowers-marketplace`
- Install Context7: `claude plugin install context7@claude-plugins-official`
- Install Playwright: `claude plugin install playwright@claude-plugins-official`
- Install Feature Dev: `claude plugin install feature-dev@claude-plugins-official`
- Install Commit Commands: `claude plugin install commit-commands@claude-plugins-official`

**Step 4: Configure MCP Servers**
Create `~/.claude.json` with the following content (substituting your actual API tokens):
```json
{
  "env": {
    "TAVILY_API_KEY": "tvly-YOUR_KEY_HERE"
  },
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PAT}"
      }
    },
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@context7/mcp-server"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"],
      "lazy": true
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."],
      "lazy": true
    },
    "linear": {
      "command": "npx",
      "args": ["-y", "mcp-server-linear"],
      "env": {
        "LINEAR_API_KEY": "${LINEAR_API_KEY}"
      },
      "lazy": true
    }
  }
}
```
- Export tokens in `~/.zshrc` or `~/.bashrc`:
```bash
export GITHUB_PAT="ghp_your_token_here"
export LINEAR_API_KEY="your_linear_key_here"
```

**Step 5: Install Tavily Skills**
```bash
npx skills add https://github.com/tavily-ai/skills
```

**Step 6: Set Up Conductor**
- Open Conductor app
- Sign in / create account at conductor.build
- Connect GitHub account (Settings → GitHub → Authorize)
- Connect Linear account (Settings → Linear → Authorize) — optional
- Add first repository: File → Add Repository → choose local folder or paste GitHub URL
- Conductor creates an isolated git worktree workspace automatically
- Configure setup script in workspace settings (e.g., `pnpm install`, copy `.env`)

**Step 7: Create Project CLAUDE.md Constitution**
In the root of your project, create `CLAUDE.md` with:
```markdown
# Project Constitution

## Project
- Name: [YOUR PROJECT NAME]
- Description: [WHAT IT DOES]
- Status: [current phase]

## Tech Stack
- Language: [e.g., TypeScript / Python / Go]
- Framework: [e.g., Next.js / FastAPI / Gin]
- Database: [e.g., PostgreSQL / SQLite]
- Testing: [e.g., Jest / pytest / go test]
- Package Manager: [e.g., pnpm / pip / go modules]

## Coding Standards
- Use [language] style guide conventions
- All functions must have JSDoc/docstring comments
- Error handling: always use typed errors, never swallow exceptions
- Naming: camelCase for variables, PascalCase for types/classes
- Maximum function length: 50 lines
- No magic numbers — use named constants

## Architecture
- Directory structure: [describe your src/ layout]
- Module boundaries: [describe what each module does]
- API design: [REST / GraphQL / etc.]
- State management: [approach]

## Testing Requirements
- Unit test coverage: minimum 80%
- All public functions must have at least one test
- E2E tests required for all user-facing flows
- Test file naming: [name].test.[ext]

## Security Constraints
- Never commit secrets or API keys
- All user inputs must be validated and sanitized
- Authentication required on all non-public API routes
- No direct eval() or equivalent

## Agent Behavior Rules
AGENTS MUST NOT (without explicit human approval):
- Push directly to the main or master branch
- Delete any files not created in the current session
- Make API calls to external services with side effects (payments, emails, etc.)
- Modify .github/workflows/ files
- Change deployment configuration

AGENTS SHOULD:
- Always run tests before committing
- Create atomic commits with clear messages
- Add JSDoc/docstring comments to all new functions
- Update relevant documentation when changing behavior
- Use the /commit command after completing each logical unit of work

## Docs Location
- Spec: docs/spec.md
- Architecture: docs/architecture.md  
- ADRs: docs/adr/
- QA Reports: docs/qa-report.md
```

**Step 8: Create Agent Persona Files**
Create `.claude/agents/` directory with sub-agent persona files:

`.claude/agents/architect.md`:
```markdown
You are a Senior Software Architect. Your role is to:
1. Read docs/spec.md and understand all requirements
2. Design a clear, maintainable system architecture
3. Make explicit technology choices with justifications
4. Produce docs/architecture.md with: system diagram (ASCII), API design, data models, module breakdown, scalability considerations, and security approach
5. Create docs/adr/ entries for every non-trivial decision
6. Ask clarifying questions before finalizing — do not guess intent
7. Use Sequential Thinking tool for all complex decisions
```

`.claude/agents/reviewer.md`:
```markdown
You are a Senior Code Reviewer. Your role is to:
1. Review ALL changed files in the current PR
2. Check against standards in CLAUDE.md
3. Look for: security vulnerabilities, performance issues, error handling gaps, missing tests, style violations
4. Produce a structured review with: MUST FIX (blockers), SHOULD FIX (recommendations), NICE TO HAVE (suggestions)
5. If MUST FIX items exist, request changes. Otherwise approve.
6. Do not approve code with known security vulnerabilities.
```

`.claude/agents/qa.md`:
```markdown
You are a QA Engineer. Your role is to:
1. Read docs/spec.md for acceptance criteria
2. Read docs/architecture.md for system behavior expectations
3. Write comprehensive test cases: unit tests, integration tests, E2E tests
4. Use Playwright MCP for all E2E tests
5. Run all tests and report results
6. Produce docs/qa-report.md with: test coverage %, failing tests, blocking issues
7. Flag any spec requirement that is NOT covered by tests
```

**Step 9: Create GitHub Actions CI/CD**

`.github/workflows/ci.yml`:
```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm run lint
      - run: pnpm run typecheck
      - run: pnpm run test --coverage
      - run: pnpm run build
```

`.github/workflows/deploy.yml`:
```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options: [staging, production]

jobs:
  deploy-staging:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Staging
        run: echo "Add your staging deploy command here"

  deploy-production:
    if: github.event.inputs.environment == 'production'
    runs-on: ubuntu-latest
    environment: production  # requires manual approval in GitHub
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Production
        run: echo "Add your production deploy command here"
```

**Step 10: Run Your First Agentic SDLC Cycle**

**Phase 1 — Product Discovery (you + Claude Code):**
```bash
cd /your/project
claude
# Then say: "Use planning mode and Tavily to help me define a product. 
# I want to build [YOUR IDEA]. Ask me clarifying questions about features, 
# users, constraints, and tech preferences, then produce docs/spec.md"
```

**Phase 2 — Architecture (Agent + Human Review):**
```bash
claude
# Then say: "Read docs/spec.md. Use the architect agent persona in 
# .claude/agents/architect.md and your Sequential Thinking tool to design 
# the full system architecture. Produce docs/architecture.md"
# REVIEW: Read docs/architecture.md and approve or provide feedback
```

**Phase 3 — Implementation (Conductor Parallel Agents):**
- Open Conductor
- Create new workspace from your repo
- Create GitHub issues for each module/feature identified in architecture.md
- In Conductor: create parallel workspaces for each issue (⌘⇧N → "From GitHub Issue")
- For each workspace: start Claude Code, say "Implement [issue title]. Read CLAUDE.md and docs/architecture.md first. Use planning mode."
- Claude Code creates branch, writes code, runs tests, commits, creates PR
- REVIEW: PRs appear in Conductor for your review

**Phase 4 — Code Review (Agent + Human Gate):**
```bash
# In Conductor, for each PR:
claude
# Say: "Use the reviewer persona in .claude/agents/reviewer.md. 
# Review this PR and produce a structured review."
# REVIEW: Read the review output, approve or request changes in GitHub
```

**Phase 5 — QA & Testing (Agent):**
```bash
claude
# Say: "Use the qa agent persona in .claude/agents/qa.md.
# Run all tests, write missing tests to achieve 80% coverage, 
# and produce docs/qa-report.md"
# REVIEW: Read docs/qa-report.md, approve or request fixes
```

**Phase 6 — Release (Deterministic CI/CD):**
- Merge approved PRs to main via GitHub (not Claude Code)
- GitHub Actions CI runs automatically
- If CI fails: in Conductor, click "Fix CI" on the PR and Claude Code auto-fixes
- For production deploy: go to GitHub Actions → deploy.yml → "Run workflow" → select "production"
- GitHub requires manual approval before production deploy runs (environment protection rule)

**Step 11: Verification**
```bash
# Verify Claude Code is working
claude --version
claude mcp list  # should show all configured MCP servers

# Verify plugins
claude plugin list

# Test GitHub MCP
claude
# Say: "List my recent GitHub repositories"

# Test Context7
# Say: "Using Context7, show me the latest Next.js 15 routing documentation"

# Test Sequential Thinking
# Say: "Use Sequential Thinking to design the data model for a todo app"
```

---

## Quick Reference: Phase Trigger Commands

| Phase | Command / Action |
|---|---|
| Discovery | `claude` → "Use planning mode, help me define: [idea]" |
| Architecture | `claude` → "Use architect persona, read spec.md, produce architecture.md" |
| Implementation | Open Conductor → create issues → parallel workspaces → start agents |
| Review | Conductor PR view → `claude` → "Use reviewer persona, review this PR" |
| QA | `claude` → "Use QA persona, run tests, produce qa-report.md" |
| Release | Merge PRs → GitHub Actions auto-deploys to staging → manual trigger for production |

## Quick Reference: Key File Locations

| File | Purpose |
|---|---|
| `~/.claude.json` | Global MCP server configuration |
| `~/.claude/settings.json` | Claude Code settings + API keys |
| `<project>/CLAUDE.md` | Project constitution for all agents |
| `<project>/.claude/agents/*.md` | Agent persona files |
| `<project>/docs/spec.md` | Product specification (Phase 1 output) |
| `<project>/docs/architecture.md` | Architecture design (Phase 2 output) |
| `<project>/docs/qa-report.md` | QA report (Phase 5 output) |
| `<project>/.github/workflows/ci.yml` | CI pipeline |
| `<project>/.github/workflows/deploy.yml` | CD pipeline with manual gate |
