---
this_file: PLAN.md
---

# Remaining work

## Providers and consumers

Keep Fly's ten aliases lazy. Each must return the canonical provider object with its metadata and explicit child imports intact. App owns shared UI and Feature helpers, Fontport owns fontParts/UFO support, and Glyport owns Glyphs.app compatibility. Fix consumer setup failures in the affected provider and keep the dependency direction.

When a provider or consuming script changes, compare the examples with the App and Pens imports and run the sibling tests. Have CI check out the four public provider repositories and enable the tests listed in TODO.

## FontLab acceptance

- Check all ten aliases from both released formats on arm64 Python 3.11 through both import forms: canonical metadata and child-module identity. Record artifact hashes, host build and loaded paths, so that a linked checkout cannot hide the installed package.
- Run the released installer in a clean FontLab on macOS and Windows.
- Verify the adapted Feature scripts with `fly.ap.fontui.feature_blocks`; keep Apply, Undo, Redo, save and reopen results with the consuming repositories.

## Paused

Issue 123 and its acceptance backlog stay paused until the owner resumes them.
