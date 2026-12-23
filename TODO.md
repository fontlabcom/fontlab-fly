---
this_file: TODO.md
---

- [ ] After D43 recovery (exit 79) and admission, check all ten installed aliases in FontLab 9.1 or later from both released formats (Issues 254 and 255). Follow the [native checklist](PLAN.md#fontlab-acceptance).
- [ ] Confirm independent review and test the released installer on macOS and Windows after native admission (Issue 271).
- [ ] Test Feature scripts using `fly.ap.fontui.feature_blocks` on a test font. Check Apply, Undo, Redo, save and reopen.
- [ ] Enable these four provider tests when CI can check out the private siblings.
  - `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[ap-fontlabapp-fontlab-fontlabapp-kerning.batch]`
  - `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[gp-fontlab_glyport-fontlab-glyport-affine]`
  - `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[fp-fontlab_fontport-fontlab-fontport-errors]`
  - `tests/test_aliases.py::test_package_alias_when_real_provider_checkout_present_then_resolves_to_it[pens-fontlab_pens-fontlab-python-pens-recording]`
- [ ] Ask the PyPI owner to confirm the trusted publisher for `fontlab-fly` matches `fontlabcom/fontlab-fly`, `release.yml` and environment `pypi`.
- [ ] When the owner lifts the private Pages hold, verify deployment and the live site from `main:/docs`.
- [ ] Keep Issue 123 paused until the owner resumes acceptance.
