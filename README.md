# A Local Stereochemistry Audit of Two Public TankBind Test Cases

**A fixed-case technical record, not a general benchmark or a new stereochemistry method.**

This record checks whether five preselected tetrahedral carbon centers in two public PoseBusters test fixtures retain their local orientation when coordinates from the `tankbind` SDFs are compared with the corresponding crystal SDFs **on the same crystal-derived molecular graph and with predetermined atom mappings**. It uses a signed determinant of three ordered heavy-atom neighbor vectors, checks the sign against an SDF text-coordinate rounding envelope, and compares the classifications with RDKit's 3D-based stereochemistry assignment. All five selected centers are **PRESERVED** in both comparisons. These are two fixed cases, not independent statistical samples; no general inference about TankBind's stereochemical accuracy is warranted.

**Record type:** reproducible fixed-case software/technical record · **Archived record version:** `v1.0.0` · **Author:** Sho Miyazaki · **Affiliation:** Independent researcher, Tokyo, Japan. This repository is not a peer-reviewed research article.

## Scope and results

| Public fixture | Preselected carbon centers | Geometric classification | RDKit CIP (crystal → mapped prediction) |
| --- | --- | --- | --- |
| `1MMV_3AR` | `CA` | `PRESERVED` | S → S |
| `1Q1G_MTI` | `C4′`, `C2′`, `C3′`, `C1′` | `PRESERVED` (4/4) | S → S, S → S, R → R, S → S |

For all five centers, the signed determinant and RDKit classifications agree and the **ten** conservative determinant intervals (five crystal and five mapped predicted structures) exclude zero when each input coordinate component is assigned an SDF-text rounding allowance of ±0.00005 Å. The intervals address **text rounding only**, not physical uncertainty or experimental positional error. Full decimal values, intervals, atom indices and comparisons are in [`results/T_primary_results.csv`](results/T_primary_results.csv).

## Relationship to the published PoseBusters results

