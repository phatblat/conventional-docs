# State a release rule for every commit type

## Issue

`.releaserc.json` states one release rule, `docs` → patch, which was set while
nothing else triggered a release. The custom lifecycle types (`decision`,
`deploy`, `plan`, `release`, `todo`) are release-neutral only because the
commit analyzer ignores types it does not recognize; nothing states that on
purpose, a cleanup
[2026-09-05-commit-the-session-todo](./2026-09-05-commit-the-session-todo.md)
deferred in its Consequences.

The `docs` rule also never shipped anything. The `release` CI job has failed on
every push to `main` since 2026-09 with `ENONPMTOKEN`: the package was never
published, so npm's OIDC exchange answered 404, and there is no tag, no GitHub
release, and no npm package. With the `NPM_TOKEN` secret now set, the next push
to `main` would analyze all of history and cut v1.0.0, and from then on every
documentation tweak to a draft convention would cut another patch release.

## Status

This is a proposal that is **accepted**.

## Assumptions and Constraints

- `@semantic-release/commit-analyzer` 13.0.1 with its default angular preset.
- A custom rule that matches a commit suppresses the default rules for that
  commit, including breaking → major. When several rules match, the later one
  wins, so a later matching rule overrides an earlier `release: false`.
- The default preset's header pattern, `^(\w*)(?:\((.*)\))?: (.*)$`, does not
  parse `type!:`, so a `feat!:` commit matches no rule and cuts no release.
  Only a `BREAKING CHANGE:` footer counts as breaking.
- The npm package ships the root `*.md` files, `.claude-plugin`, and `skills`,
  so a change to those files changes what users install.
- A `v0.0.0` baseline tag on `main` makes semantic-release analyze only the
  commits after it.

## Argument

Docs never release. **Chosen.** It is the Conventional Commits default, it is
one rule, and it needs no scope discipline: the author who wants users to get
a change to the convention text says so by typing it `fix:` or `feat:`. A
scoped rule, `docs(spec)` and `docs(skill)` → patch, **Rejected**, depends on
scopes nobody enforces. Keeping `docs` → patch while the convention is a draft,
**Rejected**, cuts a release for every tweak, indefinitely.

## Architectural Decision

1. `releaseRules` is exactly, in order: `{"type":"docs","release":false}`,
   `{"type":"decision","release":false}`, `{"type":"deploy","release":false}`,
   `{"type":"plan","release":false}`, `{"type":"release","release":false}`,
   `{"type":"todo","release":false}`, `{"breaking":true,"release":"major"}`.
2. The breaking rule is last because a later matching rule overrides an earlier
   `false`; it keeps a `BREAKING CHANGE:` footer cutting a major on every type.
3. Every other type falls through to the analyzer's defaults: `feat` minor,
   `fix`, `perf`, and `revert` patch, the rest none.
4. A change to shipped convention text (the root `*.md` files and `skills/`)
   that should reach users is `fix:` or `feat:`; `docs:` is for changes that
   need no release.
5. Releases start at 0.x from a `v0.0.0` baseline tag on `main`. 1.0.0 is cut
   by a `BREAKING CHANGE:` commit when the specification leaves draft.

## Consequences

`type!:` is still not recognized, so a `feat!:` commit cuts no release rather
than a major. Authors mark a breaking change with a `BREAKING CHANGE:` footer
until the analyzer's preset is changed.

Commits before `v0.0.0` are never analyzed, so nothing already merged reaches
users until a later `fix:` or `feat:` does.

## Positions

- **Scoped `docs(spec)` and `docs(skill)` → patch.** _Rejected._ The scope is
  unenforced; one unscoped `docs:` commit to the convention text silently
  ships nothing.
- **Keep `docs` → patch while the convention is a draft.** _Rejected._ Every
  tweak cuts a release, with no point at which the rule stops applying.

## References

- [2026-09-05-commit-the-session-todo](./2026-09-05-commit-the-session-todo.md)
  — deferred stating a rule for each custom type.
- [commit-analyzer `releaseRules`](https://github.com/semantic-release/commit-analyzer#releaserules)
  — rule matching and precedence.

## Errata

- 2026-12-24: The Assumptions' "the later one wins" is imprecise: the analyzer
  keeps the highest release type among the matching rules, and a later rule
  replaces an earlier `release: false`. Clause 2's ordering is unaffected.
