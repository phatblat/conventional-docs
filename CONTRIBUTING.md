# Contributing

This project's documentation follows
[Conventional Docs](https://github.com/phatblat/conventional-docs).

## How a change flows

1. **Decide.** A PR over ~100 lines, or one that alters behavior, a published
   interface, or a dependency, gets a decision record at
   `docs/decisions/YYYY-MM-DD-slug.md` before it merges. A **proposed** record
   is the spec; **accept**ing it freezes the record's body.
2. **Plan.** Work spanning more than one session, or handed off to someone
   else, gets a `PLAN.md` on the branch — the ordered steps to carry out the
   accepted decision — deleted before merge.
3. **Commit.** Commits follow
   [Conventional Commits](https://www.conventionalcommits.org/). Lifecycle
   transitions are announced as `decision:`, `plan:`, `todo:`, `release:`,
   and `deploy:` commits. `docs:` never cuts a release; a change to the
   published convention text (the root `*.md` files and `skills/`) that users should get is
   a `fix:` or `feat:`.
4. **Announce.** A notable user-facing change adds its line to
   `CHANGELOG.md`'s `## [Unreleased]` section in the same pull request as the
   change.

## Where documents live

See [`CHARTER.md`'s `## Artifacts` section](CHARTER.md#artifacts) for where
each document actually lives; most sit at the repository root, but decision
records live under `docs/decisions/`.

`mise.toml` pins every tool this repository uses, and `just` is the only
command surface — prefer adding a recipe over documenting a raw command.
Run `just check` before opening a pull request: it formats, lints markdown
and Rust, checks skill frontmatter, and runs the Rust test suite and the
site's link check. Formatting is owned by the formatter (`just format`);
never hand-format. The website under `site/content/` and
`skills/conventional-docs/SKILL.md` describe the same convention from two
audiences and move together in the same commit whenever one changes;
`README.md` is the overview and changes with them when it states what changed.
