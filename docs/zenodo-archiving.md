# Zenodo archive (DOI) and how to add a new version

PeerJ requires the data and code behind an article to be deposited in a
permanent archive. GitHub is not one — a repository can be renamed, made
private or deleted — so the repository is archived on
[Zenodo](https://zenodo.org/), which stores a snapshot and issues a DOI.

## Current record

| | DOI | Contents |
| :--- | :--- | :--- |
| **Concept DOI** (all versions) | [10.5281/zenodo.22740176](https://doi.org/10.5281/zenodo.22740176) | Always resolves to the newest version. Cite this one in the article and in `CITATION.cff`. |
| Version 1.0.0 (September 2026) | 10.5281/zenodo.22740177 | Early snapshot with Vietnamese notebook comments. **Superseded; do not use.** |
| Version 1.1.0 (7 October 2026) | [10.5281/zenodo.23202090](https://doi.org/10.5281/zenodo.23202090) | First submission. **Superseded: its decomposition was fitted on the full series (look-ahead bias).** Identical to GitHub release `v1.1.0` (the ZIP has MD5 `c00fee19f4637fedbb0d1ce8eb382046`). |
| **Version 2.0.0** (December 2026) | to be added | **The version for the first revision.** Identical to GitHub release `v2.0.0`. |

The record was created by a manual upload of a ZIP of the repository, not by
the Zenodo–GitHub integration. New versions are therefore added **manually, as
a new version of the same record**, so that they share the concept DOI above.
Do not create a fresh upload and do not switch on the GitHub integration for
this repository: either would create a second, unrelated concept DOI.

## Adding a new version

Only the owner of the Zenodo record can do this.

1. **GitHub release.** On GitHub, open *Releases → Draft a new release*:
   tag `v2.0.0` (create it on publish), target `main`, title
   `v2.0.0 — leakage-free re-evaluation (first revision)`, and publish
   (for v2.0.0 the release is already created by the maintainers). Download
   *Source code (zip)* from the release page.
2. **New version on Zenodo.** Log in to Zenodo, open
   <https://zenodo.org/records/22740177> and click **New version**.
3. **Files.** Upload the ZIP from step 1. Do not import the files of the
   previous version.
4. **Metadata.** Fill in the form from [`../.zenodo.json`](../.zenodo.json):

   | Field | Value |
   | :--- | :--- |
   | Resource type | Software |
   | Title | Look-Ahead Bias in Decomposition-Ensemble Forecasting: A Leakage-Free Rolling-Origin Re-Evaluation of Multi-Horizon Bitcoin Price Forecasts: code, raw data and results |
   | Publication date | date of the release |
   | Creators | Tran Thai, Hoa — University of Economics, Hue University · Le, Thanh Manh — University of Sciences, Hue University · Nguyen-Dinh, Cuong H. — University of Finance and Marketing, Ho Chi Minh City (contact person) |
   | Description | the `description` field of `.zenodo.json` |
   | Version | 2.0.0 |
   | Licenses | MIT License (code) and Creative Commons Attribution 4.0 International (data, tables, figures, results) |
   | Keywords | the `keywords` of `.zenodo.json` |
   | Related works | *Is supplement to* — URL — `https://github.com/HOAHCE/Decomposition-Ensembles-for-Bitcoin-Price-Forecasting` |

5. **Publish**, then note the new version DOI shown on the record page and
   add it to the table above and to [`../CHANGELOG.md`](../CHANGELOG.md).
6. **Retire the old version.** Either mark it: open the old version, click
   **Edit**, add at the top of its description *"SUPERSEDED: replaced by
   version X.Y.Z (https://doi.org/10.5281/zenodo.NNNNNNNN). The latest version
   is always available at https://doi.org/10.5281/zenodo.22740176."* and
   publish the metadata change. Or, within 30 days of its publication, delete
   it: on its record page choose **Manage → Delete record**; its DOI then
   shows a tombstone page. Deletion cannot be undone.

The metadata of a published version (licences, keywords, description) can be
corrected at any time with **Edit → Publish** without changing its DOI or
files.

## Data availability statement

> The code, raw data and results underlying this article are available on
> GitHub at
> https://github.com/HOAHCE/Decomposition-Ensembles-for-Bitcoin-Price-Forecasting
> and archived on Zenodo at https://doi.org/10.5281/zenodo.NNNNNNNN
> (version 2.0.0; all versions: https://doi.org/10.5281/zenodo.22740176).

## Before each release, check

- [ ] `python code/prepare_data.py --check` passes on `main`, and the notebook's
      leakage tests (Section 7) pass in the published run.
- [ ] The version number is updated in `CITATION.cff`, `.zenodo.json` and
      `CHANGELOG.md`.
- [ ] Authors, affiliations and the corresponding-author email agree in
      `README.md`, `AUTHORS.md`, `CITATION.cff` and `.zenodo.json`.
