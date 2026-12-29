# Diego Alejandro Moreno

Software developer in Monterrey, Mexico. I build C/FFI tooling and Linux utilities, and contribute bug fixes and security reports to open-source projects.

## Projects

- **[blood-bindgen](https://github.com/DiegoCraft26/blood-bindgen)** — Generates [Blood](https://github.com/anomalyco/blood) bindings from C headers and verifies ABI compatibility against C using clang. Available on [PyPI](https://pypi.org/project/blood-bindgen/) and as a GitHub Action.
- **[abrams-coach](https://github.com/DiegoCraft26/abrams-coach)** — Second-monitor coach for Deadlock on Linux/Wayland. Reads HUD state with OCR and writes post-game notes (no memory reading or injection).

## Selected Upstream Work

- **Security advisory — [GHSA-5f9m-fpwp-f43x](https://github.com/omegaup/omegaup/security/advisories/GHSA-5f9m-fpwp-f43x)** (High, `omegaup/omegaup`, Nov 2026)  
  Identified an IDOR vulnerability allowing an identity creator to change another account's password and take over the account.
- **omegaUp** — Member of [`omegaup`](https://github.com/omegaup). Merged fixes across identity handling, localization, and production Terraform: [`omegaup#10519`](https://github.com/omegaup/omegaup/pull/10519), [`#10499`](https://github.com/omegaup/omegaup/pull/10499), [`#10498`](https://github.com/omegaup/omegaup/pull/10498), [`#10496`](https://github.com/omegaup/omegaup/pull/10496), [`#10495`](https://github.com/omegaup/omegaup/pull/10495), and [`prod#83`](https://github.com/omegaup/prod/pull/83).
- **ABI/FFI bug fixes** — Found real C binding mismatches in public Blood projects using `blood-bindgen check` and submitted patches upstream; merged in [`sudu#2`](https://github.com/Bernardxu123/sudu/pull/2), [`sudu#4`](https://github.com/Bernardxu123/sudu/pull/4), and [`bloodmagic#4`](https://github.com/voidfab/bloodmagic/pull/4).

## Links

[omegaUp](https://omegaup.com/profile/DiegoCraft26) · [blood-bindgen on PyPI](https://pypi.org/project/blood-bindgen/) · [LinkedIn](https://www.linkedin.com/in/diegoalejandro26/)
