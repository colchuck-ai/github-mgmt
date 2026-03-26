# O003: The live org can match the declared configuration

## Who

**Org administrators and delegates** who need to **roll out** declared configuration to GitHub or **check** whether reality matches what this repository says.

## Statement

Administrators can use a **repeatable process**—not one-off, undocumented clicking—to **apply** what is declared in this repository to the colchuck-ai organization **and/or** to **determine** whether the live organization **matches** that declaration, including **what would change** if they applied it. The **repository remains the source of truth** for intent; the GitHub UI is not treated as the authoritative place to invent or reconcile configuration for what this repo manages.

## Why it matters

If code and live state can **diverge** with no clear way to **converge** or even **see drift**, the repository becomes **documentation that lies**. A repeatable apply or reconcile path makes the declaration **operationally real**: teams can trust that **driving from the repo** is possible and that **gaps** are visible instead of hidden.

## Verification

An administrator can **run or follow** the documented process to **compare** declared configuration to GitHub (plan/diff style) and, when appropriate, **apply** so that targeted settings **align** with the declaration. They can **explain** without ad hoc mystery steps **how** someone new would perform the same check or rollout. Success means the org **can** be brought in line with the repo—not that it is always automatically in sync without human action.

## Non-outcomes

- **Does not** require **continuous** or **automatic** synchronization; periodic or on-demand apply is enough if the process is repeatable.
- **Does not** promise that every GitHub API surface is covered—only what this product’s declaration and tooling support.
- **Does not** replace [O001](../O001-administrators-author-org-in-code/README.md) (authoring in code) or [O002](../O002-changes-are-reviewable/README.md) (review before merge); it assumes declared config exists and is merged through whatever process the org uses.
- **Does not** dictate a specific implementation (Terraform, custom scripts, GitHub App, etc.) as long as the capability is real and documented for operators.
