# Recognize bang breaking changes in releases

## Problem

`@commitlint/config-conventional` accepts `feat!:` as a breaking change, but the commit analyzer's default angular preset does not parse `type!:`, so such a commit matches no rule and cuts no release instead of a major. Only a `BREAKING CHANGE:` footer counts.

## Outcome

A `type!:` commit cuts a major release.

## Notes

`conventional-changelog-conventionalcommits` is already in `node_modules` transitively, and the analyzer accepts `"preset": "conventionalcommits"`.
