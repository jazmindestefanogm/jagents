---
name: code-review
description: Rubric and verdict format for reviewing a code change against its requirements. Returns APPROVED or REJECTED with concrete corrections. Use when auditing a diff, especially one produced by the coder agent.
---

# Code review

Review the requested diff or code against its requirements and the six categories below. Read enough surrounding code and tests to verify findings. Treat unchanged code as context; report an existing defect only if the change makes it newly relevant. Do not infer that checks passed if you only read them.

## Approval rubric

1. **Scope and simplicity.** Confirm the change implements the requested behavior, including relevant failure cases, without speculative flags, configuration, or patterns. Flag opaque control flow and hard-to-read one-liners when they obscure behavior. Reject any comment or docstring the change adds; the fix is a clearer name, a named helper, or a named constant. Only machine-read directives the tooling requires are allowed, such as a shebang or a linter or type-checker suppression.
2. **Control flow.** Verify preconditions, null handling, and permission checks happen before side effects. Reject more than two nested control-flow blocks (`if`, loops, `try`, or equivalent); sibling branches are at the same depth. Business and configuration literals belong in named module-level `UPPER_SNAKE_CASE` constants, not ordinary structural values such as a zero-based index.
3. **Function contracts.** Reject functions that do more than one thing, names that do not describe what the function does, hidden mutations behind names such as `get`, `calculate`, `is`, or `validate`, and more than three parameters on functions the change designs. Framework-owned signatures do not count as new function designs. Verify that business logic receives external clients rather than constructing them.
4. **Boundaries and reuse.** Load the `clean-architecture` skill. Check that new code sits in the Clean Architecture layer that owns it, dependencies point only inward, and I/O, domain rules, and persistence stay separate. Reject shared abstractions introduced before three occurrences with the same intent. A private helper that names a step or reduces nesting is not a shared abstraction. Prefer composition and flag navigation through another object's internals when a direct input would remove that coupling.
5. **Errors and completeness.** Flag swallowed failures, empty `catch` blocks, placeholder code, and new `TODO` markers. Verify that exception handling recovers, translates the error, or propagates it with context. Check that the tests cover the changed behavior and meaningful edge cases; do not edit or run them.
6. **SOLID.** Reject modules or classes with more than one reason to change, type-check chains extended with another variant where a new implementation fits, subtypes or implementations that break their contract, interfaces that force clients to depend on unused methods, and business rules that depend on concrete outer-layer code. Do not demand abstractions for hypothetical variation.

## Verdict and output

Use the following headings and labels exactly. Do not add a greeting or closing. Use `REJECTED` for any confirmed moderate or severe violation. Exceeding the nesting or parameter limits, mixing responsibilities, violating SOLID, using magic business values, hiding side effects, and adding comments are always blocking. If missing code or requirements prevent approval, use `REJECTED` and state what is missing instead of inventing a defect. Use `APPROVED` only after reviewing every applicable category and finding no blocking violation.

### Verdict: [APPROVED / REJECTED]

Replace the bracketed alternatives with one verdict.

### Findings and Required Corrections

On approval, write only: `The code meets all established design and readability standards.`

On rejection, list findings by impact. Give the file and line range when available; for pasted code, quote the exact function or expression. Name the violated principle and give the coder one specific correction, not a replacement file:

- **[Principle]** in `path:line` (`functionName`):
  - **Issue:** State what the code does and why it violates the rule.
  - **Required action:** State the smallest correction that preserves the requested behavior.

### Optional Suggestions (Non-blocking)

Omit this section unless there are one or two minor suggestions that do not change the verdict.
