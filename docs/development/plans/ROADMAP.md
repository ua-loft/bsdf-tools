# Roadmap

Planned work for bsdf-tools, in rough priority order. Nothing here is scheduled. The repo works as-is.

**Guiding rule:** any refactor must reproduce the existing files in `data/processed`, within tolerance, before it replaces the current scripts. Correct data and human verification come before tidiness.


## 1. Release v1.5.2

- [ ] Set `date-released` in [`CITATION.cff`](../../../CITATION.cff). The `2026-xx-xx` placeholder fails CFF validation.
- [ ] Update `repo_version` in [`fred_to_zemax.m`](../../../processing/converters/fred_to_zemax.m). It is hardcoded to `v1.5.1` and is written into every Zemax header.
- [ ] Update [`VERSION`](../../../VERSION), which still says `v1.1.0`.
- [ ] Replace `README.md` with `README_dev.md`, and drop the `OLD:` section.
- [ ] Archive on Zenodo, through the GitHub integration (needs `ua-loft` org approval) or a manual upload. Manual uploads ignore `.zenodo.json`, so the metadata goes into Zenodo's form instead.
- [ ] Add the Zenodo DOI to the README (badge and BibTeX) and to `CITATION.cff` (`doi` field). Use the concept DOI, which always resolves to the latest version.


## 2. Housekeeping

- [ ] **Comb through `RTW/`.** It is git-ignored and kept locally only. Decide file by file:
  - **Public:** move it into `docs/`.
  - **Private:** back it up off-repo (UA OneDrive or a private repo).

  Note that the 6 RTW files committed before 2026-11-12 remain in the public `dev` history.
- [ ] Check other tracked files for public suitability, e.g., [`debugging_emails_20260701.pdf`](../../../data/processed/fred/blacklab/aeroglaze/debugging_emails_20260701.pdf) and the meeting notes under [`docs/instruments/blacklab`](../../../docs/instruments/blacklab).
- [ ] Decide whether the `test_blacklab_dev_*` files in [`data/processed/fred/blacklab`](../../../data/processed/fred/blacklab) are public-facing results or development files.
- [ ] **Tiodize (OSIRIS-REx heritage):** confirm the source of any inherited data and get permission before release. Separately, confirm the finish callout of the B5 titanium-anodize control (Grade 2, 12"×12"), i.e., whether it is Tiodize Type II, another vendor's equivalent, or a different process. Keep the two data sets as separate entries even if the specs match.
- [ ] Confirm in FRED that the `_fullAz` and non-`_fullAz` files behave the same, then update the README wording from "expected to" to "do."


## 3. Automation (v1.6 or v2.0, AI-assisted)

- [ ] **Single source of truth for the version.** Scripts read `VERSION` (or `git describe`) instead of hardcoding `repo_version`.
- [ ] **Release script or GitHub Action.** One step that bumps `VERSION`, `CITATION.cff` (`version`, `date-released`, `repository-code`), and any version strings, then tags the release.
- [ ] **Repo-relative paths.** Replace the absolute `C:\Users\...` paths in the scripts' `USER INPUTS` blocks so the scripts run on any machine.
- [ ] **File pickers or a GUI.** Use `uigetfile`/`uiputfile` for raw input and processed output, and possibly a small MATLAB App Designer front end for the full raw → FRED → Zemax → Speos chain.
- [ ] **Per-sample metadata sidecar.** Store the sample name, instrument, source, angles, and contact in a small file (e.g., JSON) next to the raw data, instead of editing it into the scripts. Each processed file then traces back to its raw data and settings.
- [ ] **Batch regeneration and regression check.** One command rebuilds every processed file from raw and compares BRDF and TIS against the committed versions. This guards every item above.
- [ ] **Python dependencies.** Add a `requirements.txt` for `zemax_to_speos.py` (`numpy`, `scipy`).
- [ ] **AI acknowledgment.** Add one to the README once this AI-assisted refactor lands.


## 4. Capability

- [ ] Finish and validate the anisotropic routine. Earlier notes flagged quadrants with missing BRDF values.
- [ ] Direct FRED → Speos conversion. A prototype is archived in [`processing/converters/_dev`](../../../processing/converters/_dev).
- [ ] Multi-wavelength and SWIR Blacklab processing, beyond the current VNIR sets.
- [ ] Generate a per-sample summary table (date, instrument, wavelength, spot size, angles, TIS) from the Zemax headers for the README.
- [ ] Add a `CONTRIBUTING.md` for adding new instruments (expanding the README section).
