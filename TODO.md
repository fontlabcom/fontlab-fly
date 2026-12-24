---
this_file: TODO.md
---

- [ ] In FontLab 9.1 or later, check all ten aliases, both import forms and child-module identity, from the released wheel and source archive (Issues 254, 255). See the [native checklist](PLAN.md#fontlab-acceptance).
- [ ] Confirm the independent installer review and run the released installer in a clean FontLab on macOS and Windows (Issue 271).
- [ ] Test Feature scripts that use `fly.ap.fontui.feature_blocks` on a test font: Apply, Undo, Redo, save and reopen.
- [ ] Enable the App test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[ap-fontlabapp-fontlab-fontlabapp-kerning.batch]`
- [ ] Enable the Glyport test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[gp-fontlab_glyport-fontlab-glyport-affine]`
- [ ] Enable the Fontport test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[fp-fontlab_fontport-fontlab-fontport-errors]`
- [ ] Enable the Pens test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[pens-fontlab_pens-fontlab-python-pens-recording]`
- [ ] Check the [published documentation](https://code.fontlab.com/fontlab-fly/) in a browser with the light palette.
- [ ] Inventory obsolete branches and files; check worktree attachments and keep unique work before removal.
