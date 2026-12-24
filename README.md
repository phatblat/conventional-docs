# Conventional Docs

[![Pages](https://github.com/phatblat/conventional-docs/actions/workflows/pages.yml/badge.svg)](https://phatblat.github.io/conventional-docs/)

**What Conventional Commits did for commit messages, Conventional Docs does for
a repository's docs: a predictable shape that tools and agents can rely on.**

> Status: draft. Nothing here is versioned yet. Expect the shape to move.

Website: <https://phatblat.github.io/conventional-docs/>

## The idea

Every project keeps a small set of markdown files in git that describe its
intent, its current state, and how it changes. They are the same files in every
repo, at predictable paths, with predictable lifetimes, so that a human or an
agent can walk into any project cold and know where to look.

Two axes decide everything else:

- **Lifetime** — how long a document stays true. Project, living, append-only,
  until done, branch, session, or per-release.
- **Audience** — who reads it. Outsiders and machines read the repo root;
  maintainers read `docs/`.

Why this convention exists, what it is trying to achieve, and what it is
designed to enable: [CHARTER.md](CHARTER.md).

## What's different

The artifacts themselves are not new — a charter, a design document, an ADR
log, a roadmap, a runbook, an incident report each already has a home in some
existing practice, and a repo that adopted all of them piecemeal would end up
with a similar list of files. What this convention adds is three rules about
how those files behave over time:

- **A decision freezes when review ends.** `accept` and `reject` are the last
  writes to a record's body. A correction is a dated line in an append-only
  `## Errata` tail. A reversal is a new record, the superseded record gains
  an Errata pointer, and neither record's status changes. An editable
  decision log answers what the project currently believes, which is the
  Design document's job. A frozen one answers what was decided, when, and on
  what argument.
- **Lifetimes that expire are a commitment to delete.** Expiry is an event
  in the repository rather than a matter of judgment: a Backlog item is
  deleted by the change that implements it, in that pull request, together
  with its Roadmap entry, and an item that will not be implemented is
  deleted rather than kept; a Plan is deleted at `plan: done` and a Todo at
  `todo: clear`, both before merge; a Roadmap item that no longer applies
  is deleted rather than archived. Documentation decays because it only
  ever grows, and binding deletion to an event that was going to happen
  anyway is what keeps those files honest.
- **Bookkeeping commits are net-zero.** A `plan:` or `todo:` commit touches
  only its own artifact, so dropping every one of them leaves the tree exactly
  as it was and a squash merge erases them for free. An agent can checkpoint
  as often as it likes without putting that noise in the history a human
  reads.

## Specification

The normative specification lives at
[`site/content/spec/next/index.md`](site/content/spec/next/index.md). It uses
RFC 2119 keywords and is a draft until version 1.0.0.

## The artifacts

| Artifact  | Small repo   | Graduated                           | Lifetime              | Answers                                            |
| --------- | ------------ | ----------------------------------- | --------------------- | -------------------------------------------------- |
| Charter   | `CHARTER.md` | `docs/charter.md`                   | project               | why it exists, goals, route                        |
| Design    | `DESIGN.md`  | `docs/design.md`                    | living                | what the system is and does _now_                  |
| Decisions | —            | `docs/decisions/YYYY-MM-DD-slug.md` | append-only           | what changed, why, what it cost                    |
| Roadmap   | `ROADMAP.md` | `docs/roadmap.md`                   | living                | what's next, in order                              |
| Backlog   | —            | `docs/backlog/<slug>.md`            | until done            | what one queued item is, in full                   |
| Plan      | `PLAN.md`    | —                                   | one branch / worktree | exact steps for the current decision               |
| Events    | `EVENTS.md`  | `docs/events.md`                    | living                | which lifecycle events the repo's commits announce |
| Runbooks  | —            | `docs/runbooks/<trigger>.md`        | living                | what to do when _x_ fires                          |
| Incidents | —            | `docs/incidents/YYYY-MM-DD-slug.md` | append-only           | what broke, what we learned                        |
| Todo      | `TODO.md`    | —                                   | one branch / worktree | where the work left off                            |

_Events is proposed, not settled: the vocabulary is in use, but `EVENTS.md`
as its home is [still under review](docs/decisions/2026-09-05-give-events-their-own-artifact.md)._

A decision record moves through four states — **draft**, **proposed**,
**accepted**, **rejected** — and each transition is a commit. A _proposed_
decision is the spec. `accept` and `reject` end review and freeze the record's
body: changing your mind is a new decision that supersedes it, and a
correction or a supersession pointer is a dated line in the record's
append-only `## Errata` tail. A rejected record stays in the log; it says
what was considered and why it was refused. The Plan is written from an
accepted decision, committed for backup and handoff, and deleted before
merge. The Todo is the agent's own list, cached in git so a lost session is
recoverable, and deleted the same way.

### Adjacent files

See [Adjacent files](https://phatblat.github.io/conventional-docs/adjacent/) on the website.

### Graduating to `docs/`

See [Graduating to docs/](https://phatblat.github.io/conventional-docs/graduating/) on the website.

### The backlog

See [The backlog](https://phatblat.github.io/conventional-docs/artifacts/backlog/) on the website.

### The changelog

See [The changelog](https://phatblat.github.io/conventional-docs/artifacts/changelog/) on the website.

### The todo cache

See [The todo cache](https://phatblat.github.io/conventional-docs/artifacts/todo/) on the website.

## The loop

```text
intent → Decision (proposed) → review → Decision (accepted)
                                              ↓
   Design updated ← PR merged ← execute ← Plan written
                                Todo cached
   Plan and Todo deleted
```

Thresholds: a PR over ~100 lines, or one that changes behavior, an interface,
or a dependency, needs a Decision. Work spanning more than one session, or
handed to another agent, needs a Plan. Anything smaller just happens.

Each transition is announced by a commit; the vocabulary is in
[EVENTS.md](EVENTS.md).

## Agent instruction files

`AGENTS.md` is the canonical, tool-agnostic instruction file. Tools that read a
different filename get a real file at the root that _includes_ it rather than a
copy or a symlink. For Claude Code:

```markdown
[@AGENTS.md](AGENTS.md)

## Claude Code

<!-- anything Claude-specific -->
```

The `@` in the link text is what Claude Code imports; the link is what humans
click on GitHub. The same idiom pulls `docs/` files into an agent's context on
every session, while a plain link without `@` leaves them to be read on demand.

Agent tooling churns weekly, so this layer is kept out of the core convention
and tracked in a compatibility matrix: per tool, the claim, the version tested,
whether the behavior is documented or merely observed, and when it was last
verified. Rows older than ~90 days render as unverified.

## What this is not

- **Not user documentation.** Tutorials, how-tos, and reference docs are
  [Diátaxis](https://diataxis.fr/)'s territory. Where they overlap, Design is
  explanation/reference and runbooks are how-to.
- **Not a tool.** Like Keep a Changelog, this convention should cost only
  attention. CI checks, the agent skill, and the `doc` binary are optional:
  a repo maintained entirely by hand stays conformant.

## Reference implementation

The `conventional-docs` agent skill (`skills/conventional-docs/SKILL.md`)
teaches coding agents to read, write, and graduate these artifacts, and to
pick up a branch cold from its Plan. It is a plain
[Agent Skills](https://agentskills.io/specification) directory, so it installs
into any agent that reads `SKILL.md`:

```bash
npx skills add phatblat/conventional-docs      # this project; -g for all projects
```

Claude Code installs it as a plugin instead:

```text
/plugin marketplace add phatblat/conventional-docs
/plugin install conventional-docs@conventional-docs
```

Or copy `skills/conventional-docs/` into the agent's skills directory by hand.

## Related and complementary efforts

See [Related and complementary efforts](https://phatblat.github.io/conventional-docs/about/#related-and-complementary-efforts) on the website.

## Development

```bash
just deps       # install pinned tools and dependencies
just check      # formatting, markdown lint, link check
just site-dev   # preview the website at http://localhost:1313/conventional-docs/
```

`just --list` shows every recipe.

## License

MIT © Ben Chatelain
