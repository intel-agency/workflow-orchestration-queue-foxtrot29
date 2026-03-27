# Workflow Execution Plan: project-setup

**Generated:** 2026-03-27  
**Repository:** intel-agency/workflow-orchestration-queue-foxtrot29  
**Dynamic Workflow:** project-setup  
**Workflow Source:** [project-setup.md](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md)

---

## 1. Overview

### Workflow Summary

The `project-setup` dynamic workflow orchestrates the complete initialization of a new repository, from creating the initial branch and project structure to obtaining stakeholder approval and merging the setup PR. This workflow is designed to be self-bootstrapping—the system uses its own orchestration logic to configure its environment.

### Project Description

**workflow-orchestration-queue (OS-APOW)** is a headless agentic orchestration platform that transforms GitHub Issues into automated execution orders. The system moves AI from a passive co-pilot role to a background production service capable of multi-step, specification-driven task fulfillment without human intervention.

### Workflow Statistics

| Metric | Value |
|--------|-------|
| Total Main Assignments | 6 |
| Pre-script Events | 1 (create-workflow-plan) |
| Post-assignment Events | 2 (validate-assignment-completion, report-progress) |
| Post-script Events | 1 (apply orchestration:plan-approved) |
| Estimated Duration | 2-4 hours (depending on complexity) |

---

## 2. Project Context Summary

### Key Facts from Plan Documents

#### From Development Plan v4.2

- **Phase 0 (Seeding):** Manual clone of workflow-orchestration-queue-foxtrot29 template
- **Phase 1 (Sentinel MVP):** Persistent background service for task discovery and execution
- **Phase 2 (The Ear):** FastAPI webhook receiver for sub-second task ingestion
- **Phase 3 (Deep Orchestration):** Hierarchical decomposition and self-correction

**Guiding Principles:**
1. Script-First Integration ("The Bridge") — use existing devcontainer-opencode.sh
2. State Visibility & Transparency — "Markdown-as-a-Database" via GitHub labels
3. Self-Bootstrapping Evolution — system builds itself
4. Resiliency through Polling — polling-first, webhooks as optimization

#### From Implementation Specification v1.2

- **Primary Language:** Python 3.12+
- **Frameworks:** FastAPI, Uvicorn, Pydantic, HTTPX
- **Package Manager:** uv (Rust-based, fast dependency resolution)
- **Containerization:** Docker / DevContainers with network isolation
- **Architecture:** 4 pillars (Notifier, Queue, Sentinel, Worker)

**Key Requirements:**
- Secure webhook ingestion with HMAC validation
- Intelligent triaging of issue templates
- Resilient task polling with exponential backoff
- Concurrency control via assign-then-verify pattern
- Shell-bridge execution via devcontainer-opencode.sh

#### From Architecture Guide v3.2

- **ADR 07:** Standardized Shell-Bridge Execution (use scripts, not Docker SDK)
- **ADR 08:** Polling-First Resiliency Model (webhooks are optimization)
- **ADR 09:** Provider-Agnostic Interface Layer (ITaskQueue abstraction)

**State Machine Labels:**
- `agent:queued` — awaiting Sentinel
- `agent:in-progress` — claimed by Sentinel
- `agent:reconciling` — stale task recovery
- `agent:success` — workflow completed
- `agent:error` — technical failure

### Tech Stack Summary

| Category | Technology |
|----------|------------|
| Language | Python 3.12+ |
| Web Framework | FastAPI + Uvicorn |
| Data Validation | Pydantic |
| HTTP Client | HTTPX (async) |
| Package Manager | uv |
| Containerization | Docker / DevContainers |
| Shell Scripts | PowerShell Core (pwsh) / Bash |
| LLM Runtime | opencode CLI |

---

## 3. Assignment Execution Plan

### 3.1 init-existing-repository

**Goal:** Initialize the repository by creating the initial branch, importing labels and branch protection rules, creating a GitHub Project, renaming workspace files, and opening the setup PR.

**Acceptance Criteria:**
1. New branch created (`dynamic-workflow-project-setup`)
2. Branch protection ruleset imported from `.github/protected-branches_ruleset.json`
3. GitHub Project created and linked to repository
4. Project columns created: Not Started, In Progress, In Review, Done
5. Labels imported from `.github/.labels.json`
6. Workspace/devcontainer files renamed to match project name
7. PR created from branch to `main`

**Project-Specific Notes (OS-APOW):**
- Repository already exists as template clone; this is an existing repo, not new creation
- Branch name should be: `dynamic-workflow-project-setup`
- Devcontainer rename: `workflow-orchestration-queue-foxtrot29-devcontainer`
- Workspace rename: `workflow-orchestration-queue-foxtrot29.code-workspace`
- Labels include orchestration-specific labels (`agent:queued`, `agent:in-progress`, `orchestration:plan-approved`, etc.)

