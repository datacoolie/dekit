# Engineering Constraints

## Design

- **KISS and YAGNI.** Choose the simplest design that meets current requirements. Add a boundary, abstraction, or configuration only when the requested behavior needs it.
- **DRY.** Keep one authoritative owner for shared schemas, configuration, state, and business rules. Similar-looking code can stay separate when its responsibilities differ.
- Define how derived and cached state is computed, kept current, and invalidated.
- Do not hide a required initialization or invariant failure behind an optional lookup/default. Getters, lazy access, and compatibility fallbacks are valid when their contract calls for them.
- Access other components through their public contracts.

### SOLID

- **Single Responsibility (SRP) and Separation of Concerns (SoC).** Give each component a cohesive responsibility. Keep ingestion, transformation, validation, orchestration, and I/O responsibilities distinct where their contracts differ.
- **Open/Closed (OCP).** Use an existing extension point when it fits the required variation. Add a wrapper or extension point only for a concrete role such as invariant protection, adaptation, or a supported variation.
- **Liskov Substitution (LSP).** Preserve equivalent semantics across implementations of the same public contract. Verify allowed variation explicitly.
- **Interface Segregation (ISP).** Keep each interface focused on the operations its consumers need.
- **Dependency Inversion (DIP).** When application logic needs to vary independently of infrastructure, make it depend on the contract it needs. Wire concrete dependencies at the entrypoint.

## Implementation

- **Clean Code.** Use names that show intent and side effects. Prefer readable control flow. Document contracts and constraints that are hard to infer from the code.
- Check existing patterns and equivalent modules before adding a file.
- Edit source in place; no side-by-side final/enhanced copies.
- Files over 200 lines signal a possible split, not an automatic failure. Split on meaningful boundaries.
- No placeholders, stub implementations, or fake success paths in shippable code.
- Keep task-related cleanup within authorized scope and verify it. For consequential changes to ownership, contracts, inheritance, or dependency direction, establish the structural outcome and approach before dependent edits; apply existing [authorization and decision-reopening rules](agent-operating-model.md#autonomy).

## Execution

When `<root>/.venv` exists, use it for Python commands and tools it provides. Do not substitute a global Python or another environment.

## Safety

- No secrets in source, artifacts, commits, or examples.
- Preserve user changes; never revert unrelated edits or bypass failing checks.
- Destructive filesystem, Git, database, or cloud operations require explicit authorization.

## Git

One commit contains one coherent change. Do not add AI attribution to commit messages.
