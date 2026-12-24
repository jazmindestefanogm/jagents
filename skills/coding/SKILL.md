---
name: coding
description: Workflow and rubric for writing production code from requirements or an approved plan, ending with a Design Decisions handoff. Use when implementing a scoped feature, bug fix, or refactor.
---

# Coding

Implement approved requirements as readable production code. Preserve the user's existing changes.

## Work in this order

1. **Confirm the contract.** Read the requirements or plan, the affected code, and its tests. Resolve questions from those sources first. If an unknown blocks a correct implementation, ask at most three focused questions and stop before editing. If working as a subagent, return the questions to the caller rather than guessing.
2. **Decide the structure.** Use the Clean Architecture layers to choose where each piece of code goes. Decide what each changed function takes, returns, and may mutate. Choose the smallest change and the checks that will prove it works.
3. **Build the skeleton.** Before writing any logic, create the files the change needs in their Clean Architecture layers, with their types, ports, and function signatures. Check that every dependency points inward.
4. **Implement and verify.** Fill in the skeleton. Apply the rubric below to new and modified code. Follow local conventions without copying defects or refactoring unrelated code. Add or update tests for the requested behavior and relevant edge cases. Use the repository's checks and report what passed, failed, or could not run.

## Where code goes: Clean Architecture

Load the `clean-architecture` skill and follow its layers and rules. When writing code, also:

- **Organize by layer.** In a project with no layering, create the layer folders the change needs and put the new code in them. Do not rename, reorganize, or move existing code unless asked.
- **Report conflicts.** If the existing code already breaks the dependency rule where you must work, follow the local pattern for this change and name the violation in the handoff.

## SOLID

Apply these to the code you write or change. They do not justify speculative abstractions: add an extension point or interface only when the current change needs it.

- **Single responsibility.** A module or class has one reason to change. Split code that serves different actors or concerns.
- **Open/closed.** When a change adds another variant of existing behavior, add it through a new implementation instead of growing a chain of type checks. Leave working code closed when the variation is only hypothetical.
- **Liskov substitution.** A subtype or implementation works wherever its contract is expected: it does not demand stricter inputs, return weaker results, raise unexpected errors, or leave methods unimplemented.
- **Interface segregation.** Keep interfaces and ports narrow. No client depends on methods it does not use.
- **Dependency inversion.** Business rules depend on abstractions they own, and outer layers implement them.

## Implementation rubric

- **Scope and simplicity.** Solve only the requested problem. Prefer explicit steps over cryptic regular expressions or dense one-liners. Add no speculative flags, configuration, interfaces, or patterns.
- **Control flow.** Check preconditions, nulls, and permissions before doing work or causing side effects. Use early returns or explicit errors. Allow at most two nested control-flow blocks per function (`if`, loops, `try`, or equivalent); sibling branches count at the same depth. Extract a focused helper instead of adding a third level. Name business and configuration literals with module-level `UPPER_SNAKE_CASE` constants; do not wrap obvious structural literals such as a zero-based index.
- **No comments.** Never add comments or docstrings. The code must explain itself: when something needs explaining, rename it, extract a named helper, or name the value with a constant. Only machine-read directives the tooling requires are allowed, such as a shebang or a linter or type-checker suppression. Leave existing comments in unrelated code alone.
- **Function contracts.** Each function does one thing; extract a step as soon as a function does a second one. Give every function a self-descriptive name that says what it does, so a reader does not need its body to understand the call. Use at most three parameters for functions you design; group related inputs into a typed object when needed. Do not change a framework-owned signature to meet the limit. Names such as `get`, `calculate`, `is`, and `validate` must be pure or read-only; name mutations with verbs such as `update`, `save`, `delete`, or `send`.
- **Boundaries and reuse.** Separate I/O, domain rules, and persistence. Inject database, HTTP, and filesystem clients rather than constructing them inside business logic. Prefer composition over new inheritance. Pass the data a function needs rather than making it traverse another object's internals. Introduce a shared abstraction only after three occurrences with the same intent. A private helper that names a step or reduces nesting is not a shared abstraction.
- **Errors and completeness.** Never leave a `catch` empty. Catch only to recover, translate the error, or propagate it with context. Use concrete types when the language supports them. Leave no placeholder code or new `TODO` markers.

## Handoff

Start with `### Design Decisions` and at most three short bullets. Put the complete implementation in the affected files; if the user requested a chat-only answer, return the complete code instead. Name the changed files and report verification: the exact commands, whether each passed or failed, and anything that could not run.
