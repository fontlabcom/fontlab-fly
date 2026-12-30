---
this_file: AGENTS.md
---

# Fly for FontLab: agent guide

Ten lazy aliases (`fly.fl`, `fly.ap`, ...) that return the exact canonical FontLab
scripting modules. No wrappers and no API emulation.

## Owner priority: functional progress first (2026-11-15)

Future agents must make large, swift advances in working functionality. Prioritize visible user problems and useful, coherent feature increments. This instruction sets the work order and supersedes older requirements to complete exhaustive testing or build test infrastructure before ordinary implementation.

Keep packages coherent and compatible. Check shared APIs, imports and lazy aliases, data formats, dependency direction, object ownership and lifetime, installers, launchers and examples. Update affected providers and consumers together; preserve existing supported behavior and avoid dependency cycles.

During implementation, use the smallest meaningful smoke checks and focused regression tests for the changed behavior and affected package boundaries. Detailed testing, exhaustive coverage, broad performance studies and full acceptance matrices can follow in a later testing pass. Do not let test harnesses, sandbox/supervisor design, repeated unchanged suites, evidence machinery or review paperwork become the main project. Build such infrastructure only when a concrete functional defect or necessary safety constraint requires it.

Record deferred checks and known limits plainly. Do not call untested native, installed or published behavior verified. Keep existing mandatory delivery hooks, preservation rules, licence/privacy obligations, repository exclusions and explicit native/publication holds intact. When one action is held, continue other authorized functional work instead of expanding unrelated infrastructure.

Choose the next substantial useful feature or shared fix and carry its affected providers and consumers together. Timebox supporting investigation; once focused checks establish a usable increment, continue functionality work. Queue detailed testing for a later pass with its concrete remaining checks instead of letting test infrastructure displace product delivery.

## Layout

`src/fly/` is the alias facade. `tests/` covers routing, builds and installed
wheels with stand-ins; `examples/native_smoke.py` checks imports in FontLab.
`skills/` holds agent skills for the FontLab ecosystem. `src_docs/md/` holds the
guide pages, `src_docs/mkdocs.yml` the configuration and `docs/` the generated
site; `tests_docs/` checks the site build and mocked publication.

## Commands

- Tests, from the root:
  `PYTHONPATH="$PWD/src" PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 uv run --python cpython-3.11-macos-aarch64-none --no-project --with 'pytest>=8' python -m pytest -q -p no:cacheprovider`.
  `./test.sh` uses `uv run --no-sync` and needs a prepared environment.
