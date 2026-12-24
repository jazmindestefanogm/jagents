---
name: clean-architecture
description: Clean Architecture layers and dependency rules. Use when designing, writing, or reviewing code structure, deciding where code belongs, or assessing dependency direction.
---

# Clean Architecture

Place each piece of code in the layer that owns its reason to change. Dependencies point inward only: an inner layer never imports from an outer layer.

1. **Entities (domain).** Business rules and invariants that hold no matter which app uses them. Pure code: no framework, database, HTTP, filesystem, or clock access.
2. **Use cases (application).** One operation the system performs, such as "place order". Orchestrates entities and calls ports: interfaces the use case defines for the outside services it needs, such as a repository or a mail sender. Holds no transport or storage details.
3. **Interface adapters.** Controllers, presenters, request/response mappers, and repository implementations. Translate between the outside format (HTTP request, SQL row, message payload) and use-case inputs and outputs. Validate input shape here; enforce business rules in entities or use cases.
4. **Frameworks and drivers.** Web framework setup, database clients, ORM models, queues, CLI entry points, and the composition root that wires concrete adapters into use cases.

Rules:

- **Map to the project first.** Find how the repository already names these layers (folders such as `domain`, `core`, `services`, `handlers`, `infra`) and match new code or recommendations to them.
- **Fix the direction, not the symptom.** When inner code would need something from an outer layer, define a port in the inner layer and implement it in the outer one. Never import a framework or database type into an entity or use case.
- **Only what is needed.** Create or recommend a layer, port, or interface only when a present need uses it. A port is justified when a use case needs an outside service.
