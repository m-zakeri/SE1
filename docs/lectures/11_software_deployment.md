# Lecture 11 — Software Deployment

[:material-file-pdf-box: Download slides (PDF)](../assets/slides/Lecture11_Software_Deployment.pdf){ .md-button .md-button--primary }

## Learning objectives

- Distinguish continuous delivery from continuous deployment.
- Compare deployment strategies and their risk/rollback trade-offs.
- Explain the role of environments, configuration, and containerization in a reliable release process.

## Delivery vs. deployment

**Continuous delivery** means every change that passes the pipeline is *releasable* on demand. **Continuous deployment** goes further: every change that passes the pipeline is released to production automatically, without a manual approval step.

```mermaid
flowchart LR
    B[Build & Test] --> A[Artifact / Image]
    A --> STG[Staging]
    STG --> APPROVE{Manual approval?}
    APPROVE -->|Continuous Delivery| PROD[Production]
    APPROVE -->|Continuous Deployment: skipped| PROD
```

## Environments and configuration

Promote the same build artifact through environments (dev → staging → production) rather than rebuilding per environment. Externalize configuration (environment variables, secret managers) so the same artifact behaves correctly in each environment without code changes.

## Deployment strategies

| Strategy | Idea | Risk profile |
|---|---|---|
| Recreate | Stop old version, start new version | Simple, but causes downtime |
| Rolling update | Replace instances gradually | No downtime, but mixed versions run briefly |
| Blue-green | Run two full environments, switch traffic | Fast rollback, needs double capacity |
| Canary | Route a small % of traffic to the new version first | Limits blast radius, needs good monitoring |
| Feature flags | Ship code dark, enable behavior at runtime | Decouples deploy from release, adds flag-management cost |

## Containerization basics

Packaging an application with its dependencies (e.g., as a container image) makes deployments reproducible across environments and machines, and is a common foundation for the strategies above.

## Rollback readiness

Every deployment plan should answer: how do we detect a bad release quickly, and how do we revert it with minimal user impact? A release without a rollback plan is a bet, not an engineering decision.

!!! danger
    Never deploy secrets, private keys, or production credentials as plain text in a repository, container image, or CI log.
