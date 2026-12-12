---
title: Stimuli
parent: Dataset Description
has_children: true
nav_order: 3
---

# Stimuli

This section describes the stimulus materials used in the MMMData experiment.
Stimuli live in the BIDS root `stimuli/` directory. Events files refer to them
by identifier, not by path: image trials by `mmmId`, word trials by `word` and
`voice`, film trials by `stimulus_id`. The tables in `stimuli/stimulus_registry/`
map each identifier to its file.

## Overview

The experiment uses two main memory paradigms, each with distinct stimulus types:

| Paradigm | BIDS label prefix | Encoding stimuli | Retrieval stimuli |
|----------|-------------------|------------------|-------------------|
| **Trial-based (TB)** | `TB*` | Paired image + auditory word | One pairmate (image or word) as cue |
| **Naturalistic (NAT)** | `NAT*` | Movie clips | Verbal free recall (audio recorded) |

## Directory Structure

```
stimuli/
├── shared1000/                    # Visual stimuli (images + metadata)
│   ├── images/                    # 1,000 PNG files
│   ├── shared1000.csv             # Image index (mmmId, nsdId, cocoId)
│   ├── nsd_stim_info.csv          # Full NSD stimulus metadata
│   ├── coco_annotations.csv       # Per-image COCO metadata
│   └── coco_captions.csv          # Per-caption file (5 per image; 6 for a few)
├── movies/                        # Movie stimuli for NAT encoding
│   ├── movie_files/               # 60 trimmed .mov files
│   ├── movie_cues/                # 60 recall cue images (.jpg)
│   ├── movie_annotations/         # 62 hand-annotated event descriptions (.xlsx)
│   ├── ses-19_encodes/            # Native 16:9 encodes of the two repeated films (see its README)
│   ├── MMM_movies_Sheet1.csv      # Session-by-session movie schedule
│   └── short_films_4_minutes.rtf  # Source notes and links
├── twp1000/                       # Auditory stimuli (spoken words)
│   ├── twp1000.csv                # Word metadata (1,000-word subset)
│   ├── twp_all.csv                # Full Toronto Word Pool metadata
│   ├── echo/                      # Male voice 1
│   ├── nova/                      # Female voice 1
│   ├── onyx/                      # Male voice 2
│   └── shimmer/                   # Female voice 2
├── prf/                           # pRF localizer apertures and display movies
└── stimulus_registry/             # Canonical stimulus_id tables (see stimuli_features.md)
```

## Computational Image Features (viz2psy)

All visual stimuli (shared1000 images, movie frames, and movie cue images) have
been processed with [viz2psy](https://github.com/hulacon/viz2psy), a toolbox
that extracts psychological and perceptual features from images and video.
Output covers memorability, emotion, scene categorization, low-level
statistics, object detection, saliency, aesthetics, semantic embeddings (CLIP, DINOv2), spatial frequency, and
captioning, one CSV per model with a `.meta.json` sidecar documenting feature
definitions and provenance. See
[Computational Stimulus Features](stimuli_features.md) for the store layout.

## Stimulus Assignment

Image–word pairings were **drawn in advance for each subject** (a random
shuffle seeded by the subject number) and stored in the task's trial-sequence
file, which the PsychoPy code reads at run time. Six pairs (the "super
repeats", `sharedId` = 1) are the same for every subject. Each word is spoken
in one voice, the same for every subject, with 250 words per voice. The
sequence file is not part of the dataset: each subject's pairings are in the
`TBencoding` events files, where every trial has its image (`mmmId`), word
(`word`) and voice (`voice`).
