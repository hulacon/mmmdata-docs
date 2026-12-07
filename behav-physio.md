---
title: Behavioral & Physiological Data
parent: Data Acquisition
grand_parent: Dataset Description
nav_order: 2
---

# Behavioral & Physiological Data

## Behavioral Data

Behavioral response data are stored in `beh/` directories within each session.
These files capture task performance outside the BOLD time series (e.g.,
recognition judgments, timeline ordering).

### File format

Each behavioral file consists of a paired TSV and JSON sidecar:

```
sub-##/ses-##/beh/
├── sub-##_ses-##_task-TB2AFC_run-##_beh.tsv
└── sub-##_ses-##_task-TB2AFC_run-##_beh.json
```

### Tasks with behavioral files

| Task | Sessions | Description |
|------|----------|-------------|
| `TB2AFC` | ses-04 through ses-18 | Two-alternative forced choice recognition test |
| `FIN2AFC` | ses-30 | Final session 2AFC recognition |
| `FINtimeline` | ses-30 | Temporal ordering judgment |

Dataset version 1.9.0 does not include transcripts of participants' spoken
recall (`NATretrieval` in ses-19 through ses-28, and the final free recall in
ses-29); see
[What is not distributed](data-organization.md#what-is-not-distributed).

### Key columns (TB2AFC)

`onset`, `duration`, `trial_type`, `modality`, `word`, `image1`, `image2`,
`correct_resp`, `resp`, `resp_RT`, `trial_accuracy`, `enCon` (encoding
condition), `reCon` (retrieval condition), `cueId`, `pairId`, `recog`,
`trial_id`. Read the header of the file for the full set.

## Physiological Data

Physiological recordings are stored alongside functional data in `func/`
directories, using the BIDS `_physio.tsv.gz` + `_physio.json` format.

### Scanner physiological monitoring

Scanner volume-trigger, pulse oximetry, and respiratory signals recorded by the
Siemens PMU system during scanning.

```
sub-##/ses-##/func/
├── sub-##_ses-##_task-TBencoding_run-##_recording-trigger_physio.tsv.gz
├── sub-##_ses-##_task-TBencoding_run-##_recording-trigger_physio.json
├── sub-##_ses-##_task-TBencoding_run-##_recording-pulse_physio.tsv.gz
├── sub-##_ses-##_task-TBencoding_run-##_recording-pulse_physio.json
├── sub-##_ses-##_task-TBencoding_run-##_recording-respiratory_physio.tsv.gz
└── sub-##_ses-##_task-TBencoding_run-##_recording-respiratory_physio.json
```

| Recording | Column | Sampling (Hz) | Source |
|-----------|--------|---------------|--------|
| `recording-trigger` | `trigger` | 1000 | Siemens PMU, ECG1 input (scanner volume trigger) |
| `recording-pulse` | `cardiac` | 500 | Siemens PMU (pulse oximeter) |
| `recording-respiratory` | `respiratory` | 125 | Siemens PMU (respiratory belt) |

Sampling rates and column names are those emitted by the converter
(`physio_dcm.py` in the mmmdata repo, derived from the PMU `SampleTime`
header). The pulse-oximeter file uses the BIDS `cardiac` column name because
pulse oximetry measures cardiac rhythm; it is the only cardiac signal in the
dataset. The PMU's ECG1 input carries the scanner's volume trigger (a two-level
signal switching at the TR), so it is named `recording-trigger` (renamed from
`recording-cardiac` in dataset version 1.5.0). Only the first three
participants have it.
`StartTime` in every sidecar comes from the PMU log's own volume timestamps,
not from the trigger channel. Check `SamplingFrequency` in each
`_physio.json` sidecar rather than relying on this table.

Pulse and respiratory recordings occur in every session type (baseline,
localizer, trial-based, naturalistic, final). Availability varies by
participant and run rather than by session type: it is partial in the first
three participants and near complete in later ones. Read which runs have it
from the files or the catalog.

## Eye-tracking

Eye position and pupil size recorded with an SR Research EyeLink system during
naturalistic movie-watching and free recall sessions.

```
sub-##/ses-##/func/
├── sub-##_ses-##_task-NATencoding_run-##_recording-eye_physio.tsv.gz
├── sub-##_ses-##_task-NATencoding_run-##_recording-eye_physio.json
├── sub-##_ses-##_task-NATretrieval_recording-eye_physio.tsv.gz
└── sub-##_ses-##_task-NATretrieval_recording-eye_physio.json
```

| Recording | Columns | Sampling (Hz) | Source |
|-----------|---------|---------------|--------|
| `recording-eye` | `eye1_x_coordinate`, `eye1_y_coordinate`, `eye1_pupil_size` | 500 or 1000 (see below) | SR Research EyeLink |

The eye-tracker sampling rate is not uniform across sessions: some sessions
were recorded at 500 Hz before a switch to 1000 Hz. The rate is recorded per
file in the `_physio.json` sidecar (`SamplingFrequency`); read it from there.

Eye-tracking data is trimmed to the scan window defined by scanner triggers
(input=255). The `StartTime` in the JSON sidecar corresponds to the first
BOLD volume onset.

Eye-tracking is in the naturalistic sessions (ses-19 through ses-28). Raw
EDF source files are kept in `mmmsourcedata/sub-##/ses-##/eyetracking/`
(outside the BIDS tree; see [Source Data](sourcedata.md)).

## Audio recordings

Verbal free recall recordings are stored in `mmmsourcedata/` and are not
part of the BIDS raw dataset. In-scanner recall is recorded as WAV, with an
M4A backup recording in most sessions; the final free recall (ses-29) is M4A:

```
mmmsourcedata/sub-##/ses-##/audio/
├── recording_mic_YYYY-MM-DD_HHhMM.SS.mmm.wav
├── recording_mic_YYYY-MM-DD_HHhMM.SS.mmm.wav
└── ...
```

Audio recordings are collected during naturalistic free recall runs (ses-19
through ses-28) and the final free recall session (ses-29).
