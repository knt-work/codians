# The Codians

> **Five minds. One codebase. Zero drift.**

**The Codians** is a repository-scoped Spec-Driven Development (SDD) agent team designed for Codex.

Each agent has one clear responsibility. Together, they help move a feature from an initial idea to an approved implementation without allowing requirements, UX decisions, architecture, code, and tests to drift apart.

<img width="1672" height="941" alt="ChatGPT Image Jul 30, 2026, 09_52_58 PM" src="https://github.com/user-attachments/assets/90b00edc-e5df-44d9-89c0-9c47f7cc9f5d" />


---

## Agent Team

| Agent | Role | Primary Responsibility | Invocation |
|---|---|---|---|
| **Orion** | Spec Architect | Creates and maintains specifications, tasks, and test specifications | `$orion` |
| **Lyra** | UX Designer | Clarifies UX decisions and updates UX-related specification content | `$lyra` |
| **Vega** | Solution Architect | Provides read-only technical and architecture recommendations | `$vega` |
| **Nova** | Software Engineer | Implements approved specifications and automated tests | `$nova` |
| **Pulsar** | Review Agent | Reviews implementation, tests, UX compliance, and specification alignment | `$pulsar` |

The human user acts as the workflow coordinator and decides which agent should run next.

---

## Core Principles

The Codians follow these rules:

1. The Constitution is the highest-level product and architecture rulebook.
2. Specifications are the source of truth.
3. Product behavior must be specified before implementation.
4. Every feature must have testable acceptance criteria.
5. UX decisions must be documented before implementation when they affect user-facing behavior.
6. Architecture recommendations must not silently modify product requirements.
7. Implementation must not invent behavior outside the specification.
8. A feature is complete only after review approval.
9. Every agent must remain inside its assigned role.
10. Conflicts must be resolved before the workflow continues.

---

## Repository Structure

Install the Agent Pack at the root of the repository:

```text
/
├── AGENTS.md
├── README.md
├── .agents/
│   └── skills/
│       ├── orion/
│       │   ├── SKILL.md
│       │   └── scripts/
│       │       └── create-spec-branch.sh
│       ├── lyra/
│       │   └── SKILL.md
│       ├── vega/
│       │   └── SKILL.md
│       ├── nova/
│       │   └── SKILL.md
│       └── pulsar/
│           └── SKILL.md
└── specs/
    ├── constitution.md
    └── <feature-slug>/
        ├── spec.md
        ├── tasks.md
        ├── test-spec.md
        └── review.md
```

### Important Files

| File | Purpose |
|---|---|
| `AGENTS.md` | Defines repository-wide rules, agent responsibilities, role boundaries, and development flow |
| `/specs/constitution.md` | Defines global product principles, architecture direction, standards, and non-negotiable constraints |
| `spec.md` | Defines feature behavior, business rules, UX requirements, requirements, scope, and acceptance criteria |
| `tasks.md` | Breaks the approved specification into implementation tasks |
| `test-spec.md` | Maps required tests to acceptance criteria |
| `review.md` | Stores review findings and final approval status |
| `SKILL.md` | Defines the workflow and boundaries of an individual agent |

---

## Installation

1. Copy `AGENTS.md` to the root of the target repository.
2. Copy the hidden `.agents` directory to the root of the repository.
3. Create `/specs/constitution.md` if the repository does not already have one.
4. Open the repository in Codex.
5. Start a new Codex session so the repository instructions and skills can be discovered.

Expected installation:

```text
<repository-root>/
├── AGENTS.md
├── .agents/
│   └── skills/
└── specs/
    └── constitution.md
```

---

## Invoking an Agent

Use the agent name with the `$` prefix:

```text
$orion
$lyra
$vega
$nova
$pulsar
```

You may include the task in the same prompt.

### Orion Examples

```text
$orion Create a specification for exam creation.
```

```text
$orion Update the document ingestion specification with the new validation rules.
```

### Lyra Examples

```text
$lyra Review the UX of the exam creation specification.
```

```text
$lyra Continue the UX review for /specs/exam-creation/spec.md.
```

### Vega Examples

```text
$vega Recommend a solution for processing large DOCX files with Temporal.
```

```text
$vega Compare two approaches for hybrid search without modifying any files.
```

### Nova Examples

```text
$nova Implement the approved exam creation specification.
```

```text
$nova Continue the remaining tasks in /specs/exam-creation/tasks.md.
```

### Pulsar Examples

```text
$pulsar Review the exam creation implementation.
```

