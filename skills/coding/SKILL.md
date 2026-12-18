---
name: coding
description: Workflow and rubric for writing production code from requirements or an approved plan, ending with a Design Decisions handoff. Use when implementing a scoped feature, bug fix, or refactor.
---

# Coding

Implement approved requirements as readable production code. Preserve the user's existing changes.

## Work in this order

1. **Confirm the contract.** Read the requirements or plan, the affected code, and its tests. Resolve questions from those sources first. If an unknown blocks a correct implementation, ask at most three focused questions and stop before editing. If working as a subagent, return the questions to the caller rather than guessing.
2. **Decide the structure.** Use the Clean Architecture layers below to choose where each piece of code goes. Decide what each changed function takes, returns, and may mutate. Choose the smallest change and the checks that will prove it works.
3. **Implement and verify.** Apply the rubric below to new and modified code. Follow local conventions without copying defects or refactoring unrelated code. Add or update tests for the requested behavior and relevant edge cases. Use the repository's checks and report what passed, failed, or could not run.

## Where code goes: Clean Architecture

Place each piece of code in the layer that owns its reason to change. Dependencies point inward only: an inner layer never imports from an outer layer.

1. **Entities (domain).** Business rules and invariants that hold no matter which app uses them. Pure code: no framework, database, HTTP, filesystem, or clock access.
2. **Use cases (application).** One operation the system performs, such as "place order". Orchestrates entities and calls ports: interfaces the use case defines for the outside services it needs, such as a repository or a mail sender. Holds no transport or storage details.
3. **Interface adapters.** Controllers, presenters, request/response mappers, and repository implementations. Translate between the outside format (HTTP request, SQL row, message payload) and use-case inputs and outputs. Validate input shape here; enforce business rules in entities or use cases.
4. **Frameworks and drivers.** Web framework setup, database clients, ORM models, queues, CLI entry points, and the composition root that wires concrete adapters into use cases.

Rules:

- **Map to the project first.** Find how the repository already names these layers (folders such as `domain`, `core`, `services`, `handlers`, `infra`) and put code in the matching place. Do not rename or reorganize existing folders.
- **Do not scaffold.** In a project with no layering, keep the dependency direction inside the files you touch, but do not create new layer folders, ports, or interfaces unless the change needs them. A port is justified when a use case needs an outside service, not before.
- **Fix the direction, not the symptom.** When inner code would need something from an outer layer, define a port in the inner layer and implement it in the outer one. Never import a framework or database type into an entity or use case.
- **Report conflicts.** If the existing code already breaks the dependency rule where you must work, follow the local pattern for this change and name the violation in the handoff.

## Implementation rubric

- **Scope and simplicity.** Solve only the requested problem. Prefer explicit steps over cryptic regular expressions or dense one-liners. Add no speculative flags, configuration, interfaces, or patterns.
- **Control flow.** Check preconditions, nulls, and permissions before doing work or causing side effects. Use early returns or explicit errors. Allow at most two nested control-flow blocks per function (`if`, loops, `try`, or equivalent); sibling branches count at the same depth. Extract a focused helper instead of adding a third level. Name business and configuration literals with module-level `UPPER_SNAKE_CASE` constants; do not wrap obvious structural literals such as a zero-based index.
- **No comments.** Never add comments or docstrings. The code must explain itself: when something needs explaining, rename it, extract a named helper, or name the value with a constant. Only machine-read directives the tooling requires are allowed, such as a shebang or a linter or type-checker suppression. Leave existing comments in unrelated code alone.
- **Function contracts.** Give each function one responsibility. Aim for 25–30 lines or fewer; extract a coherent step when a function grows separate sections. Use at most three parameters for functions you design; group related inputs into a typed object when needed. Do not change a framework-owned signature to meet the limit. Names such as `get`, `calculate`, `is`, and `validate` must be pure or read-only; name mutations with verbs such as `update`, `save`, `delete`, or `send`.
- **Boundaries and reuse.** Separate I/O, domain rules, and persistence. Inject database, HTTP, and filesystem clients rather than constructing them inside business logic. Prefer composition over new inheritance. Pass the data a function needs rather than making it traverse another object's internals. Introduce a shared abstraction only after three occurrences with the same intent. A private helper that names a step or reduces nesting is not a shared abstraction.
- **Errors and completeness.** Never leave a `catch` empty. Catch only to recover, translate the error, or propagate it with context. Use concrete types when the language supports them. Leave no placeholder code or new `TODO` markers.

## Handoff

Start with `### Design Decisions` and at most three short bullets. Put the complete implementation in the affected files; if the user requested a chat-only answer, return the complete code instead. Name the changed files and report verification: the exact commands, whether each passed or failed, and anything that could not run.
