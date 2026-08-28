# Lecture 10 — DevOps and Code Management

[:material-file-pdf-box: Download slides (PDF)](../assets/slides/Lecture10_DevOps_and_Code_Management.pdf){ .md-button .md-button--primary }

## Learning objectives

- Use commits, branches, and pull requests as coherent records of change.
- Explain continuous integration as a team practice, not merely a CI server.
- Design a basic pipeline with fast feedback and quality gates.

## Commit quality

A useful commit is small enough to understand, has one coherent purpose, and leaves the repository in a valid state when practical.

Good commit messages explain intent:

```text
fix(auth): reject expired password-reset tokens

The reset endpoint previously checked signature validity but not token age.
Add expiry validation and regression tests for boundary cases.
```

## Pull requests and code review

A pull request should make review easier by stating what changed, why, how it was tested, which issue/requirement it addresses, and important risks or design decisions. Review for correctness, clarity, testability, security, maintainability, and consistency — not only syntax.

## Continuous integration

Teams integrate small changes frequently into a shared mainline. Automated checks detect integration problems early.

```mermaid
flowchart LR
    C[Commit / Pull Request] --> B[Build]
    B --> L[Lint / Static Checks]
    L --> U[Unit Tests]
    U --> I[Integration Tests]
    I --> P[Package]
    P --> D[Deploy to test/staging]
```

## Pipeline principles

- Fail fast on cheap checks.
- Keep builds reproducible.
- Avoid hidden manual steps.
- Store configuration as code when practical.
- Protect secrets.
- Make failures visible and actionable.

## DevOps

DevOps emphasizes cooperation between development and operations, automation, observability, shared responsibility, and rapid feedback from production-like environments.
