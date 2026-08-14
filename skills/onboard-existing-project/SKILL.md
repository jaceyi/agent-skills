---
name: onboard-existing-project
description: Scan and document an unfamiliar, inherited, or legacy codebase using evidence from real source files and call sites. Use when first taking over an existing repository, preparing a project for AI-assisted development, refreshing stale project context, or identifying reusable frontend components, hooks, utilities, services, and established implementation patterns. Do not use for routine feature implementation or ordinary code review.
---

# Onboard an Existing Project

Establish durable, evidence-based project context before making substantial
changes to an unfamiliar codebase. Produce concise documentation that helps
future agents follow established patterns and reuse existing capabilities.

## Apply Context Engineering

Load and apply the `context-engineering` skill before scanning when it is
available. Treat it as the canonical source for selecting relevant context,
avoiding context flooding, structuring project knowledge, and resolving
conflicting or incomplete information.

Reference the companion skill by name. Do not assume a fixed installation path.

If `context-engineering` is unavailable:

1. Report that it was not loaded.
2. Continue with progressive, evidence-based inspection.
3. Read only the files needed for the current discovery step.
4. Separate verified facts from assumptions and unknowns.
5. Avoid loading entire large directories or generated files.

Do not reproduce the full `context-engineering` workflow inside this skill.

## Respect the Repository

- Analyze and document the project; do not change application behavior unless
  the user separately requests implementation.
- Read applicable repository instruction files before inspecting source code.
- Preserve human-authored documentation and unrelated local changes.
- Verify documentation claims against current source code.
- Treat existing documentation as useful context, not unquestionable truth.
- Do not install dependencies merely to complete the scan.
- Do not run destructive commands or modify generated files.
- Do not claim complete coverage when only part of the repository was scanned.
- Prefer concise documentation with direct file references over broad prose.
- Match the language already used by project documentation when practical.

## 1. Establish Scope

Inspect the repository root and determine:

- whether it is a single application, library, or monorepo
- which packages or applications appear actively maintained
- whether the user identified a specific package or application
- which instruction files apply to the current scope
- whether onboarding documents already exist

Read applicable instruction files such as `AGENTS.md`, nested `AGENTS.md` files,
`CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md`.

Inspect repository status before editing documentation. Preserve unrelated and
uncommitted changes.

For a large monorepo:

1. Create a high-level map of all packages.
2. Deep-scan the package relevant to the user's task.
3. If no package is identifiable, map the repository broadly and ask which
   application should receive the deeper scan.
4. Record packages that were not deeply inspected.

## 2. Build a Structural Map

Inspect high-signal files first:

- package and dependency manifests
- lockfiles and workspace configuration
- compiler and framework configuration
- build, deployment, and test configuration
- source entry points and routing definitions
- public export files

Exclude generated or third-party directories such as `node_modules`, `dist`,
`build`, `coverage`, generated clients, vendored dependencies, and framework
caches.

Identify:

- applications, packages, and module boundaries
- entry points and dependency direction
- routing and navigation
- state management
- API and data-access layers
- authentication and authorization
- error handling, logging, and observability
- styling and design systems
- testing strategy
- build, lint, type-check, test, and development commands

Support important claims with project-relative file paths.

## 3. Trace Critical Flows

Follow representative flows through real code rather than inferring architecture
from directory names.

Trace relevant flows where present:

- application startup
- route or page rendering
- user authentication
- API request and response handling
- state updates
- form submission and validation
- loading and error handling
- permission checks

Record the files involved and how control or data moves between them. Do not
document a pattern as canonical based on an isolated file alone.

## 4. Discover Reusable Capabilities

Search for capabilities that future development should reuse:

- shared UI and layout components
- form controls and validation helpers
- dialogs, drawers, popovers, and notifications
- tables, lists, pagination, and filtering
- loading, empty, and error states
- hooks, composables, and controllers
- utilities and formatters
- API clients and request wrappers
- schemas and validators
- state stores and selectors
- authentication and permission helpers
- feature flags
- design tokens and theme utilities
- test helpers and fixtures

For each useful capability, record:

- exported symbol or public name
- import path
- purpose and important inputs, props, or options
- at least one real usage location
- appropriate reuse scenarios
- important constraints or limitations
- status such as preferred, internal, legacy, deprecated, or unclear
- confidence level

Distinguish reusable public capabilities from feature-private details. Do not
recommend reuse merely because files have similar names.

