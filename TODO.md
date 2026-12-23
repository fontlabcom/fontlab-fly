---
this_file: TODO.md
---

- [ ] After D43 recovery (exit 79) and admission, check all ten installed aliases in FontLab 9.1 or later from both released formats (Issues 254 and 255). Follow the [native checklist](PLAN.md#fontlab-acceptance).
- [ ] Confirm independent review and test the released installer on macOS and Windows after native admission (Issue 271).
- [ ] Test Feature scripts using `fly.ap.fontui.feature_blocks` on a test font. Check Apply, Undo, Redo, save and reopen.
- [ ] Enable the App test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[ap-fontlabapp-fontlab-fontlabapp-kerning.batch]`
- [ ] Enable the Glyport test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[gp-fontlab_glyport-fontlab-glyport-affine]`
- [ ] Enable the Fontport test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[fp-fontlab_fontport-fontlab-fontport-errors]`
- [ ] Enable the Pens test in CI using the public sibling checkout. `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[pens-fontlab_pens-fontlab-python-pens-recording]`
- [ ] Verify v1.3.11 CI and the GitHub release. Check that the wheel and source archive match the distributions on PyPI.
- [ ] Check the [published documentation](https://code.fontlab.com/fontlab-fly/) in a browser with the fixed light palette and remote theme assets.
- [ ] After qualified main integration, inventory obsolete branches and files. Check worktree attachments and preserve unique work before removal.
- [ ] Keep Issue 123 paused until the owner resumes acceptance.
