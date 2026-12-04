# Citation and archiving

Decisions made in November 2026 (v1.5.2) on how this repository is cited and archived, and why. Update this file when a decision changes.


## Summary

| Item | Decision |
|---|---|
| Preferred citation | The SPIE paper (Proc. SPIE 14215, 142150U, 2026), set in [`CITATION.cff`](../../../CITATION.cff) |
| Repository citation | A Zenodo DOI for each release, configured in [`.zenodo.json`](../../../.zenodo.json) |
| Record type | Dataset |
| Publisher | Zenodo |
| Title | *bsdf-tools: Measured BRDF data for stray light analysis from the Wyant College of Optical Sciences, University of Arizona* |
| Authors (creators) | Past and current lead maintainers |
| Other credit | Zenodo contributor roles, the README Acknowledgments, and the paper's author list |


## Rationale

**Cite both the paper and the repository.** The paper carries the scholarly credit and the full author list. The repository version records which files and code someone actually used. GitHub's "Cite this repository" button shows the paper, because it is the `preferred-citation` in `CITATION.cff`.

**Zenodo rather than UA ReDATA.** Both issue DataCite DOIs.
- **Zenodo:** run by CERN. It archives each GitHub release automatically and commits to keeping records for the lifetime of CERN.
- **ReDATA:** run by UA Libraries on Figshare. Its curators review every deposit, it has a 10-year minimum retention, and deposits are manual.

Zenodo was chosen for automatic, per-release archiving and for long-term stability. Do not deposit in both, because two DOIs split citations.

**Dataset rather than software.** The data files are the main deliverable. The processing and conversion scripts are included as part of the dataset.

**Publisher is Zenodo.** DataCite defines the publisher as the entity that holds and archives the resource, which here is the repository. Where the work came from is recorded through affiliations and contributor roles, not the publisher field.

**Title names Wyant College.** In a data citation, "from" refers to where the measurements were made, and the scatterometers (RT-300S and Blacklab) are Wyant College's. Steward Observatory's role (samples and telescope programs) is credited in the Zenodo description.

**Authors are the lead maintainers.** Roles across LOFT and RSG overlap heavily. A maintainer-based rule stays simple as people come and go. Authors accumulate: when maintenance passes to someone new, they are added after the existing authors, and no one is removed. Everyone else is credited by role:

| Contributor | Zenodo role |
|---|---|
| Large Optics Fabrication and Testing (LOFT) | ResearchGroup |
| Remote Sensing Group (RSG) | ResearchGroup |
| Daewook Kim | ProjectLeader (LOFT PI) |
| Heejoo Choi | Supervisor (technical oversight) |
| Nikolaus Anderson | DataCollector (Blacklab measurements and training; RSG lead) |
| Matthew E. Mavko | DataCollector (Blacklab measurement support) |

**What an archived release fixes in place.** Zenodo archives a snapshot of each tagged release. A published version's files cannot be edited or deleted, though its metadata can be. Git history and untagged commits are not archived. Review content before tagging a release.


## Release procedure

1. Update the version in [`VERSION`](../../../VERSION), `CITATION.cff` (`version`, `date-released`, `repository-code`), and `repo_version` in [`fred_to_zemax.m`](../../../processing/converters/fred_to_zemax.m).
2. Review the content for public suitability.
3. Merge `dev` into `main` and tag `vX.Y.Z`.
4. Publish a GitHub release from the tag. With the integration enabled, Zenodo mints a DOI. Otherwise, upload the release zip to Zenodo manually and enter the metadata from `.zenodo.json` in the web form.
5. After the first DOI, add the concept DOI (which always resolves to the latest version) to the README badge, the README BibTeX, and the `doi` field of `CITATION.cff`.


## Continuity

- **The repository** lives in the `ua-loft` GitHub organization, so it does not depend on any one person's account.
- **The Zenodo record** belongs to the account that created it, and the GitHub integration runs under the account that enabled it. Share the record's management with a long-term LOFT member (e.g., the PI) so new versions can still be published after a maintainer leaves.
- **On a maintainer handoff,** update the README Acknowledgments, add the new maintainer as a creator in `.zenodo.json` and `CITATION.cff`, and update this file.
