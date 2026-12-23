---
this_file: WORK.md
---

# 2026-12-23 — 1.3.11 documentation

Prepared the release notes and checked the install, test, build and release
instructions against this checkout. Only Markdown changed. Ran three existing
workflow and dependency checks and checked local links and changelog history.
The release wording correction passed four focused tests, Ruff and
`git diff --check`.

Next, review the published site in a browser with the fixed light palette.
[TODO.md](TODO.md) tracks native alias and installer checks, Windows
verification, provider CI work and release verification.

## Recorded branch checks at `54ba5db`

The documented Python 3.11 arm64 command passed 36 tests before cleanup
and 34 after removing the two migration tests. The local CI selection passed
30 with four private provider cases deselected. Ruff and all 38 documentation
tests passed after a strict build in a temporary copy. App's installer checker
reported matching Fly and App bytes (`3b8428286c2e` prefix). Instamix differed.
Native acceptance remains open.

## Release and planning housekeeping

The v1.3.9 tag and remote main both pointed to `84d1c76` at verification.
The Tests and Release workflows passed for that commit. Both GitHub release
files matched the PyPI hashes, and the sdist contained the tagged installer
byte for byte.

The release workflow uses the `pypi` environment and GitHub OIDC. The pinned
publisher passed actionlint. All 36 package tests and 38 documentation tests
passed locally.