**Prerequisites:**
- GitHub authentication with scopes: `repo`, `project`, `read:project`, `read:user`, `user:email`
- `administration: write` scope for branch protection rulesets
- GitHub CLI (gh) installed and authenticated

**Dependencies:**
- None (first assignment)

**Risks:**
| Risk | Impact | Mitigation |
|------|--------|------------|
| Ruleset import fails due to permissions | High | Verify `administration: write` scope; use `GH_ORCHESTRATION_AGENT_TOKEN` |
| Project creation fails | Medium | Verify `project` scope; check org limits |
| Branch already exists | Low | Check for existing branch; use unique name |

---

### 3.2 create-app-plan

**Goal:** Create a comprehensive application plan documented as a GitHub Issue, including tech-stack documentation, architecture decisions, and milestone creation.

**Acceptance Criteria:**
1. Application template analyzed and understood
2. Project structure documented according to guidelines
3. Plan created using application-plan.md template
4. All phases and steps documented
5. Required components and dependencies planned
6. Technology stack and design principles followed
7. Mandatory requirements addressed (testing, docs, containerization)
8. All acceptance criteria from template addressed
9. Risks and mitigations identified
10. Application plan documented in GitHub Issue
11. Milestones created and linked
12. Issue added to GitHub Project
13. Issue assigned to appropriate milestone
14. Appropriate labels applied

**Project-Specific Notes (OS-APOW):**
- Plan documents already exist in `plan_docs/` directory (Development Plan, Implementation Spec, Architecture Guide)
- This assignment synthesizes existing plan docs into a unified issue
- Create `plan_docs/tech-stack.md` documenting Python/FastAPI/uv stack
- Create `plan_docs/architecture.md` documenting 4-pillar architecture
- Milestones should align with phases: Phase 0 (Seeding), Phase 1 (Sentinel), Phase 2 (Ear), Phase 3 (Deep Orchestration)
- **DO NOT create project files or write code** — planning only

**Prerequisites:**
- `init-existing-repository` completed
- Access to plan_docs/ directory contents

**Dependencies:**
- Requires branch from `init-existing-repository`

**Risks:**
| Risk | Impact | Mitigation |
|------|--------|------------|
| Plan documents inconsistent | Medium | Cross-reference all docs; flag discrepancies |
| Missing stakeholder input | Low | Document assumptions; request clarification |

---

### 3.3 create-project-structure

**Goal:** Create the actual project structure and scaffolding including solution files, Docker configuration, CI/CD workflows, and documentation structure.

**Acceptance Criteria:**
1. Solution/project structure created following tech stack
2. All required project files and directories established
3. Initial configuration files created
4. Basic CI/CD pipeline structure established
5. Documentation structure created
6. Development environment configured and validated
7. Initial commit made with complete scaffolding
8. Stakeholder approval obtained
9. Repository summary document created
10. All GitHub Actions pinned to commit SHAs

**Project-Specific Notes (OS-APOW):**
- **Python/uv project** (not .NET) — use `pyproject.toml` and `uv.lock`
- Directory structure per Implementation Spec:
  ```
  /
  ├── pyproject.toml
  ├── uv.lock
  ├── src/
  │   ├── notifier_service.py
  │   ├── orchestrator_sentinel.py
  │   ├── models/
  │   │   ├── work_item.py
  │   │   └── github_events.py
  │   └── queue/
  │       └── github_queue.py
  ├── scripts/
  │   ├── devcontainer-opencode.sh
  │   ├── gh-auth.ps1
  │   └── update-remote-indices.ps1
  ├── local_ai_instruction_modules/
  └── docs/
  ```
- Dockerfile must handle `uv pip install -e .` correctly (COPY src/ before install)
- docker-compose.yml healthchecks must use Python stdlib (not curl)
- All workflow actions MUST be pinned to commit SHAs

**Prerequisites:**
- `create-app-plan` completed
- Application plan documented in issue

**Dependencies:**
- Requires plan from `create-app-plan`
- Commits to branch from `init-existing-repository`

**Risks:**
| Risk | Impact | Mitigation |
|------|--------|------------|
| Dockerfile editable install fails | High | Ensure COPY src/ before pip install |
| Healthcheck fails (no curl) | Medium | Use Python urllib in healthcheck |
| Actions not pinned to SHA | High | Validate all workflow files |

---

### 3.4 create-agents-md-file

**Goal:** Create a comprehensive `AGENTS.md` file at the repository root providing AI coding agents with context and instructions for working on the project.

**Acceptance Criteria:**
1. `AGENTS.md` file exists at repository root
2. Contains project overview section
3. Contains setup/build/test commands (verified to work)
4. Contains code style and conventions section
5. Contains project structure section
6. Contains testing instructions
7. Contains PR/commit guidelines
8. Written in standard Markdown
9. Commands validated by running them
10. Committed and pushed to working branch
11. Stakeholder approval obtained