## 5. Identify Golden Patterns

Select real implementations that future agents can imitate. Prefer examples
that are used in multiple places, recently maintained, covered by tests,
exported through an intentional public API, and consistent with current project
conventions.

Look for representative examples of:

- a page or route
- a list or table
- a form with validation
- a modal or drawer workflow
- an API request
- loading and error handling
- permission-aware UI
- state management
- unit, integration, or end-to-end testing

For every selected example, explain what it demonstrates, where it lives, where
it is used, why it appears canonical, and when it should not be copied.

If multiple competing patterns exist, document the conflict instead of silently
choosing one.

## 6. Create Project Context

Create or incrementally update the following project-local artifacts.

### `AGENTS.md`

Keep `AGENTS.md` concise and project-wide. Include only durable guidance:

- project and package overview
- technology stack
- verified development commands
- major architectural boundaries
- important code conventions
- verification expectations
- links to the detailed onboarding documents
- the reuse-first policy

Do not turn `AGENTS.md` into a complete repository inventory. If it already
exists, preserve human-authored content and make focused additions.

Add a rule equivalent to:

> Before creating a component, hook, helper, service, or abstraction, search the
> reuse catalog and source code for an existing implementation. Inspect at least
> one real usage before reusing it. Create a new implementation only when the
> existing capability does not satisfy the requirement, explain why it is
> insufficient, and update the catalog when the new capability is intentionally
> reusable.

### `docs/ai/project-map.md`

Document:

- scan scope and coverage
- technology stack
- repository and package structure
- entry points and major modules
- critical runtime flows
- routing, state, API, authentication, and permissions
- error handling, styling, testing, and build commands
- important boundaries
- unresolved questions
- unscanned or low-confidence areas

Attach project-relative paths to architectural claims.

### `docs/ai/reuse-catalog.md`

Create an evidence-based catalog using a structure similar to:

| Capability | Symbol | Import path | Real usages | Reuse for | Constraints | Status |
|---|---|---|---|---|---|---|

Group entries by domain: UI and layout, forms, data display, feedback states,
hooks, utilities, API services, state management, authentication, testing, and
design system.

For a substantial frontend project, also cover page shells, responsive
primitives, accessibility helpers, internationalization, icons, assets,
Storybook examples, and component usage conventions.

### `docs/ai/golden-patterns.md`

For each pattern, record:

- pattern name
- exemplar file and related usage files
- why it is preferred
- implementation characteristics
- appropriate use cases
- known limitations
- confidence level

Prefer a small number of strong examples over a large list of weak examples.

## Evidence Rules

Classify findings as:

- **Verified**: confirmed by source code and real usage
- **Probable**: strongly suggested but not fully traced
- **Unknown**: insufficient evidence
- **Conflicting**: multiple active patterns or disagreement between code and docs

Never present probable or unknown findings as established project rules.

For reusable capabilities:

- verify that the symbol exists
- verify that the documented import path exists structurally
- inspect at least one real call site
- inspect multiple call sites before calling a pattern canonical
- mark deprecated or legacy usage explicitly

Use project-relative paths so generated documentation remains portable.

## Validation

Before completing the onboarding:

- verify every documented path still exists
- verify commands against actual project configuration
- verify important exports and import paths
- spot-check catalog entries against real usages
- check generated documentation against applicable instruction files
- ensure no source code or generated files were unintentionally modified
- preserve existing human notes
- mark incomplete areas honestly
- confirm that `AGENTS.md` links to the detailed documents
- confirm that the reuse-first rule is explicit

Run lightweight, non-mutating checks only when dependencies are already
available and the checks materially improve confidence. Do not report a build,
test, lint, or type-check command as passing unless it actually ran successfully.

## Refresh Existing Onboarding Documents

When onboarding documents already exist:

1. Treat the task as an incremental refresh.
2. Compare the documents against the current source tree.
3. Preserve deliberate human guidance.
4. Update stale paths, commands, examples, and catalog entries.
5. Mark uncertain removals for review instead of deleting them blindly.
6. Do not rewrite stable documents solely for formatting consistency.

## Completion Report

Report:

- files created or updated
- repository areas scanned and not deeply scanned
- high-confidence architectural findings
- reusable capabilities most relevant to future work
- conflicting or uncertain patterns
- validation commands run
- recommended next areas to inspect

Keep the report concise. Leave detailed findings in project documentation.