The [PoseBusters paper's published results table](https://zenodo.org/records/8278563/files/posebusters_paper_results.csv?download=1), when filtered to `dataset=astex`, `method=tankbind`, `post-processing=none`, reports `sp3_stereochemistry_preserved=False` for `1MMV_3AR` and `True` for `1Q1G_MTI`. Here, the **specific 3AR CA center** is classified as locally `PRESERVED` after mapping TankBind coordinates onto the crystal-derived graph. **These are not demonstrated to be the same measurement.** The published table's underlying result-generating SDF files have not been shown to be byte-identical to the fixed test fixtures, nor has the historical PoseBusters verdict been reproduced. See the post-release follow-up below for a later identity-module check on the fixed fixtures. The raw fixed-fixture SDFs also differ in some formal-charge and/or bond-order assignments. The reason for the different 3AR labels remains **undetermined**. **We do not claim a PoseBusters error, a TankBind bug, or resolution of a discrepancy.** See [`provenance/inputs_manifest.md`](provenance/inputs_manifest.md) for the exact filters, data provenance, chemical-graph differences and atom mapping.

## Post-release follow-up: provenance of the 3AR result (14 December 2026)

Saved execution records from a subsequent, bounded investigation document checks of the crystal and TankBind SDF pairs in the [same pinned PoseBusters fixture tree](https://github.com/maabuu/posebusters/tree/1dd61e568d4507b5ab5579e161806447bca3b859/tests/conftest), using the installed PoseBusters 0.7.0 identity module (Python 3.13.1, RDKit 2026.09.1). Each raw SDF was loaded separately with `Chem.MolFromMolFile(path, sanitize=False, removeHs=False)`; the check was `check_identity(mol_pred, mol_true, inchi_options="w")["results"]`. This was an identity-module check, not an end-to-end benchmark rerun. The recorded input SHA-256 values were verified against the pinned fixtures.

| Case | Dataset (CSV) | Published `sp3_stereochemistry_preserved` | Fixed-fixture `stereo_sp3` | Fixed-fixture `stereo_tetrahedral` |
| --- | --- | --- | --- | --- |
| `1MMV_3AR` | `astex` | False | True | True |
| `1Q1G_MTI` | `astex` | True | True | True |
| `6YR2_T1C` | `posebuster` | False | False | False |

The published rows are selected from the linked paper CSV by `method=tankbind`, `post-processing=none`, and the indicated dataset, PDB ID and CCD ID. Both standardized InChI strings were identical within each of the 3AR and MTI pairs; for T1C, the `/t` layer differed. The `stereo_tetrahedral` result combines agreement in the `/t`, `/m` and `/s` layers. A limited reimplementation of the main standardization and layer-comparison steps from the [initial public implementation](https://github.com/maabuu/posebusters/blob/fbe5a34ee7637571072550b544977ecd9aca8425/posebusters/modules/identity.py), run with RDKit 2026.09.1, produced the same InChI strings as the installed identity module for these three pairs. It did not reproduce the complete official validity checks, logging or exception handling, and was not a reconstruction of the historical dependency environment.

The 3AR identity-module result agrees in classification with the local preservation result in the original technical record, although the two checks are not equivalent measurements. The observed methodological differences alone did not explain the published `False` value for the tested fixtures and environment. The exact prediction and reference selection used for the published row, historical software and dependency versions, and mapping from historical evaluation outputs to the published CSV remain unverified. The historical 3AR result has therefore **not** been reproduced or shown to be erroneous.

A provenance inquiry and one follow-up were posted in [PoseBusters Issue #105](https://github.com/maabuu/posebusters/issues/105). As of 14 December 2026, no substantive reply had been received; this does not establish that the requested materials no longer exist. The historical cause remains unresolved, and no further active investigation is planned without new primary evidence.

For input verification, the four 3AR/MTI checksums are in [`provenance/inputs_manifest.md`](provenance/inputs_manifest.md). The additional T1C files are linked below (SHA-256):

- [`6YR2_T1C_crystal.sdf`](https://raw.githubusercontent.com/maabuu/posebusters/1dd61e568d4507b5ab5579e161806447bca3b859/tests/conftest/6YR2_T1C/6YR2_T1C_crystal.sdf): `7b3131242fb9bde95e618745a1d2c32779f2ff675fd1e93e1d23b590fa2de41c`
- [`6YR2_T1C_tankbind.sdf`](https://raw.githubusercontent.com/maabuu/posebusters/1dd61e568d4507b5ab5579e161806447bca3b859/tests/conftest/6YR2_T1C/6YR2_T1C_tankbind.sdf): `16266800b7455f373789eabe662984048302c03774da5ee5d91a72ebca6cbce6`

This dated note is a post-release documentation addendum to the repository's `main` branch, not part of the [archived v1.0.0 release](https://github.com/shomiyazaki-ai/tankbind-local-stereo-case-audit/releases/tag/v1.0.0). It does not change the original two-case, five-center analysis, its results or conclusions. No general TankBind performance or PoseBusters error claim is made.

## Reproduce the archived two-case local analysis

The four input SDFs are **not redistributed** here. Retrieve their exact files from the immutable PoseBusters commit and verify SHA-256 hashes using the source URLs and checksum table in [`provenance/inputs_manifest.md`](provenance/inputs_manifest.md). Two RCSB CCD CIF snapshots were consulted to validate chemical labels; the analysis scripts themselves need only the four SDFs. CCD downloads and audited snapshot hashes are also recorded there.

Recommended verified environment for reproducing the archived result: **Python 3.13.5, RDKit 2025.09.4, NumPy 2.3.5** (Linux; another verified Work environment used Python 3.12.14, RDKit 2026.09.1, NumPy 2.3.5). The original Windows run used Python 3.13.1, RDKit 2026.09.1 and NumPy 2.5.3. This is not a promise of compatibility across arbitrary versions.

```bash
python -m pip install -r requirements.txt
mkdir -p inputs
# Download the four exact .sdf files into inputs/ using provenance/inputs_manifest.md.
# Verify their SHA-256 checksums BEFORE running the scripts.
python analysis/T_primary_analysis.py
python analysis/m7_controls_reconstructed.py
```

**Important:** Run both scripts from the repository **root**. The unchanged primary script expects `inputs/<case>_<kind>.sdf` relative to the working directory, and **writes `T_primary_results.csv` to the current working directory**, not to `results/`. Compare that newly generated CSV byte-for-byte against the frozen [`results/T_primary_results.csv`](results/T_primary_results.csv), without overwriting the archived reference file. For example:

```bash
sha256sum T_primary_results.csv results/T_primary_results.csv
# Expected SHA-256 for BOTH: ba1040997929f83c2b9f9f2f9ee95948a865a9893856bf4a17ba9a771bc810cf
```

On Windows PowerShell, use `Get-FileHash -Algorithm SHA256` instead of `sha256sum`. Check the *output file itself*; the script's final `Python/RDKit/NumPy:` log label currently prints RDKit and NumPy versions, **not the Python version**. The primary script and archived result CSV have been copied without changes; their hashes are in [`provenance/validation.md`](provenance/validation.md).

The Milestone 7 control script is **a later consolidated reconstruction**, not the original set of Windows-executed scripts. Its four checks use the crystal inputs: crystal self-comparison, a tracked atom-order permutation, proper rigid rotation plus translation, and reflection. Passing those controls does not itself establish the correctness of cross-file atom mapping, coordinate transfer, or the determinant rounding envelope. See [`provenance/validation.md`](provenance/validation.md).

## Interpretation and limits

- The archived v1.0.0 local analysis concerns **two fixed cases, five selected centers, fixed local mapping and a common crystal-derived graph**; it does not evaluate all stereocenters in all predictions or the model's error rate.
- The raw crystal and TankBind SDFs are not identical in their original chemical representations. The analysis intentionally preserves the crystal **graph** while substituting mapped predicted **coordinates**; it does **not** reproduce the original PoseBusters chemical-identity or whole-molecule verdict.
- RDKit and signed-determinant checks share the same coordinates, local mapping and reference graph. They are two computational cross-checks, **not independent chemical experiments**.
- The floating-point interval implementation in the original script is not a general-purpose rigorously outward-rounded interval package. For **these fixed coordinates**, a separate decimal-arithmetic audit verified sign stability.
- The archived v1.0.0 analysis did not investigate the cause of the published 3AR `False` entry or include new docking predictions, further cases, or general claims. The subsequent limited investigation is documented separately above.

## Sources, attribution, validation and reuse

- [PoseBusters fixed-source repository](https://github.com/maabuu/posebusters/tree/1dd61e568d4507b5ab5579e161806447bca3b859) (see its own LICENSE and source notices).
- Buttenschoen M, Morris GM, Deane CM. *PoseBusters: AI-based docking methods fail to generate physically valid poses or generalise to novel sequences*. **Chemical Science** (2024), DOI: [10.1039/D3SC04185A](https://doi.org/10.1039/D3SC04185A).
- [PoseBusters paper data record](https://zenodo.org/records/8278563) and [RCSB Chemical Component Dictionary](https://www.rcsb.org/).
- [RDKit documentation](https://www.rdkit.org/docs/source/rdkit.Chem.rdmolops.html).

[`provenance/inputs_manifest.md`](provenance/inputs_manifest.md) records the precise upstream inputs and matching rules. [`provenance/validation.md`](provenance/validation.md) documents the historical vs. later reconstructed controls, computational reruns, evidence levels and limitations. The external source data are **not relicensed** by this repository's MIT license. This record includes AI-assisted code analysis, checking and preparation; the named author remains responsible for the presentation and claims. AI-led checks do not constitute independent human peer review.

**Citation:** See [`CITATION.cff`](CITATION.cff). The Zenodo DOI, once assigned, identifies the frozen release and does not certify peer review or novelty. No DOI is asserted before issuance.
