# Ship example CI checks and a bootstrap for new repos

## Problem

The convention says `PLAN.md` and `TODO.md` live on one branch at a time and are deleted before merge, and that decision records, event commits and backlog items follow a fixed shape. Nothing in this repository shows how to enforce any of that in CI, so each adopting repository writes its own checks. The wave-rider repository did this for the ephemeral files (an `ephemeral-files` job that fails while `PLAN.md` or `TODO.md` exists at the root, wired into the aggregate `CI` gate) and had to teach its runbooks to expect that red until the `todo: clear` commit. A new repository starts with none of it.

## Outcome

This repository ships copyable example CI checks for the convention, starting with the ephemeral-files check (job YAML, gate wiring, and the runbook wording that accepts the expected red until `plan: done` and `todo: clear`). A quick way to bootstrap them into a new repository exists, for example a `doc` subcommand or a skill step that writes the workflow file and the matching runbook text. Later candidates: commit-type linting, decision-record skeleton and Status checks, and backlog-item shape checks.

## Notes

Reference implementation: wave-rider PR #573 and its decision `2026-12-23-fail-ci-while-plan-or-todo-is-committed`. Open design points: whether the example targets GitHub Actions only, and how it is told which job feeds the aggregate gate, since free-plan private repositories cannot use branch protection and rely on a red check alone.
