# Extend Backlog items with header metadata

## Issue

This decision extends [2026-09-18-graduate-the-roadmap-into-a-backlog](./2026-09-18-graduate-the-roadmap-into-a-backlog.md).

Clause 4 of that decision forbids any metadata fields inside a Backlog item ("no status, priority, assignment, claim, or date field: presence in `docs/backlog/` is the open state, order is the Roadmap's") and clause 5 makes the Roadmap an ordered index of links over `docs/backlog/`. In practice, repositories with active backlogs and agent-driven workflows hit three structural limits under that baseline:

1. **Roadmap link-index merge conflicts.** Every pull request that files, reorders, or ships an item edits the shared Roadmap file, recreating the single-file merge-conflict bottleneck that graduating to `docs/backlog/` was meant to eliminate.
2. **No machine-readable readiness or queue order.** An agent or grooming session picking the next item has no durable way to see relative priority, effort size, prerequisite items, or whether a required decision record has been accepted without re-reading every file and re-judging from scratch.
3. **Owner-led grooming has no schema to operate on.** The `groom-backlog` skill (shipped in `skills/groom-backlog/`) explicitly mentions re-prioritizing, documenting dependencies, and splitting items to unblock work, yet the base Backlog skeleton provides no standard fields for priority, size, dependencies, or decision gates — forcing adopting repositories to invent divergent local extensions.

## Status

This is a proposal that is **awaiting review**.

## Assumptions and Constraints

- [2026-09-18-graduate-the-roadmap-into-a-backlog](./2026-09-18-graduate-the-roadmap-into-a-backlog.md) is currently `proposed` (awaiting review); existing repositories already using the bare Backlog skeleton must remain valid without forced migration.
- A decision record still never links to a Backlog item (the item is deleted when shipped and the link would go stale); a Backlog item may link to a decision record.
- Priority, size, dependency, and decision-gate metadata are durable per-item properties, whereas mutable assignment or worker claims remain out of scope (handled by branch naming or a separate decision).
- `just test-markdown-links` and markdown lint run on every pull request in this repository; any relative decision links in Backlog items must resolve cleanly.

## Argument

An opt-in structured header block (`Priority:`, `Size:`, `After:`, `Decision:`) directly beneath `# <Title>`, paired with decoupling the Roadmap into a themes-only document, is **chosen** over keeping priority in the Roadmap or adding YAML frontmatter.

- **Plain `Key: Value` header lines directly under `# <Title>`. Chosen.** Renders naturally as plain markdown in GitHub and editors, requires no YAML parser in lightweight tooling (`scripts/backlog.py` stays stdlib-only Python), and stays consistent with `PLAN.md`'s `Decision:` line.
- **Keep the Roadmap as an ordered link index. Rejected.** Every pull request that files or deletes an item conflicts on the shared Roadmap file.
- **YAML frontmatter on Backlog items. Rejected.** Adds a parsing dependency (or a fragile subset parser) to stdlib-only scripts, visually hides metadata in some renderers, and diverges from the convention's plain-markdown style across `PLAN.md`, `TODO.md`, and decision records.
- **Make the extended header mandatory for every Backlog. Rejected.** Small repositories with a handful of items get real value from the bare `# Title` / `## Problem` / `## Outcome` skeleton without tracking sizes, dependencies, or decision gates.

## Architectural Decision

1. **Opt-in adoption.** The extended Backlog item schema is opt-in per repository and recorded in the Charter's `## Artifacts` table. Repositories that do not adopt it keep the bare skeleton of [2026-09-18-graduate-the-roadmap-into-a-backlog](./2026-09-18-graduate-the-roadmap-into-a-backlog.md) unchanged.
2. **Header region and strictness.** In an adopting repository, metadata lives between the item's `# <Title>` line and its first H2 heading (`## Problem`). The four recognized keys, in canonical order, are `Priority:`, `Size:`, `After:`, and `Decision:`:

   ```markdown
   # <Title>

   Priority: High
   Size: M
   After: prerequisite-slug
   Decision: [2026-12-25-example](../decisions/2026-12-25-example.md)

   ## Problem

   ## Outcome
   ```

   Every non-blank line in the header region MUST be one of those four keys or an indented continuation of an `After:` line. Each key may appear at most once; duplicate keys, out-of-order keys, and unrecognized header lines are validation errors so mistakes fail loudly rather than silently disappearing.

