# bsdf-tools

Measured BRDF data, formatted for stray-light software (FRED, Zemax OpticStudio, and Ansys Speos), plus the MATLAB and Python tools that produce them.

Maintained by the Large Optics Fabrication and Testing (LOFT) group, Wyant College of Optical Sciences, University of Arizona.


## Quick start: get a BRDF file

Pick your software's folder, download the file, and load it as a surface scatter/BSDF property:

| Software | Folder | Format |
|---|---|---|
| FRED | [`data/processed/fred`](data/processed/fred) | `.txt` (FRED tabulated BSDF) |
| Zemax OpticStudio (Non-Sequential) | [`data/processed/zemax`](data/processed/zemax) | `.bsdf` |
| Ansys Speos | [`data/processed/speos`](data/processed/speos) | `.anisotropicbsdf` |

Sample photos are in [`data/images`](data/images), and validation checks of the processed files are in [`data/validation`](data/validation). Each Zemax `.bsdf` header records the sample, instrument, source, angles, contact, and the repo version used to make it.

### Available samples

| Sample | FRED | Zemax | Speos |
|---|:-:|:-:|:-:|
| Aeroglaze Z307 + 9924 primer on aluminum | ✓ | ✓ | ✓ |
| Aeroglaze Z307 + 9929 primer on Al 6061-T6 (12"×12") | ✓ | ✓ | |
| Aeroglaze Z306 (from FRED's built-in model; 6% and 8% TIS) | ✓ | ✓ | ✓ |
| Anoplate AnoBlack EC1 on aluminum | ✓ | ✓ | ✓ |
| Anoplate AnoBlack EC2 on aluminum | ✓ | ✓ | ✓ |
| AnoBlack NiTE on Invar | ✓ | ✓ | ✓ |
| AnoBlack NiTE on Invar (3"×6" control, 2026-09-30) | ✓ | ✓ | |
| AnoBlack NiTE on steel | ✓ | ✓ | ✓ |
| Magic Black on aluminum (scratched sample) | ✓ | ✓ | ✓ |
| Magic Black v3.0 (same scratched sample, less-scratched region; 2026-10-15) | ✓ | ✓ | ✓ |
| Sony IMX455 sensor (anisotropic; multiple stage rotations) | ✓ | ✓ | ✓ |

The isotropic FRED files use a scatter azimuth domain of 0–180°, with mirror symmetry implied. The `_fullAz` files contain the same data with that symmetry written out explicitly, giving 0–360°. They are expected to behave the same in FRED.


## Converting between formats

The scripts are run by editing the `USER INPUTS` block at the top of each one and then running it.

**FRED → Zemax:** [`processing/converters/fred_to_zemax.m`](processing/converters/fred_to_zemax.m) (MATLAB)
1. Set `filepath_fred` and `filepath_zemax`. For multi-wavelength sets, use the `_*nm` wildcard pattern described in the script.
2. Set the interpolation grid (`Az_q`, `Rz_q`) and flags (`ISOTROPIC`, `MULTI_WAVELENGTH`, ...).
3. Fill in the header metadata (sample, scatterometer, source, angles, contact, `repo_version`).
4. Run. The script also computes TIS for the Zemax header.

**Zemax → Speos:** [`processing/converters/zemax_to_speos.py`](processing/converters/zemax_to_speos.py) (Python 3, with `numpy` and `scipy`)
1. Set `filepath_zemax` and `filepath_speos`.
2. Run `python processing/converters/zemax_to_speos.py`.

This script uses a vendored copy of Ansys' open-source [optical-automation](https://github.com/ansys/optical-automation) BSDF converter, located in [`_vendor`](_vendor).


## Adding your own scatterometer data

Raw-to-FRED processing is in [`processing/core`](processing/core). Two instruments are supported:

| Instrument | Main script | Raw data |
|---|---|---|
| J&C RT-300S (Wyant College) | [`rt300s_to_fred.m`](processing/core/rt300s_to_fred.m) | [`data/raw/rt-300s`](data/raw/rt-300s) |
| Blacklab (UA Remote Sensing Group) | [`blacklab_to_fred.m`](processing/core/blacklab_to_fred.m) | [`data/raw/blacklab`](data/raw/blacklab) |

Each main script calls helpers in [`processing/core/util`](processing/core/util): a loader (`load_single_*.m` and `load_multiple_*.m`), a processor (`process_*.m`), a frame conversion (`*_frame_to_fred.m`), and the shared FRED-writing and symmetry utilities. Instrument-specific pre-processing, such as Blacklab stage angles, is in [`processing/preprocessing`](processing/preprocessing).

To add a new instrument:
1. Put the raw data in `data/raw/<instrument>/...`.
2. Write a loader, a processor, and a `<instrument>_frame_to_fred.m` in `processing/core/util`, modeled on the existing ones.
3. Add a `processing/core/<instrument>_to_fred.m` main script.
4. Write the result to `data/processed/fred`, then use the converters above.
5. Open a pull request against the `dev` branch.

Coordinate conventions and format notes are in [`docs/formats`](docs/formats), and instrument documentation is in [`docs/instruments`](docs/instruments). Planned work is in [`docs/development/plans`](docs/development/plans).


## Repo layout

```
_vendor/         local copies of third-party open-source code (archived; not edited)
data/
  images/        photos of measured samples
  processed/     ready-to-use files for FRED, Zemax, and Speos
  raw/           raw (or nearly raw) instrument output
  validation/    checks of the processed files
docs/            formats, instruments, development notes, and references
processing/
  core/          raw → FRED
  converters/    FRED → Zemax → Speos
  preprocessing/ truly raw → nearly raw (e.g., Blacklab voltages → BRF)
supplemental/    related, non-BRDF measurements (surface roughness, reflectance vs. wavelength, Blacklab 3"×6" sample mount CAD)
```

Folders prefixed with `_` (e.g., `_legacy` and `_dev`) are kept as archives.


## Citing

If you use these data or tools, please cite the accompanying paper and the version of this repository you used.

Jacob P. Krell, Nikolaus Anderson, Matthew E. Mavko, et al. "BRDF measurements in support of stray light design for space telescope programs at UA", Proc. SPIE 14215, Optical Manufacturing and Testing 2026, 142150U (9 Oct 2026); https://doi.org/10.1117/12.3114288

```bibtex
@inproceedings{10.1117/12.3114288,
  author       = {Jacob P. Krell and Nikolaus Anderson and Matthew E. Mavko and Cameron C. Ard and Casey Scoggins and Pierre Nicolas and Maggie Y. Kautz and Heejoo Choi and Daewook Kim and Ewan S. Douglas},
  title        = {{BRDF measurements in support of stray light design for space telescope programs at UA}},
  volume       = {14215},
  booktitle    = {Optical Manufacturing and Testing 2026},
  editor       = {Heejoo Choi and Heidi Ottevaere},
  organization = {International Society for Optics and Photonics},
  publisher    = {SPIE},
  pages        = {142150U},
  keywords     = {BRDF, BSDF, scatter, stray light, reflectance, black, optical coatings, Lazuli Space Observatory},
  year         = {2026},
  doi          = {10.1117/12.3114288},
  URL          = {https://doi.org/10.1117/12.3114288}
}


@dataset{Krell_bsdf_tools,
  author    = {Jacob P. Krell},
  title     = {{bsdf-tools: Measured BRDF data for stray light analysis from the Wyant College of Optical Sciences, University of Arizona}},
  version   = {v1.5.2},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.XXXXXXX},
  url       = {https://doi.org/10.5281/zenodo.XXXXXXX}
}
```

The paper's BibTeX file is also in [`docs/references`](docs/references/SPIE_OP_2026.bib). GitHub's **"Cite this repository"** button reads [`CITATION.cff`](CITATION.cff).


## References

1. J. P. Krell et al., "BRDF measurements in support of stray light design for space telescope programs at UA," *Proc. SPIE* **14215**, 142150U (2026). https://doi.org/10.1117/12.3114288
2. M. Duque, MS thesis, Wyant College of Optical Sciences, University of Arizona, [`docs/instruments/rt300s/Maxim Duque MS Thesis.pdf`](docs/instruments/rt300s/Maxim%20Duque%20MS%20Thesis.pdf).
3. RT-300S whitepaper, [`docs/instruments/rt300s/BRDF_Machine_Whitepaper.pdf`](docs/instruments/rt300s/BRDF_Machine_Whitepaper.pdf).
4. Ansys, *optical-automation*, https://github.com/ansys/optical-automation.


## Acknowledgments

A collaboration between the Large Optics Fabrication and Testing (LOFT) group and the Remote Sensing Group (RSG), both at the Wyant College of Optical Sciences, University of Arizona.

- **Jacob P. Krell** (LOFT): maintainer; measurements, processing, and tools
- **Nikolaus Anderson** (RSG): Blacklab measurements, Blacklab training, and RSG lead for this collaboration
- **Matthew E. Mavko** (RSG): Blacklab measurement support
- **Heejoo Choi** (LOFT): technical oversight
- **Daewook Kim** (LOFT): principal investigator

The dataset's authors are its past and current lead maintainers. Measurement and other contributions are credited on the Zenodo record and in the accompanying paper.


## License

[MIT](LICENSE)