**Project-Specific Notes (OS-APOW):**
- Build command: `uv sync` or `uv pip install -e .`
- Test command: `uv run pytest` (or similar)
- Lint command: `uv run ruff check` or `uv run mypy`
- Key conventions:
  - Use async/await patterns
  - Follow Pydantic model patterns
  - Use httpx AsyncClient with connection pooling
  - Implement graceful shutdown (SIGTERM/SIGINT handling)
  - All secrets scrubbed before posting to GitHub
- Reference existing AGENTS.md in template as starting point

**Prerequisites:**
- `create-project-structure` completed
- Build/test tooling in place

**Dependencies:**
- Requires project structure from `create-project-structure`
- Commits to branch from `init-existing-repository`

**Risks:**
| Risk | Impact | Mitigation |
|------|--------|------------|
| Commands not yet functional | Medium | Document expected commands; note as TODO |
| Inconsistent with README | Low | Cross-reference and ensure consistency |

---

### 3.5 debrief-and-document

**Goal:** Perform comprehensive debriefing capturing key learnings, insights, and areas for improvement. Document findings in structured format.

**Acceptance Criteria:**
1. Detailed report created using structured template
2. Report documented in .md file format
3. All 12 required sections complete
4. All deviations from assignment documented
5. Report reviewed and approved by stakeholders
6. Report committed and pushed
7. Execution trace saved in repository

**Project-Specific Notes (OS-APOW):**
- Capture lessons learned about Python/uv setup
- Document any deviations from template expectations
- Record challenges with DevContainer configuration
- Flag any plan-impacting findings as ACTION ITEMS
- Save execution trace as `debrief-and-document/trace.md`

**Prerequisites:**
- All previous assignments completed

**Dependencies:**
- Requires completion of all main assignments

**Risks:**
| Risk | Impact | Mitigation |
|------|--------|------------|
| Missing context for lessons | Low | Review all assignment outputs before debrief |
| Stakeholder unavailable | Medium | Document and proceed; request async approval |

---

### 3.6 pr-approval-and-merge

**Goal:** Complete the full PR approval and merge process including resolving all PR comments, obtaining approval, merging, and closing associated issues.

**Acceptance Criteria:**
1. All CI/CD status checks pass
2. CI remediation loop executed (up to 3 attempts)
3. Code review delegated to `code-reviewer` subagent
4. Auto-reviewer comments waited for
5. PR comment protocol executed
6. All review comments resolved
7. Stakeholder approval obtained
8. Merge performed
9. Source branch deleted
10. Related issues closed
11. Run report updated

**Project-Specific Notes (OS-APOW):**
- PR number from `init-existing-repository` output
- This is an automated setup PR — self-approval by orchestrator is acceptable
- CI remediation loop MUST be executed if checks fail
- Use GraphQL mutations to resolve review threads
- Apply `orchestration:plan-approved` label after merge (via post-script-complete event)

**Prerequisites:**
- All previous assignments completed
- PR number available from `init-existing-repository`

**Dependencies:**
- Requires PR from `init-existing-repository`
- Requires all work committed to PR branch

**Risks:**
| Risk | Impact | Mitigation |
|------|--------|------------|
| CI checks fail | High | Execute remediation loop; fix within 3 attempts |
| Merge conflicts | Medium | Rebase onto main; resolve conflicts |
| Review threads unresolved | High | Use GraphQL verification; ensure empty unresolved threads |

---

## 4. Sequencing Diagram

```mermaid
flowchart TD
    subgraph Events["Pre-script Events"]
        E1[create-workflow-plan]
    end

    subgraph Main["Main Assignments"]
        A1[init-existing-repository]
        A2[create-app-plan]
        A3[create-project-structure]
        A4[create-agents-md-file]
        A5[debrief-and-document]
        A6[pr-approval-and-merge]
    end

    subgraph PostEvents["Post-assignment Events"]
        P1[validate-assignment-completion]
        P2[report-progress]
    end

    subgraph Final["Post-script Events"]
        F1[apply orchestration:plan-approved label]
    end

    E1 --> A1
    
    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> A5
    A5 --> A6
    
    A1 -.-> P1
    A2 -.-> P1
    A3 -.-> P1
    A4 -.-> P1
    A5 -.-> P1
    A6 -.-> P1
    
    P1 --> P2
    
    A6 --> F1

    style E1 fill:#e1f5fe
    style F1 fill:#c8e6c9
    style A6 fill:#fff9c4
```

### Execution Order