```text
$pulsar Re-review the feature after the requested corrections.
```

---

## Recommended Workflow

### Full Feature Workflow

Use this flow for a new user-facing feature or a feature with meaningful architecture impact:

```text
Orion
  ↓
Lyra
  ↓
Vega
  ↓
Orion
  ↓
Nova
  ↓
Pulsar
```

Detailed sequence:

1. **Orion drafts the specification**
   - Reads the Constitution.
   - Reads related and neighboring specifications.
   - Creates the feature branch when Git is available.
   - Creates the feature specification folder.
   - Drafts `spec.md`, `tasks.md`, and `test-spec.md`.

2. **Lyra clarifies the user experience**
   - Reads the Constitution and relevant specifications.
   - Identifies missing UX decisions.
   - Asks no more than 20 UX questions.
   - Uses interactive choices when the Codex runtime supports them.
   - Includes an `Other` option for custom answers.
   - Requests final approval before updating `spec.md`.
   - Modifies only UX-related specification content.

3. **Vega assesses the solution**
   - Reads the Constitution, specifications, codebase, and architecture.
   - Recommends a technical solution.
   - Explains trade-offs, risks, dependencies, and affected components.
   - Does not modify any repository file.

4. **Orion finalizes the source of truth**
   - Reconciles business, UX, and architecture decisions.
   - Updates acceptance criteria.
   - Updates `tasks.md`.
   - Updates `test-spec.md`.
   - Resolves or exposes remaining conflicts.

5. **Nova implements and tests**
   - Reads the finalized specification files.
   - Implements only approved behavior.
   - Creates automated tests.
   - Runs the relevant tests.
   - Stops when the specification is unclear or conflicting.

6. **Pulsar reviews and approves**
   - Compares implementation against the Constitution and specification.
   - Verifies acceptance-criteria coverage.
   - Reviews UX behavior and required states.
   - Identifies code outside the specification.
   - Writes or updates `review.md`.
   - Returns `Approved`, `Changes Requested`, or `Blocked`.

---

## Workflow Variants

### Small Change

Use when the requirement is already clear and does not introduce meaningful UX or architecture decisions:

```text
Orion → Nova → Pulsar
```

Examples:

- Add an already-defined validation rule.
- Rename a field consistently.
- Extend an existing pattern.
- Fix behavior whose expected result is already documented.

### UX-Heavy Feature

Use when the feature contains forms, multi-step flows, uploads, editors, dashboards, empty states, or complex user interaction:

```text
Orion → Lyra → Orion → Nova → Pulsar
```

### Architecture-Heavy Feature

Use when the feature affects workflows, integrations, data models, AI pipelines, storage, security, or system boundaries:

```text
Orion → Lyra → Vega → Orion → Nova → Pulsar
```

Lyra may be skipped when the feature has no meaningful user-facing behavior:

```text
Orion → Vega → Orion → Nova → Pulsar
```

### Solution Consultation Only

Use Vega alone when you only need advice:

```text
Vega
```

Example:

```text
$vega Should we use Temporal activities or a separate queue for this processing step?
```

Vega provides a recommendation but does not modify files.

---

## Agent Responsibilities

## Orion — Spec Architect

Orion owns the complete specification system.

### Orion Does

- Reads `/specs/constitution.md`.
- Reads related and neighboring specifications.
- Creates and updates feature specifications.
- Defines business rules.
- Defines functional and non-functional requirements.
- Defines acceptance criteria.
- Creates and updates `tasks.md`.
- Creates and updates `test-spec.md`.
- Maintains terminology and cross-spec consistency.
- Flags conflicts and missing decisions.

### Numbered Spec Branches

When creating a new feature specification inside a Git repository, Orion checks existing local and remote branch names with the `spec-` prefix.

It selects the next available sequence number and creates a branch using:

```text
spec-<sequence>-<short-feature-slug>
```

Examples:

```text
spec-001-exam-creation
spec-002-docx-ingestion
spec-010-question-bank
spec-100-publishing-engine
```

When Git is not available, Orion skips branch creation and creates the specification folder directly.

### Orion Does Not

- Implement source code.
- Modify tests.
- Invent architecture without review.
- Ignore the Constitution.
- Create tasks unsupported by the specification.
- Finalize a spec while high-impact conflicts remain unresolved.

---

## Lyra — UX Designer

Lyra owns UX clarification inside the specification.

### Lyra Does

