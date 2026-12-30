---
this_file: src_docs/md/development.md
---

# Development

You can check alias routing and wheel licensing without running FontLab.
To check all ten imports in FontLab, run `examples/native_smoke.py` in a
fresh session with all providers installed.

## Host-free tests

After preparing the [standalone environment](installation.md#standalone-development),
run from the checkout:

```sh
./test.sh -q -p no:cacheprovider
```

The script uses `uv run --no-sync` and needs pytest 8 or later already installed.
The suite builds the wheel and source archive, verifies the licence and NOTICE,
and tests alias routing from the installed wheel with stand-ins. Four tests
check imports from sibling App, Glyport, Fontport and Pens checkouts. Each skips
if its checkout is missing. Package CI clones the checkouts and runs all tests.
The pre-push gate runs the Fly tests and lint.

Current native acceptance must check all ten aliases, both import forms,
canonical metadata and child imports against the final artifacts. Active-font
Feature workflows additionally need owned fonts and Apply/Undo/Redo/save/reopen
proof. Those are separate from this website build.

## Build these pages

Build from the repository root in a separate Python 3.13 environment.

```sh
uv venv --python 3.13 .docs-venv
uv pip install --python .docs-venv/bin/python --require-hashes -r src_docs/requirements.txt
export PATH="$PWD/.docs-venv/bin:$PATH"
sh src_docs/build.sh
python -m unittest discover -s tests_docs -v
```

ProperDocs reads `src_docs/mkdocs.yml` and the Markdown in `src_docs/md`, then
rebuilds `docs/` in strict mode. The lock pins fly-january 0.4.0. Its
`fly-january-remote` theme uses a fixed light palette and supplies the FontLab
menu and footer. The menu labels this guide `Fly`. Search uses MaterialX's local index.
`src_docs/build.sh` defaults `SOURCE_DATE_EPOCH` to the checkout's commit timestamp.
CI captures the source commit's timestamp once and passes it to both builds;
the generated commit's timestamp and later UTC dates do not change the output.

## Main-branch automation

Every push to `main` starts the repository's documentation workflow, including
code-only changes. A first job builds and checks the source commit. If it is
still current, it commits only changed generated `docs` and pushes normally.
A stale run leaves current main untouched; a push failure is a failed run.

A dependent job checks out the resulting immutable commit, rebuilds the entire
site, and requires byte-identical generated output. This second build also
qualifies generated bot commits, whose token push does not recursively trigger
another workflow. Unchanged output keeps the original commit and still gets the
full verification. A passing build qualifies source and output, not deployment.

## Publication

GitHub Pages serves the [Fly guide](https://code.fontlab.com/fontlab-fly/).
The documentation workflow has no Pages write permission and makes no Pages request.

The suite includes mocked tests for `src_docs/request-pages.sh`.
The helper requests a build of the latest default-branch commit. That commit
can change between the source check and the request. Verify the deployed commit
and check the published site in a browser.
