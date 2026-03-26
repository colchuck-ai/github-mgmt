# O001: Administrators author the org in code

## Who

**Org administrators and delegates** for the colchuck-ai GitHub organization—anyone responsible for deciding how repositories, teams, access, branch protections, and other managed settings are structured.

## Statement

The organization’s **managed configuration** is expressed **here**, in this repository, as **declarative infrastructure-as-code**: readable, diffable, and evolvable in one place instead of scattered across the GitHub UI or private notes.

## Why it matters

When intent lives only in clicks and screens, it is **hard to review**, **easy to lose**, and **impossible to evolve** with the same rigor as application code. Administrators need a **single, version-controlled home** where what the org *should* look like is explicit, so changes can be discussed, audited, and rolled forward or back like any other codebase.

## Verification

An administrator can **open this repository**, **find the declarations** that describe repositories, teams, membership, branch protections, and other settings this repo is responsible for, and **edit or extend** them in code. Another person can **read the same files** and understand **what configuration is intended** without needing to infer it from the live GitHub org alone.

## Non-outcomes

- **Does not** require that every conceivable GitHub setting be represented here—only what this product chooses to manage.
- **Does not** by itself enforce that the live org matches these files (that is [O003](../O003-live-org-matches-declaration/README.md)).
- **Does not** define the review or merge workflow for changes (that is [O002](../O002-changes-are-reviewable/README.md)).
- **Does not** prescribe a specific toolchain or schema beyond “declarative, in-repo configuration” as the medium of record.