| Step | Assignment/Event | Type | Dependencies |
|------|------------------|------|--------------|
| 0 | create-workflow-plan | Pre-script | None |
| 1 | init-existing-repository | Main | Step 0 |
| 2 | validate-assignment-completion | Post-event | Step 1 |
| 3 | report-progress | Post-event | Step 2 |
| 4 | create-app-plan | Main | Step 1 |
| 5 | validate-assignment-completion | Post-event | Step 4 |
| 6 | report-progress | Post-event | Step 5 |
| 7 | create-project-structure | Main | Step 4 |
| 8 | validate-assignment-completion | Post-event | Step 7 |
| 9 | report-progress | Post-event | Step 8 |
| 10 | create-agents-md-file | Main | Step 7 |
| 11 | validate-assignment-completion | Post-event | Step 10 |
| 12 | report-progress | Post-event | Step 11 |
| 13 | debrief-and-document | Main | Step 10 |
| 14 | validate-assignment-completion | Post-event | Step 13 |
| 15 | report-progress | Post-event | Step 14 |
| 16 | pr-approval-and-merge | Main | Step 13 |
| 17 | validate-assignment-completion | Post-event | Step 16 |
| 18 | report-progress | Post-event | Step 17 |
| 19 | apply orchestration:plan-approved | Post-script | Step 16 |

---

## 5. Open Questions

The following items require stakeholder input before or during workflow execution:

### 5.1 Pre-execution Questions

| # | Question | Context | Needed By |
|---|----------|---------|-----------|
| 1 | Is `GH_ORCHESTRATION_AGENT_TOKEN` configured with `administration: write` scope? | Required for branch protection ruleset import | init-existing-repository |
| 2 | Should the GitHub Project use Board or another template? | Project creation step | init-existing-repository |
| 3 | Are there existing milestones that should be preserved/extended? | Milestone creation | create-app-plan |

### 5.2 During-execution Questions

| # | Question | Context | Needed By |
|---|----------|---------|-----------|
| 4 | Should Phase 0 (Seeding) be included as a milestone since it's already complete? | Milestone scope decision | create-app-plan |
| 5 | What is the preferred merge strategy (squash, rebase, merge)? | PR merge execution | pr-approval-and-merge |
| 6 | Who should be assigned as code reviewer for the setup PR? | Code review delegation | pr-approval-and-merge |

### 5.3 Post-execution Questions

| # | Question | Context | Needed By |
|---|----------|---------|-----------|
| 7 | Should the setup branch be preserved after merge for reference? | Branch cleanup | pr-approval-and-merge |
| 8 | Are there additional labels needed beyond `.github/.labels.json`? | Label management | post-merge |

---

## 6. Risk Register

### High-Priority Risks

| ID | Risk | Probability | Impact | Mitigation | Owner |
|----|------|-------------|--------|------------|-------|
| R1 | GitHub API rate limiting during polling setup | Medium | High | Use GitHub App tokens (5K req/hr); implement caching | Sentinel |
| R2 | CI remediation loop exceeds 3 attempts | Low | High | Escalate to orchestrator with structured failure report | Agent |
| R3 | Dockerfile editable install fails | Medium | High | Ensure COPY src/ before pip install command | Agent |
| R4 | Actions not pinned to commit SHAs | Medium | High | Validate all workflow files; use SHA lookup | Agent |

### Medium-Priority Risks

| ID | Risk | Probability | Impact | Mitigation | Owner |
|----|------|-------------|--------|------------|-------|
| R5 | Ruleset import fails due to permissions | Low | Medium | Verify administration:write scope | Agent |
| R6 | Healthcheck fails (no curl in base image) | Medium | Medium | Use Python stdlib urllib | Agent |
| R7 | Merge conflicts with main branch | Low | Medium | Rebase onto main before merge | Agent |

---

## 7. Success Criteria

The workflow is considered successful when:

1. ✅ All 6 main assignments complete without blocking errors
2. ✅ Setup PR merged to `main` branch
3. ✅ All CI checks pass (lint, scan, test)
4. ✅ `orchestration:plan-approved` label applied to plan issue
5. ✅ Debrief report committed with lessons learned
6. ✅ Setup branch deleted and related issues closed

---

## 8. References

- [Project Setup Workflow](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md)
- [init-existing-repository Assignment](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/init-existing-repository.md)
- [create-app-plan Assignment](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/create-app-plan.md)
- [create-project-structure Assignment](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/create-project-structure.md)
- [create-agents-md-file Assignment](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/create-agents-md-file.md)
- [debrief-and-document Assignment](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/debrief-and-document.md)
- [pr-approval-and-merge Assignment](https://github.com/nam20485/agent-instructions/blob/main/ai_instruction_modules/ai-workflow-assignments/pr-approval-and-merge.md)

---

*Plan generated by Planner agent as part of the `create-workflow-plan` assignment for the `project-setup` dynamic workflow.*