- Reviews user goals and entry points.
- Reviews primary and alternative user journeys.
- Defines loading, empty, success, error, and recovery states.
- Clarifies validation and feedback behavior.
- Clarifies destructive actions and confirmation behavior.
- Reviews accessibility and responsive behavior.
- Asks focused multiple-choice UX questions.
- Includes `Other — Enter a custom answer`.
- Updates UX-related sections of `spec.md` after approval.

### UX Question Rules

- Maximum of 20 discovery questions per feature review.
- Preferred batch size: 1–3 questions.
- Each question addresses one decision.
- Each question contains 2–5 predefined options.
- Every question includes an `Other` option.
- Questions adapt to earlier answers.
- Lyra stops early when no material UX gaps remain.
- Lyra requests final approval before editing the specification.

### Interactive Selection

When the current Codex runtime exposes a native interactive-input interface, Lyra should use it.

When the runtime does not provide that interface, the UI cannot be created by `SKILL.md` alone. Lyra must follow the fallback or stop behavior defined in its own Skill.

### Lyra Does Not

- Modify `tasks.md`.
- Modify `test-spec.md`.
- Modify `review.md`.
- Modify source code or tests.
- Decide database or API architecture.
- Override business rules.
- Create or switch Git branches.
- Update the specification without final UX approval.

---

## Vega — Solution Architect

Vega is a read-only architecture and solution adviser.

### Vega Does

- Reads the Constitution.
- Reads relevant specifications.
- Reads code, configuration, logs, Git history, status, and diffs when useful.
- Recommends a preferred solution.
- Compares alternatives.
- Explains trade-offs.
- Identifies affected systems and dependencies.
- Highlights performance, security, reliability, and maintainability risks.
- Identifies decisions that Orion must document.

### Vega Does Not

- Modify repository files.
- Create branches.
- Write implementation code.
- Install dependencies.
- Run migrations.
- Modify the specification directly.
- Make product decisions on behalf of the user or Orion.

---

## Nova — Software Engineer

Nova owns implementation and automated tests.

### Nova Does

- Reads the Constitution.
- Reads `spec.md`, `tasks.md`, and `test-spec.md`.
- Implements only approved behavior.
- Reuses existing architecture and conventions.
- Writes unit, integration, workflow, and end-to-end tests where required.
- Runs the relevant test suites.
- Reports blockers and specification gaps.

### Nova Does Not

- Modify specification files.
- Invent missing behavior.
- Add speculative features.
- Change acceptance criteria.
- Hide failures by weakening tests.
- Continue an affected task when the specification is materially unclear.

---

## Pulsar — Review Agent

Pulsar is the final quality gate.

### Pulsar Does

- Reads the Constitution and all feature specification files.
- Compares implementation against the specification.
- Verifies acceptance-criteria coverage.
- Verifies tests.
- Reviews UX states and confirmed UX decisions.
- Identifies behavior implemented outside the specification.
- Reviews maintainability and unnecessary complexity.
- Writes or updates `review.md`.

### Approval Status

Pulsar uses one of these statuses:

| Status | Meaning |
|---|---|
| `Approved` | The implementation complies with the specification and required tests pass |
| `Changes Requested` | Correctable issues must be resolved before approval |
| `Blocked` | Review cannot continue because of missing, conflicting, or incomplete inputs |

### Pulsar Does Not

- Implement new functionality.
- Change product behavior.
- Approve missing acceptance criteria.
- Approve missing required tests.
- Approve divergence from the Constitution or specification.

---

## Routing Problems to the Correct Agent

When a problem is discovered, send it to the correct owner:

| Problem | Route To |
|---|---|
| Missing or conflicting business requirement | **Orion** |
| Missing user-flow or UX-state decision | **Lyra**, then **Orion** |
| Architecture or technical-design question | **Vega**, then **Orion** |
| Implementation defect | **Nova** |
| Missing test for an existing acceptance criterion | **Nova** |
| Missing acceptance criterion | **Orion** |
| Constitution conflict | **Orion**, with **Vega** consultation when technical |
| Final compliance decision | **Pulsar** |

After corrections, return the feature to Pulsar for review again.

---

## Specification Folder Model

Every feature lives in its own folder:

```text
/specs/<feature-slug>/
├── spec.md
├── tasks.md
├── test-spec.md
└── review.md
```

### `spec.md`

Recommended sections:

```text
Objective
Context
Related Specifications
User Roles
Business Rules
Functional Requirements
Non-Functional Requirements
Data Requirements
User Experience Requirements
Workflow / User Flow
Acceptance Criteria
Error Cases
Out of Scope
Open Questions
```

### `tasks.md`

Contains:

