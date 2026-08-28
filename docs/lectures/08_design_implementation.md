# Lecture 8 — Software Design and Implementation

[:material-file-pdf-box: Download slides (PDF)](../assets/slides/Lecture8_Software_design_and_implementation.pdf){ .md-button .md-button--primary }

## Learning objectives

- Explain cohesion, coupling, information hiding, and dependency direction.
- Apply SOLID principles as reasoning tools rather than slogans.
- Identify maintainability problems (code smells) and refactor safely during implementation.

## Localizing change

Good modular design aims to keep related responsibilities together and reduce unnecessary knowledge between modules. When a requirement changes, fewer components should need coordinated modification.

## Design principles

- **Single Responsibility:** group things that change for the same reason.
- **Open/Closed:** enable common extensions without repeatedly editing stable code.
- **Liskov Substitution:** subtypes should preserve client expectations.
- **Interface Segregation:** avoid forcing clients to depend on operations they do not need.
- **Dependency Inversion:** high-level policy should not be tightly bound to volatile low-level detail.

## Patterns

Patterns are named design knowledge, not code templates. Examples include Strategy, Observer, Adapter, Factory Method, and Dependency Injection.

!!! warning
    Do not add patterns merely to make a design look sophisticated. Additional indirection has a cost.

## From design to implementation: refactoring

Refactoring changes the internal structure of software while preserving externally observable behavior. It is safer when behavior is protected by automated tests and changes are kept small.

### Common smells

- Long method / deeply nested control flow.
- Duplicated logic.
- Large class / too many responsibilities.
- Feature envy and inappropriate intimacy.
- Primitive obsession.
- Shotgun surgery and divergent change.
- Dead code and speculative generality.

## Safe loop

```mermaid
flowchart LR
    T1[Tests green] --> S[Small structural change]
    S --> T2[Run tests]
    T2 -->|green| C[Commit]
    T2 -->|red| F[Fix / revert]
    C --> T1
    F --> T1
```

Code quality should be discussed in context: a smell is a signal to investigate, not an automatic proof of bad design.
