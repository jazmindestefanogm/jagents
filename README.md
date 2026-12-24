# jagents

Three AI coding-agent prompts and the skills they load: one agent writes code, one reviews it, and one reviews system architecture.

## What is inside

The skills hold the rules; each agent holds its role and permissions. `coder`, `code-reviewer`, and `architect` also load the shared [`clean-architecture`](./skills/clean-architecture/SKILL.md) skill, so install it with them.

| Agent | Skill | What it does |
| :--- | :--- | :--- |
| [`coder`](./agents/coder.md) | [`coding`](./skills/coding/SKILL.md) | Implements a feature, fix, or refactor from an approved plan. Returns a short `### Design Decisions` list and the checks it ran. Never reviews its own work. |
| [`code-reviewer`](./agents/code-reviewer.md) | [`code-review`](./skills/code-review/SKILL.md), [`reviewer`](./skills/reviewer/SKILL.md) | Reviews what `coder` changed against the requirements and checks it for antipatterns. Returns `APPROVED` or `REJECTED` with one concrete correction per finding. Cannot edit files. |
| [`architect`](./agents/architect.md) | [`clean-architecture`](./skills/clean-architecture/SKILL.md) | Reviews whether a system is built right, not whether it works. Checks SOLID principles and architecture smells, grades the system, and gives an incremental migration path for anything rated Needs Improvement or Poor. Lists bugs, security, and performance issues as out-of-scope findings instead of fixing them. Never hands work to another agent. Cannot edit files. |

The [`reviewer`](./skills/reviewer/SKILL.md) skill finds N+1 queries, chatty I/O, concurrency problems, and design antipatterns in code, diffs, or SQL logs, and suggests a fix for each. `code-reviewer` loads it, and you can also use it on its own.

[`skills/index.json`](./skills/index.json) lists the skills as an OpenCode HTTP skill catalog.

## How the code loop works

1. Send `coder` the approved plan and its scope.
2. Send `code-reviewer` the resulting diff and the same requirements.
3. If the verdict is `REJECTED`, send the required corrections back to the same `coder` session, then review the new diff.

Both agents check code against the same six rules: scope and simplicity, control flow, function contracts, boundaries and reuse, errors and completeness, and SOLID. For example, a function with a third level of nested `if` blocks is a blocking finding.

`code-reviewer` also checks the diff with the `reviewer` skill. Confirmed Critical, High, and Medium antipatterns are blocking, such as a query that runs once per item in a loop over a growing table. Low ones are optional suggestions. `coder` does not load this skill, so it may see these rules for the first time in a rejection.

## How to brief `architect`

Send `architect` four things:

1. **The question:** the open structural decision. "Review the architecture" is too vague. "Should the auth layer own session state or hand it to the cache layer?" works.
2. **What already exists:** decisions that are settled and must not be reopened.
3. **The constraints:** team size, deployment model, existing dependencies, required patterns.
4. **The trigger:** why you are asking now, such as a new feature or coupling you noticed.

You can also send performance or availability targets, such as a latency budget. Without them, `architect` skips that check.

If the question or the current system is missing, `architect` replies `BRIEF_REJECTED: [field] — [what is needed]` and does no work. Each migration step in its report is marked `Ready to implement` or `Blocked`, so you can send ready steps to `coder`.

## Installation

### OpenCode

Load the skills straight from GitHub by adding the catalog to `opencode.json` (project) or `~/.config/opencode/opencode.json` (global):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "https://raw.githubusercontent.com/jazmindestefanogm/jagents/main/skills/"
  ]
}
```

OpenCode has no remote catalog for agents, so copy those files:

```bash
git clone https://github.com/jazmindestefanogm/jagents.git /tmp/jagents
mkdir -p ~/.config/opencode/agents
cp /tmp/jagents/agents/*.md ~/.config/opencode/agents/
```

To use local skills instead of the catalog, also copy `skills/clean-architecture`, `skills/coding`, `skills/code-review`, and `skills/reviewer` into `~/.config/opencode/skills/`.

### Claude Code and other agents

The skills use the standard `SKILL.md` layout:

```bash
mkdir -p ~/.claude/skills
cp -R /tmp/jagents/skills/{clean-architecture,coding,code-review,reviewer} ~/.claude/skills/
```

For the agents, copy the Markdown body below the YAML frontmatter into your tool's subagent format.

## Customizing

- **Models:** the agents have no `model:` line, so they use your session's model. To pin one, add `model: provider/model-id#variant` to the frontmatter.
- **Project rules:** the agents follow your project's `AGENTS.md` or `CLAUDE.md`. Put repository-specific limits there, such as protected branches or folders agents must not edit.
- **Skill updates:** when you change a skill, raise its `version` in `skills/index.json` so OpenCode refreshes its cached copy.

## License

[MIT](./LICENSE)

`agents/architect.md` is adapted from [`ndv-architect`](https://github.com/emb715/neurodiveragents/blob/main/agents/ndv-architect.md) in [emb715/neurodiveragents](https://github.com/emb715/neurodiveragents), Copyright (c) 2026 emb715, [MIT License](https://github.com/emb715/neurodiveragents/blob/main/LICENSE). Changes: renamed, handoffs to other agents replaced with an out-of-scope findings list, and tools converted to OpenCode permissions.
