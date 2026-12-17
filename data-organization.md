---
title: Data Organization
parent: Dataset Description
has_children: true
nav_order: 5
---

# Data Organization

MMMData follows the [Brain Imaging Data Structure (BIDS) v1.9.0](https://bids-specification.readthedocs.io/)
standard. This documentation describes dataset version **1.9.0**; the `CHANGES`
file in the dataset lists what each version changed. Data are organized into
three tiers:

- **BIDS raw**: Converted NIfTI + JSON + events TSV files
- **Source data**: Original DICOMs, PsychoPy output, audio recordings — stored
  outside the BIDS tree at `/gpfs/projects/hulacon/shared/mmmsourcedata/` so
  the BIDS dataset can be shared without exposing PII (see sourcedata.md)
- **Derivatives**: Preprocessed outputs and analysis products (fMRIPrep,
  MRIQC, GLMsingle, contrast maps, pRF maps, stimulus features) — see
  [Derivatives & Preprocessing](derivatives.md)

## What is not distributed

Some material exists but is not part of the dataset as shared:

- **Recordings of participants' voices** from the naturalistic free recall
  (`NATretrieval`) and the final free recall (ses-29). Version 1.9.0 does not
  include transcripts of them either.
- **Original anatomical images**: the T1w and T2w images, and the whole-head
  derivatives made from them, are defaced.
- **Health information** from the enrollment and session questionnaires, and
  personal details in session notes.
- **Source data** (DICOMs, PsychoPy output, EDF files); see
  [Source Data](sourcedata.md).

## Per-Session Scan Inventories (`scans.tsv`)

Each subject/session directory contains a `sub-XX_ses-YY_scans.tsv` file
listing every primary NIfTI scan in that session. These are
[BIDS-standard scans files](https://bids-specification.readthedocs.io/en/stable/modality-agnostic-files.html#scans-file)
extended with custom columns:

| Column | Description |
|--------|-------------|
| `filename` | Relative path to the NIfTI file (BIDS required) |
| `acq_time` | Acquisition timestamp from JSON sidecar |
| `n_volumes` | Number of volumes (4th dimension; 1 for 3D scans) |
| `duration_s` | Scan duration in seconds |
| `n_events` | Row count of matching `_events.tsv` (n/a if none) |
| `physio_trigger`, `physio_pulse`, `physio_respiratory` | Whether each physio recording exists (`trigger` is the scanner volume-trigger channel) |
| `eyetracking` | Whether eyetracking recording exists |
| `has_sbref`, `has_json`, `has_events_json` | Companion file presence |

Custom columns are documented in the BIDS-root `scans.json` sidecar (via
BIDS inheritance). Regenerate with:

```bash
python scripts/build_scans_tsv.py   # from the mmmdata repo, in the project env
```

## Catalog (the way to ask what exists)

The catalog (`inventory/catalog.duckdb`) is a queryable index of the dataset's
raw BIDS files and derivative trees, keyed by BIDS entities
(`sub, ses, task, run, suffix, space, res, desc`, …) plus the tree each file
belongs to and that tree's pipeline version. It is the intended answer to "which sessions exist" and "what
has fMRIPrep covered".

A shared copy does not come with a catalog, because the catalog indexes one
copy at one location. `mmmget`, in the
[mmmdata](https://github.com/hulacon/mmmdata#installing) package, makes one for
your copy the first time you use it and redoes it when the copy changes. It is
kept in your own cache folder (`~/.cache/mmmdata`), so nothing is written into
the dataset. Ask it through Python:

```python
import os
os.environ["MMMDATA_BIDS_ROOT"] = "<your copy of the dataset>"

import mmmget
mmmget.files(dataset="raw", suffix="bold", ext=".nii.gz")   # a table, one row per file
mmmget.files(dataset="fmriprep", subject="##", task="<label>")
mmmget.runs(subject="##", task="<label>")                   # preprocessed runs, ready to load
```

Lab members use the catalog in the working copy, which also covers QC state and
declared expectations.

**Prefer a catalog query to any count written in these docs.** Numbers in
prose go stale silently; this page deliberately does not quote subject
counts, session counts, or per-pipeline completeness.

## Expectations & validation

In the lab's working copy, `expectations/dataset.toml` (not part of shared
copies) declares what the dataset *should* contain — expected tasks, run counts, volume counts, event
structures, physio/eyetracking coverage, and the documented
per-subject/session exceptions. It is ingested into the catalog by
`mmmdata/scripts/catalog_expectations.py`; query the `resolution` view to
compare declared expectations against what is actually present.

> **Older stores — do not use.** `dataset_expectations.toml` (in this docs
> repo) is retained only as a record of the acquisition exceptions in their
> original prose; nothing reads it, and `expectations/dataset.toml` replaces
> it. `inventory/manifest.db` (SQLite) is an earlier aggregate store that is
> not maintained; the catalog (`inventory/catalog.duckdb`) replaces it.