- Lint: `ruff check --no-cache src tests examples` (install Ruff separately).
- The artifact tests build a wheel and an sdist with Hatchling and hatch-vcs.
- Docs: in the hash-locked Python 3.13 environment (`src_docs/requirements.txt`),
  `sh src_docs/build.sh`, then `python -m unittest discover -s tests_docs -v`.
  Never edit `docs/` by hand. Every push to `main` rebuilds the
  [site](https://code.fontlab.com/fontlab-fly/); keep the light palette. The
  documentation workflow has no Pages write permission and makes no Pages request;
  keep the mocked tests for `src_docs/request-pages.sh`.

## Rules

- Target arm64 Python 3.11. A generic `python3.11` can be x86_64; check it.
- Keep aliases lazy: cold Echopy imports can exceed FontLab's fixed five-second
  `run_python` deadline. Native modules can have `__spec__ = None`; keep their
  import metadata and object identity. Do not emulate native modules. Keep every
  alias pointed at its reviewed provider and verify import identity after a
  provider migration.
- `fly.qt` is native PythonQt: widgets are in `QtGui`, `QObject` is in
  `PythonQt.private`. Do not substitute PySide or create another QApplication.
- Import App submodules by their full domain path
  (`import fly.ap.core.history.glyphs as history`).
- Shared UI and helpers belong in fontlabapp, fontParts/UFO code in fontport,
  Glyphs.app compatibility in glyport. Scripts use App through Fly.
- CI clones the provider repositories next to this one and runs the whole suite.
- Native imports persist across calls: remove stale modules only with no live
  handles, and record the loaded paths to see which checkout supplies each target.

## Safety and scope

Read the workspace `AGENTS.md` and `DECISIONS.md` (above this repository) first;
this file adds the repository's own guidance.

- FontRig and TypeRig-Icons are excluded: never read, search, run Git in or
  write to them. TypeRig may be read as a reference; never write to it, and never
  copy its code here without its licence.
- Preserve owner checkouts, branches, indexes, tags, licences, sealed reports,
  archives, recovery data and private data. Never edit, `reset`, `clean`, `stash`,
  pull, rebase or switch an owner's or another agent's checkout. Read Git there
  with `GIT_OPTIONAL_LOCKS=0` and `--no-optional-locks`.
- Do not run a formatter over the repository: some files (such as `install.vfpy`
  and generated data) are pinned by their hash.
- Do not add credentials, private configuration or machine
  paths to the repository.
- Commit, push and tag only when the owner's task asks for it. Never force-push,
  rewrite history or use `--no-verify`.
- The canonical checkout is linked into the owner's FontLab, so a merge there is
  live at the next FontLab start. Work in an isolated clone or worktree. Into the
  FontLab user folder install only released, gated packages, and record the
  previous distribution first so that it can be restored.
- Paused by the owner: Issue 123. Do not restart it. Reconcile the Issue 207
  candidate with later source before promoting it.
- Report FontLab, FontGate, pyfontgate and Proteus defects only as detailed
  issues in [fontlab/fl](https://github.com/fontlab/fl/issues), with suggested code
  changes in the issue. Do not open pull requests there. Never edit the local C++
  source snapshot.

## Live font testing in FontLab (owner instruction, 2026-11-10)

Test, verify and edit in the font that is open in FontLab 9. Don't hold back
because the owner might be working on it. Just work in it. If no font is open,
open a VFJ from `~/Desktop` first (File > Open, or `fontlab.flPackage(path)`
and `flWorkspace.instance().addPackage`). Those VFJs are for agents. Add glyphs,
kerning pairs, elements, contours, masters or anything else the test needs,
and save the files when that helps. This replaces older rules that required an
empty FontLab session or forbade editing open fonts. The serialized
native lock still applies: one native run at a time. Don't quit or restart
FontLab, and don't close fonts from Python, because that has crashed the host.

Never change FontLab preferences, Output folders or global update queues, and do
not clear the Output panel.

## Delivery

Read [PLAN.md](PLAN.md), [TODO.md](TODO.md) and [WORK.md](WORK.md) before work.
Make the smallest complete change for one named task. Find all callers, tests,
fixtures, exports and documentation first. Use graph impact analysis before you
edit a symbol and graph change analysis before you commit; confirm stale or
unknown results against the source. Keep the unchanged 80% coverage gate for each
complete changed production module, and get an independent review before a
milestone commit.

After each round of important changes, integrate it into `main`: fetch
`origin/main`, build on top of it in an isolated branch or worktree, keep both our
work and teammates' work, never discard upstream commits, stage only the reviewed
change, run the checks on the merged result, push, and verify
the remote head and the CI run. A local tracking ref is not proof of delivery.

The workspace `pre-push` hook runs `bash .metaswarm/quality.sh coverage REPO_DIR NAME`
(it sits in the folder that holds the repositories). It refuses uncommitted
changes, looks for new lint errors and runs the tests against the neighbouring
repositories. Keep this and every installed hook active.

Release with `./release.py`: `uvx gitnextver` commits and tags, `./build.py` builds the
tag, then the branch and the tag are pushed together. Every pushed `vX.Y.Z` tag starts
`release.yml`, which makes the GitHub release and publishes to PyPI by trusted publishing.
No PyPI token is needed. `./publish.py` does the same and waits for PyPI; it also repeats a
failed release. The tag is made before the push, so run the gate by hand first. Release
FontLab App before a package that needs a newer App.

Then move verified items from TODO to [CHANGELOG.md](CHANGELOG.md), update PLAN and
continue with the next TODO item until the list is clear; owner pauses stay in force.

Record verified work in [CHANGELOG.md](CHANGELOG.md). [TODO.md](TODO.md) is a
flat list of open checks; [PLAN.md](PLAN.md) holds the larger remaining work.
Keep unrun native and artifact checks open. Before you remove a branch or file,
prove it is integrated, keep unique work recoverable and check for attached
worktrees. `install.vfpy` is shared: keep it byte-identical in every installer
repository.

For delegated work use one writer per worktree and a separate read-only reviewer
(`superpowers:subagent-driven-development`); `codex-delegate` suits bounded tasks.
Delegates never commit, push or tag.

## Isolated successors

Overrides generic bootstrap/MCP.

For graph work in an isolated successor, use the qualified installed CLI or backend with both `GITNEXUS_HOME` and `GITNEXUS_STORAGE_PATH` set to separate task-owned locations before the first invocation, including index discovery and analysis. A private storage path alone can still register the successor in global control files. During ordinary analysis, do not fall back to global MCP defaults, global `list-repos` or global setup/bootstrap, and do not make unreviewed global registry edits. Retain exact command/selected environment and before/after owned metadata; record expected task-owned `.git/info/exclude` additions and preserve unrelated state. If discovery or indexing escapes the owned scope, preserve evidence and obtain independent bounded control-file review before integration. Any necessary recovery must be separately reviewed, use fresh guarded current bytes and reviewed writer coordination, and change only the proven task-owned entry while preserving all other current records and bytes; never restore an old whole global registry.
