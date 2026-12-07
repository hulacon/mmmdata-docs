---
title: BIDSification Pipelines
parent: Data Organization
grand_parent: Dataset Description
nav_order: 6
---

# BIDSification Pipelines

Two automated pipelines convert raw sourcedata into BIDS format:

1. **dcm2bids** — DICOM images to NIfTI + JSON (anatomical, functional, fieldmap, diffusion)
2. **Behavioral** — CSVs, EDF files, and PhysioLog DICOMs to BIDS events, behavioral, and physio files

Both produce files in the same `sub-*/ses-*/` directory tree. Task names must match
across pipelines (e.g. the BOLD NIfTI `task-TBencoding` must have a corresponding
`task-TBencoding_events.tsv`). The pipelines are independent and can run in any order.

Source data is kept outside the BIDS tree and is not part of shared copies; see
[Source Data](sourcedata.md). This page describes what the conversion did. How
to run it is documented with the code, in
[Converting data to BIDS](https://github.com/hulacon/mmmdata/blob/main/docs/repo/conversion.md).

---

## Session Structure

| Session(s) | Type | Prefix | Description |
|------------|------|--------|-------------|
| ses-01 | Anatomy | INIT | Structural MRI, resting-state |
| ses-02, ses-03 | Localizer | — | prf, floc, tone, auditory (varies by subject) |
| ses-04 | TB first | TB | First cued-recall session |
| ses-05–17 | TB middle | TB | Standard cued-recall sessions |
| ses-18 | TB last | TB | Final cued-recall session |
| ses-19–28 | Naturalistic | NAT | Free-recall with movie encoding |
| ses-29 | Behavioral only | — | No imaging (voice memos + behavioral only) |
| ses-30 | Final | FIN | Final memory tests + makeup localizers |

**Task naming convention:** Prefixed by session type —
`TBencoding`, `TBretrieval`, `TBmath`, `TBresting`, `TB2AFC`,
`NATencoding`, `NATretrieval`, `NATmath`, `NATresting`,
`FINretrieval`, `FINresting`, `FIN2AFC`, `FINtimeline`,
`INITresting`, `prf`, `floc`, `tone`, `auditory`, `motor`, `fixation`.

---

## What Each Source Became

| Source | Sessions | BIDS output |
|--------|----------|-------------|
| DICOM images | ses-01–28, 30 | `anat/`, `func/`, `fmap/`, `dwi/` NIfTI + `.json` |
| Cued-recall and math CSVs | ses-04–18 | `*_events.tsv` + `.json` |
| Cued-recall recognition CSVs | ses-04–18 | `*_beh.tsv` + `.json` |
| Free-recall PsychoPy CSVs (encoding, retrieval, math) | ses-19–28 | `*_events.tsv` + `.json` |
| Localizer CSVs and logs | ses-02–04, 30 | `*_events.tsv` + `.json` |
| Final session CSVs | ses-30 | `*_events.tsv` or `*_beh.tsv` + `.json` |
| EyeLink EDF files | ses-19–28 | `*_recording-eye_physio.tsv.gz` + `.json` |
| Siemens PhysioLog DICOMs | ses-01–28, 30 | `*_recording-{trigger,pulse,respiratory}_physio.tsv.gz` + `.json` |
| Voice recordings | ses-19–29 | None: recordings stay in the source data |
| Scan log and session questionnaire | all | `sub-XX_sessions.tsv` |
| Demographics, VVIQ, final debriefing | enrollment, ses-30 | `participants.tsv`, `phenotype/*.tsv` |

---

## Behavioral, Eye-Tracking and Physio

### Which eye-tracking files were converted

Not every EyeLink EDF file is usable. For each file, the conversion:

1. Extracts scanner trigger pulses (discrete input value 255, every 1.5s = TR)
2. Trims to the scan window (first trigger to last trigger)
3. Computes gaze and pupil viability separately within the scan window
4. Includes a file if gaze OR pupil reaches 60% valid samples

Results for the first three participants:

| | sub-03 | sub-04 | sub-05 | Total |
|---|:--:|:--:|:--:|:--:|
| gaze+pupil | 6 | 25 | 6 | 37 |
| pupil_only | 18 | 1 | 17 | 36 |
| exclude | 6 | 3 | 5 | 14 |
| Total | 30 | 29 | 28 | 87 |

**73 included** (37 gaze+pupil + 36 pupil_only), **14 excluded** (all retrieval
runs where both channels fall below 60%).

Key patterns:
- **sub-04:** Reliably good (25/29 gaze+pupil)
- **sub-03:** Systematic calibration issues — pupil tracked but gaze mapping failed (18 pupil_only)
- **sub-05:** Gaze lost after 500→1000 Hz switch at ses-23; pupil remains usable (17 pupil_only)

### Which scanner physio files were converted

Siemens PhysioLog DICOMs contain PMU waveform data embedded in DICOM private tag
`(7FE1,1010)`. Each DICOM has 5 sections (ECG, PULS, RESP, EXT, ACQUISITION_INFO).
The conversion extracts them and resamples to uniform time series.

Each recording was classed by how much of the scan it covers:

| Status | Count | Description |
|--------|-------|-------------|
| COMPLETE | 208 | Recording covers >=90% of scan duration |
| PARTIAL | 24 | 50–90% coverage |
| TRUNCATED | 7 | <50% coverage |
| INFO_ONLY | 372 | Metadata stubs only — no waveform data (connectivity issue) |

Only COMPLETE and PARTIAL recordings were converted (232). Each produced three files:
- `_recording-trigger_physio.tsv.gz` + `.json` (ECG1 input = scanner volume trigger, 1000 Hz)
- `_recording-pulse_physio.tsv.gz` + `.json` (pulse ox, 500 Hz)
- `_recording-respiratory_physio.tsv.gz` + `.json` (resp belt, 125 Hz)

StartTime in JSON sidecars is relative to the first BOLD volume, computed from
ACQUISITION_INFO volume timing.

---

## Images

[dcm2bids](https://unfmontreal.github.io/Dcm2Bids/) converted the DICOM images,
using a config generated for each session from its place in the
[schedule](#session-structure).

### Fieldmap Matching

Three scenarios for fieldmap-to-EPI assignment:

| Scenario | Condition | Strategy |
|----------|-----------|----------|
| A | SeriesDescription contains encoding/retrieval suffix | Match by SeriesDescription alone |
| B | Generic descriptions (e.g. `se_epi_ap`) | Match by SeriesNumber, read from the DICOM directories |
| C | Extra fieldmaps (re-entry, protocol restart) | Series numbers set by hand for that session |

### Sessions that departed from the schedule

In the first three participants, these sessions needed settings of their own:

**Sub-03:** ses-02 (localizer), ses-03 (localizer), ses-10 (re-entry → 3 fmap groups),
ses-30 (final: SeriesNumber disambiguation for FINretrieval runs 1-2)

**Sub-04:** ses-02 (localizer), ses-03 (localizer, no floc), ses-04 (6 prepended
fLOC runs split across fmap groups), ses-20 (`attempt2` protocol name),
ses-30 (final: standard structure)

**Sub-05:** ses-02 (localizer), ses-03 (localizer, re-entry), ses-05 (re-entry → 3
fmap groups), ses-19 (3 fmap groups with duplicate descriptions), ses-24
(duplicate run1 series, SeriesNumber needed), ses-30 (final: hybrid fmap matching)

---

## Validation

The conversion was checked once, against files made independently of it:

- **Behavioral:** 532 event files written by standalone scripts. Files with the
  same columns were compared in full, with a tolerance of ±0.001 s. Files that
  shared only some columns were compared on those. The rest were compared by row
  count and flagged for manual review. All files matched or differed by design (the
  conversion writes fewer, more focused events).
- **Images:** the generated dcm2bids configs were compared with configs written by
  hand.

The reference files are not kept with the dataset.

---

## BIDS Output Structure

```
sub-XX/
  ses-YY/
    anat/    ← dcm2bids (T1w, T2w)
    func/    ← dcm2bids (BOLD NIfTI) + behavioral (events/physio TSVs)
      sub-XX_ses-YY_task-TBencoding_run-01_bold.nii.gz        ← dcm2bids
      sub-XX_ses-YY_task-TBencoding_run-01_events.tsv          ← behavioral
      sub-XX_ses-YY_task-TBencoding_run-01_events.json         ← behavioral
      sub-XX_ses-YY_task-TBencoding_run-01_recording-eye_physio.tsv.gz     ← behavioral
      sub-XX_ses-YY_task-TBencoding_run-01_recording-trigger_physio.tsv.gz ← behavioral
      sub-XX_ses-YY_task-TBencoding_run-01_recording-pulse_physio.tsv.gz   ← behavioral
      sub-XX_ses-YY_task-TBencoding_run-01_recording-respiratory_physio.tsv.gz ← behavioral
    beh/     ← behavioral (recognition, timeline)
      sub-XX_ses-YY_task-TB2AFC_run-01_beh.tsv
    dwi/     ← dcm2bids
    fmap/    ← dcm2bids
  sub-XX_sessions.tsv           ← scan log and session questionnaire
participants.tsv                ← demographics form
phenotype/
  vviq.tsv
  final_debriefing.tsv
```

---

## Protocol-to-Task Mapping

Used for both the images and the PhysioLog DICOMs.

| DICOM protocol pattern | BIDS task | Session type |
|------------------------|-----------|-------------|
| `cued_recall_encoding_runN` | TBencoding | ses-04–18 |
| `cued_recall_retrieval_runN` | TBretrieval | ses-04–18 |
| `cued_recall_math` | TBmath | ses-04–18 |
| `cued_recall_resting` | TBresting | ses-04–18 |
| `free_recall_encoding_runN` | NATencoding | ses-19–28 |
| `free_recall_retrieval_runN` | NATretrieval | ses-19–28 |
| `free_recall_math` | NATmath | ses-19–28 |
| `free_recall_resting` | NATresting | ses-19–28 |
| `Resting_baseline` | INITresting | ses-01 |
| `Resting` | FINresting | ses-30 |
| `fixation_calibration` | fixation | ses-30 |
| `final_cued_recall_runN` | FINretrieval | ses-30 |
| `localizer_prf_runN` | prf | ses-02–03 |
| `localizer_floc_runN` | floc | ses-02–04 |
| `localizer_tone` | tone | ses-02–03 |
| `localizer_auditory*` | auditory | ses-02–03, ses-30 |
| `localizer_motor_runN` | motor | ses-30 |

---

## Known Edge Cases

- **sub-04/ses-22:** EDF filename `s4s4s1r` is a typo (should be encoding run 1)
- **sub-03/ses-24:** Three EDFs mislabeled as retrieval; two are actually encoding, and were converted as encoding
- **sub-04/ses-20:** Retry protocol `free_recall_retrieval_run1_attempt2`, converted as run 2
- **sub-05/ses-24:** Duplicate `free_recall_retrieval_run1` series; the run was selected by SeriesNumber
- **sub-05/ses-02 aborted floc_run1:** Scanner started `localizer_floc_run1` (Series 27, 5 volumes) then aborted and restarted as a new series (Series 30, 208 volumes). Both share the same `ProtocolName`. The floc runs were converted from Series 30, 34 and 38, the complete acquisitions.
- **PhysioLog stubs:** 372 of 611 PhysioLog DICOMs are info-only (no waveform data due to connectivity issues), and were skipped
- **Truncated PhysioLogs:** 7 files with <50% coverage, not converted

---

*Counts on this page are from the original conversion run; the catalog has
current file counts.*
