---
this_file: DEPENDENCIES.md
---

# Dependencies

- `hatchling>=1.27` and `hatch-vcs>=0.4` build distributions and derive versions from Git tags.

- `pytest>=8` runs package tests. Package CI pins 8.4.2.

- `fontlab-echopy>=0.1.0`, `typerig>=0.1.0` and `pythonqtside>=0.1.0` supply alias targets.

- fontlab-fontlabapp>=1.2.0: canonical App domain paths for `fly.ap`.

- fontlab-glyport>=1.2.0: canonical `fontlab_glyport` package for the lazy `fly.gp` alias.

- fontlab-fontport>=1.2.0: canonical `fontlab_fontport` package for the lazy `fly.fp` alias.

- fontlab-python-pens>=1.0.0: canonical `fontlab_pens` package for the lazy `fly.pens` alias.

- Native PythonQt: provided by FontLab for qt.

- Standard importlib: lazy alias routing preserving canonical module identity.

- The Python 3.13 docs environment locks fly-january 0.4.0 (remote theme assets), ProperDocs 1.6.7,
  MkDocs 1.6.1, MaterialX 10.1.8 and PyMdown 11.0.1. `src_docs/requirements.txt`
  pins the docs dependencies and their hashes.

- Package CI uses pinned checkout and setup-uv actions with uv 0.13.7.
