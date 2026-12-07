---
title: Study Overview
parent: Dataset Description
nav_order: 1
---

# Study Overview

The Multi-Modal Memory Dataset (MMMData) is a dense (many observations for a
smaller number of participants) fMRI study being conducted at the University of
Oregon. The goal is to better understand how the brain remembers sights and
sounds and how doing so in traditional, experimental settings (unrelated,
discrete series of trials) relates to doing so in more naturalistic settings
(i.e., watching and recalling a video).

- **Design**: Dense within-subject (many sessions per participant, few participants)
- **Target sample**: six to seven usable subjects; sub-01 and sub-02 are pilots
- **Sessions per subject**: Up to 30 sessions (29 scanned; ses-29 is an out-of-scanner recall session)
- **Scanner**: Siemens MAGNETOM Prisma 3T, University of Oregon
- **BIDS version**: 1.9.0

## Participants

| Subject | Age | Sex | Handedness | Vision |
|---------|-----|-----|------------|--------|
| sub-01, sub-02 | — | — | — | — |
| sub-03 | 20 | M | right | normal |
| sub-04 | 28 | M | right | normal |
| sub-05 | 22 | F | right | corrected |
| sub-06, sub-07, sub-09 | — | — | — | — |

sub-01 and sub-02 are pilots (DICOMs in `mmmsourcedata/archive/pilot/` only)
and are not BIDSified. sub-08 was enrolled but is not part of the dataset.
Query the catalog for coverage.

Demographics (including education, race and sleep) are in `participants.tsv`,
and per-session ratings (sleep, mood, stress and others) are in each subject's
`sub-##_sessions.tsv`. Questionnaire data (VVIQ, final debriefing)
are in `phenotype/`.

Which subjects and sessions exist, and what each pipeline has processed, is
recorded in the catalog (`inventory/catalog.duckdb`); see
[Data Organization](data-organization.md).