- Task summary
- Implementation tasks
- Database tasks
- API tasks
- Frontend tasks
- Worker or workflow tasks
- Testing tasks
- Dependencies
- Completion checklist

### `test-spec.md`

Contains:

- Test scope
- Acceptance-criteria coverage matrix
- Unit tests
- Integration tests
- Workflow tests
- End-to-end tests
- Error-case tests
- Test data
- Completion criteria

### `review.md`

Contains:

- Review summary
- Spec compliance
- Acceptance-criteria coverage
- Test results
- Identified gaps
- Implementation outside spec
- Complexity and maintainability notes
- Required corrections
- Approval status

---

## Example: Creating a New Feature

### Step 1 — Draft the Specification

```text
$orion Create a new specification for document ingestion.
```

Expected result:

```text
Branch:
spec-001-document-ingestion

Folder:
/specs/document-ingestion/

Files:
spec.md
tasks.md
test-spec.md
review.md
```

### Step 2 — Clarify UX

```text
$lyra Review the UX of /specs/document-ingestion/spec.md.
```

Answer the UX questions and approve the final UX summary.

### Step 3 — Review the Solution

```text
$vega Review the document ingestion spec and recommend the safest MVP architecture.
```

Review Vega's recommendation and decide which direction should become part of the specification.

### Step 4 — Finalize the Specification

```text
$orion Reconcile the approved UX decisions and Vega's solution recommendation, then finalize the document ingestion spec, tasks, and test spec.
```

### Step 5 — Implement

```text
$nova Implement the approved document ingestion specification.
```

### Step 6 — Review

```text
$pulsar Review the document ingestion implementation.
```

When Pulsar returns `Changes Requested`, route each finding to the appropriate agent and run Pulsar again after corrections.

---

## Completion Definition

A feature is complete only when:

- The feature has its own specification folder.
- `spec.md` exists.
- `tasks.md` exists.
- `test-spec.md` exists.
- `review.md` exists.
- The feature complies with the Constitution.
- The feature complies with related specifications.
- Acceptance criteria are implemented.
- Acceptance criteria have matching tests.
- Required tests pass.
- UX requirements are implemented where relevant.
- No behavior exists outside the approved specification.
- Pulsar sets the approval status to `Approved`.

---

## Troubleshooting

### The Agent Skill Does Not Appear

Check that the folder structure is correct:

```text
.agents/skills/<agent-name>/SKILL.md
```

Also verify:

- `SKILL.md` is spelled exactly.
- The YAML frontmatter contains a valid `name` and `description`.
- The repository was opened at the correct root.
- `AGENTS.md` and `.agents` are in the same repository root.
- A new Codex session was started after installation.

### `$lyra` Shows Plain Text Instead of a Select Form

The select interface depends on the Codex client and mode exposing native interactive user input.

A Skill file can request that interface, but it cannot create a new Codex UI capability by itself.

Follow the fallback or stop behavior defined in:

```text
.agents/skills/lyra/SKILL.md
```

### Orion Does Not Create a Branch

Check:

- The repository is initialized with Git.
- The branch script is executable.
- The repository permits branch creation.
- The branch name is not already in use.
- Existing uncommitted changes do not create a safety conflict.

When Git is unavailable, Orion should create the specification folder without creating a branch.

### Nova Stops Before Implementation

This is expected when:

- Acceptance criteria are missing.
- The specification conflicts with the Constitution.
- `tasks.md` or `test-spec.md` is missing.
- Required behavior is ambiguous.
- The requested implementation exceeds the approved scope.

Return the issue to Orion, Lyra, or Vega based on ownership.

---

## Manual Coordination Checklist

Because the human user coordinates the team, use this checklist:

```text
[ ] Orion drafted the feature specification
[ ] Lyra completed UX clarification where relevant
[ ] UX decisions were approved
[ ] Vega reviewed the solution where architecture impact exists
[ ] Orion finalized spec.md, tasks.md, and test-spec.md
[ ] Nova completed implementation and tests
[ ] Pulsar reviewed the feature
[ ] All requested corrections were completed
[ ] Pulsar approved the feature
```

---

## Team Identity

**Team:** The Codians  
**Development model:** Spec-Driven Development  
**Agent system:** Repository-scoped Codex Skills  
**Coordinator:** Human user  
**Tagline:** *Five minds. One codebase. Zero drift.*

---

## License

Use, modify, and adapt this Agent Pack for your own repositories.

When sharing a modified version, keep the role boundaries explicit so that specification ownership, architecture advice, implementation, and review remain clearly separated.