3. **Priority (`Priority:`).** Every item in an adopting repository carries exactly one `Priority:` line whose value is one of `Urgent`, `High`, `Medium`, `Low`, or `Unprioritized` (the default when filing without an explicit priority). Missing or duplicate `Priority:` lines are invalid.
4. **Themes-only Roadmap.** When a repository adopts `Priority:` on Backlog items, its Roadmap (`ROADMAP.md` or `docs/roadmap.md`) ceases to be a link index over `docs/backlog/`. It either lists ordered high-level themes and links no Backlog items, or is omitted until the repository needs theme-level ordering (relaxing clause 2 of `2026-09-18-graduate-the-roadmap-into-a-backlog` for adopting repositories). Filing, reprioritizing, or deleting a Backlog item touches only that item's file.
5. **Size (`Size:`).** Optional per item: `S` (1 point), `M` (2 points), or `L` (6 points). Work larger than `L` SHOULD be split into multiple items. An item without a `Size:` line is unsized (such as research, unrefined, or owner-only items) and is excluded from automated queue selection.
6. **Dependencies (`After:`).** Optional on a sized item (invalid on an unsized item): a comma-separated list of open Backlog item slugs (indented continuation lines permitted) that must be completed and deleted before this item becomes eligible. An `After:` entry that is empty, duplicated, self-referential, absent from `docs/backlog/`, or part of a dependency cycle is invalid. Deleting an item MUST remove its slug from every dependent item's `After:` line (removing the `After:` line if it becomes empty) in the same pull request. Renaming an item's slug in an adopting repository MUST update every dependent item's `After:` reference in the same pull request.
7. **Decision gate (`Decision:`).** Optional on a sized item (invalid on an unsized item): either `none` (no Decision threshold applies) or a relative link `[<id>](../decisions/<id>.md)` to an existing decision record whose `## Status` section carries one of the four canonical status sentences (`draft`, `proposed`, `accepted`, `rejected`).
8. **Derived readiness state.** An item's derived state is computed deterministically from its header and the repository tree (never stored as a mutable `Status:` field). `invalid: <reason>` applies to any item (sized or unsized); the remaining states apply to sized items:
   - `invalid: <reason>` when any header, link, or graph invariant fails;
   - `waits on <n>` when `After:` names `<n>` open items;
   - `needs decision` when `Decision:` is omitted;
   - `ready` when `Decision:` is `none` or links an `accepted` decision;
   - `decision <status>` when `Decision:` links a `draft`, `proposed`, or `rejected` decision.
9. **Tooling surface.** The bundled `backlog` module (`skills/conventional-docs/backlog.just` and `backlog.py`, and future `doc backlog` commands) supports:
   - `list [priority]` — groups items by priority (`Urgent` first, invalid last), displays `[<Size> <n>pt <state>]` for sized items and `[invalid: <reason>]` for invalid unsized items, and prints a `Sized:` / `ready:` item and point summary when any item is sized;
   - `new <title> [priority] [size]` — writes the skeleton with `Priority:` (defaulting to `Unprioritized`) and optional `Size:`;
   - `next <points> [skip...]` — exits non-zero if any item has validation errors or any `skip` slug is unknown; otherwise prints `<slug> <Size> <points>` for the first `ready` item (ordered by priority, then slug) whose points fit `points` and whose slug is not in `skip`, or `none`.

## Consequences

- Once accepted, `site/content/spec/next/index.md`, `site/content/artifacts/backlog/index.md`, `README.md`, `skills/conventional-docs/SKILL.md`, and the bundled `backlog.just` / `backlog.py` / `test_backlog.py` will be updated to document and ship the opt-in extended schema.
- Adopters running `groom-backlog` or budgeted batch workflows can share one standard schema and one validator instead of maintaining repository-specific forks.
- Repositories that adopt the schema without needing `Size:`, `After:`, or `Decision:` can use `Priority:` alone and leave items unsized until they want point-budgeted or gated selection.
- Items within the same priority level have no manual rank beyond `After:` dependencies and alphabetical tie-breaking by slug; explicit intra-priority ordering is expressed as dependencies rather than numeric ranks.

## Positions

- **Keep `Priority:` out of Backlog items and index them in `ROADMAP.md`.** _Rejected._ Every PR adding, reprioritizing, or completing an item collides on `ROADMAP.md`.
- **Encode priority in subdirectories (`docs/backlog/high/<slug>.md`) or filename prefixes.** _Rejected._ Reprioritizing renames paths and breaks links and `After:` references.
- **Store metadata in YAML frontmatter.** _Rejected._ Requires YAML parsing beyond Python's stdlib for `backlog.py`, hides metadata in some markdown viewers, and breaks consistency with `PLAN.md`'s plain header lines.
- **Add a mutable `Status:` or `Assignee:` header field.** _Rejected._ Readiness is derivable from `docs/backlog/` presence, `After:`, and `docs/decisions/` status; mutable state drifts and causes merge conflicts. Worker claims remain branch-based per clause 7 of `2026-09-18-graduate-the-roadmap-into-a-backlog`.
- **Use numeric story points (`Points: 3`) instead of T-shirt sizes (`S`/`M`/`L`).** _Rejected._ Three coarse buckets (`1`/`2`/`6`) prevent false precision and force anything larger than `L` to be split before work begins.

## References

- [2026-09-18-graduate-the-roadmap-into-a-backlog](./2026-09-18-graduate-the-roadmap-into-a-backlog.md) — the base Backlog decision this proposal extends.
- [skills/groom-backlog/SKILL.md](../../skills/groom-backlog/SKILL.md) — the owner-led grooming trigger whose operations motivated standardizing these fields.
