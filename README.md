# Diego Alejandro Moreno

I write developer tools in Python and fix bugs in open source projects. I live in Monterrey, Mexico (UTC-6) and speak Spanish and English (C1).

## Projects

- [blood-bindgen](https://github.com/DiegoCraft26/blood-bindgen) writes [Blood](https://github.com/anomalyco/blood) bindings from a C header, and checks bindings written by hand against the C header. It is on [PyPI](https://pypi.org/project/blood-bindgen/) and runs as a GitHub Action.
- [abrams-coach](https://github.com/DiegoCraft26/abrams-coach) is a second-monitor coach for the game Deadlock. It reads the screen with OCR and suggests what to buy next. It runs on Linux with KDE, and there is a Windows preview.
- [rep-check](https://github.com/DiegoCraft26/rep-check) compares Mexican CFDI 4.0 invoices with their payment complements. It runs [in the browser](https://diegocraft26.github.io/rep-check/) and does not upload the files.

## Merged fixes

- pandas: a segfault in `resample` when a column is named `_cache` ([#73222](https://github.com/pandas-dev/pandas/pull/73222)).
- Wand: wrong `ctypes` types in the ImageMagick bindings, which made `viewbox()` write wrong numbers ([#693](https://github.com/emcconville/wand/pull/693)).
- sherpa-onnx-blood: a crash in source separation that I found with blood-bindgen ([#1](https://github.com/sankity/sherpa-onnx-blood/pull/1)).
- omegaUp: a high severity bug that let an identity creator change the password of any account. I reported it and wrote the fix ([advisory](https://github.com/omegaup/omegaup/security/advisories/GHSA-5f9m-fpwp-f43x), [commit](https://github.com/omegaup/omegaup/commit/ed9bf3144d17c997d778fbc41b93acc490b1fa38)).

## Background

I use coding agents every day and review what they produce. I have not held a formal developer job.

I study philosophy online. Before this I did bilingual phone and chat support at Teleperformance (June to October 2022), trained polling station officials for the Nuevo León electoral institute, IEEPC (2024), and ran a computer sales and repair business (2020 to 2021).
