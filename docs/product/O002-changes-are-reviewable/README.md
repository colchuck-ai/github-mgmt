# O002: Configuration changes are reviewable before they land

## Who

**People who propose changes** to org configuration (administrators and delegates) and **people who review them**—peers, security, or whoever the org assigns—plus anyone who needs an **audit trail** of *what* was proposed and *what* merged.

## Statement

**Proposed updates** to the organization’s managed configuration are **visible before they take effect** on the live organization, and they **enter the canonical branch** (or equivalent source of truth) through an **agreed, documented process**—for example pull requests with review and merge—not by silent or unilateral edits that bypass scrutiny.

## Why it matters

If configuration could change **without review**, mistakes, policy violations, or abuse could hit the live org **before anyone else sees them**. Reviewable change means **intent is inspectable**, **discussion happens upstream**, and **merged history** reflects what the org actually agreed to adopt.

## Verification

Someone can **see pending proposals** (e.g. on a branch or in a pull request) that **diff** the managed configuration, **comment and request changes**, and **observe that only merged changes** become the basis for what is considered “current” intent in the repo. Stakeholders can **trace from a merged change** back to **who proposed it** and **how it was approved**.

## Non-outcomes

- **Does not** mandate a specific tool (GitHub PRs are an example, not a requirement).
- **Does not** specify **required reviewers**, branch protection rules for this repo, or **how many** approvals are needed—that is policy layered on top of this outcome.
- **Does not** guarantee that **every** GitHub change everywhere is reviewed here—only changes that **flow through this repository** as the vehicle for org configuration.
- **Does not** by itself ensure the live org matches the files after merge (that is [O003](../O003-live-org-matches-declaration/README.md)).
