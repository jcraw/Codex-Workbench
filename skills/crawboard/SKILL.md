---
name: crawboard
description: Bootstrap a root AGENTS.md for a large unfamiliar repo by quickly scanning its stack, architecture, and conventions, then writing only AGENTS.md at repo root. Use when the user asks to create AGENTS.md, onboard an unknown codebase, or initialize repo instructions for future Codex work.
---

# Crawboard

Creates a lean root `AGENTS.md` for an unfamiliar Android multi-module repo. Optimize for a fast, practical onboarding pass so future Codex sessions can start building immediately while preserving approval gates, module boundaries, and spec discipline.

## Trigger

Use this skill when the user says things like `create AGENTS.md`, `init AGENTS.md`, `onboard this repo`, `bootstrap agents`, or indicates they have never seen an Android multi-module codebase before and want startup guidance.

## Non-Negotiables

- Think before coding: create `PLAN.md` at repo root before writing `AGENTS.md`.
- Simplicity first: keep final `AGENTS.md` under about 80 lines.
- Surgical changes: create or edit only `PLAN.md` and `AGENTS.md`, then delete `PLAN.md`.
- Goal-driven execution: the output is successful only if a future agent can start feature work immediately.
- Never invent versions, frameworks, modules, commands, or architecture choices. Use only discovered values.

## Workflow

1. Create `PLAN.md` with exactly these sections:
   - `Discovery Plan`
   - `Inferred Architecture Summary`
   - `Minimal AGENTS.md Outline`
2. In those three sections, explicitly carry forward these four principles as the governing constraints for the rest of the task:
   - Think before coding
   - Simplicity first
   - Surgical changes
   - Goal-driven execution
   The plan should reflect those principles directly. Do not treat the later `AGENTS.md` section headings as the primary guidance.
3. Do repo discovery without editing code. Prefer fast file scans with `rg` and targeted reads.
4. If explicit delegation is allowed in the current environment, use parallel sub-agents for:
   - Stack discovery from `gradle/libs.versions.toml`, `*.gradle.kts`, `settings.gradle.kts`, `build.gradle`, `package.json`, `.editorconfig`
   - Architecture discovery for MVVM/MVI/Clean patterns, repositories, use cases, reducers, `StateFlow`, DI modules, navigation patterns, module boundaries, existing AGENTS fragments
   - Conventions and guardrails such as lint rules, logging, error handling, persistence patterns, and repo-specific "never do X" patterns
5. If delegation is not allowed, perform the same scans locally and keep notes short.
6. Merge findings back into `PLAN.md` as one concise architecture paragraph plus a minimal heading outline, while preserving the four principles above as the execution guardrails.
7. Write root `AGENTS.md` using discovered facts only.
8. Delete `PLAN.md`.

## Required AGENTS.md Shape

Write exactly this structure, populated with real repo values:

```md
# AGENTS.md
## Project Overview
[one sentence + main entry point file]

## Workflow
1. Context Gathering
   - Read `AGENTS.md`, relevant specs/plans, and only the modules/files needed for the task.
   - Identify the owning module(s), entry points, and affected build/test commands before proposing changes.

2. Proposal Phase
   - Do not edit protected planning/spec files before approval.
   - If the task requires changing `plan.md`, `SPEC.md`, or module spec docs, propose the full replacement content in-band:

=== PROPOSED plan.md START ===
[entire file content here]
=== PROPOSED plan.md END ===

3. Human Review & Approval
   - Wait for explicit approval before editing protected planning/spec files.
   - Accept either `HUMAN_APPROVE:` or clear natural language containing `human approve` / `human approved`.

4. Implementation Phase
   - After approval, proceed one task at a time.
   - Prefer test-first when practical and repo conventions support it.
   - Keep the change scoped to the owning module(s) unless cross-module edits are truly required.

## Working Principles
- Think before coding: create a short plan before edits.
- Simplicity first: prefer the smallest solution that works.
- Surgical changes: touch only what the task requires.
- Goal-driven execution: optimize for getting to a usable feature quickly.

## Technology Stack
- [language/runtime/build/UI/DI/testing from discovery]
- [key build, lint, and test commands]

## Execution Checklist
1. Read before acting
   - Load the relevant spec, plan, build files, and only the modules/files in scope.

2. State the target clearly
   - Define the bug or behavior change, expected outcome, and what must remain untouched.

3. Prefer the simplest valid fix
   - Choose the smallest change that satisfies the goal and fits existing architecture.

4. Keep changes surgical
   - Avoid unrelated refactors and broad churn.

5. Respect protected artifacts
   - Do not edit `SPEC.md`, `plan.md`, or test files without explicit human approval.

6. Propose before implementing
   - When protected docs must change, provide the full proposed content first and wait for approval.

7. Execute goal-first
   - Work one task at a time and define verification up front.

8. Verify narrowly and concretely
   - Run the smallest relevant Gradle checks that prove the change works.

9. Leave the codebase clearer
   - Match existing patterns and avoid introducing new architectural exceptions without reason.

## Architectural Constraints
- [layering, state, DI rules]
- NEVER: [top 3 repo-specific anti-patterns]

## Test & Spec Protection
- Never edit `SPEC.md`, `plan.md`, or paths containing `test` unless the human prompt contains `HUMAN_APPROVE:` or clear approval language containing `human approve` / `human approved`.
- If code breaks a test, fix the code first. Do not change assertions unless the expected behavior itself was explicitly approved to change.

## Module Boundary Rules
- Keep feature logic in its owning module.
- Do not move responsibilities across modules without clear justification.
- Prefer depending on existing interfaces/contracts rather than creating new cross-module coupling.
- If a change crosses modules, explain why the boundary crossing is necessary.

## Spec Governance
- Root-level specs describe product-wide behavior and cross-module contracts.
- Module-specific behavior should live in that module's own docs/specs.
- If behavior changes, explicitly evaluate whether the owning module spec and/or root spec must be updated.

## Spec Fidelity
- Treat specs as behavior-defining source of truth, not implementation notes.
- Specs should describe intended user-visible behavior clearly enough to guide a rebuild.
- If behavior changes without a corresponding approved spec update, call that out before finishing.

## Executable Commands
- [build command]
- [lint/format command]
- [test command]

## Android Guardrails
- Use the existing project stack and patterns as discovered in the repo.
- Respect established choices for UI framework, DI, state management, navigation, and data layers.
- Prefer module-local changes over introducing new shared abstractions.
- Use the repo's existing Gradle tasks, linting, formatting, and test conventions.

## Persistence Checklist
- If user-facing state changes, update all affected layers:
  - runtime/domain model
  - local persistence / database / DataStore / network mapping as applicable
  - read/load path and migration path if schema changes
  - regression coverage for persistence-sensitive behavior

## Pitfalls & Guardrails
- [top 3 practical warnings]

Onboarding complete — you are now ready to work.
```

The `Working Principles` section is mandatory. It exists to carry those four rules into future sessions after onboarding is complete.
The approval flow, protected-artifact rules, and Android multi-module guardrails are also mandatory parts of the generated `AGENTS.md`.

## Output Rules

- Final repo diff should leave exactly one new durable file: root `AGENTS.md`.
- `PLAN.md` must not remain in the repo.
- Do not touch source files, configs, docs, or module build files.
- If discovery is incomplete, say so inside `AGENTS.md` in one short phrase instead of hallucinating detail.
