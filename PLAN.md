# Plan: 2026-12-24-state-a-release-rule-for-every-commit-type

Decision: [2026-12-24-state-a-release-rule-for-every-commit-type](docs/decisions/2026-12-24-state-a-release-rule-for-every-commit-type.md)

## Steps

- [ ] Replace `releaseRules` in `.releaserc.json` with the decision's seven rules
- [ ] State in `CONTRIBUTING.md` that `docs:` never releases
- [ ] Delete the two release-rule backlog items, file the bang-breaking item, update the Roadmap
- [ ] Add the CHANGELOG line

## Verification

Run the commit analyzer over sample messages: every custom type and `docs` give no release, `fix` patch, `feat` minor, any `BREAKING CHANGE:` footer major. `just check` and `just commitlint origin/main HEAD` pass.

## Status

Decision accepted; steps not started.
