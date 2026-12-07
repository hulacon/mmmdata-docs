# MMMData Shared Documentation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24658145.svg)](https://doi.org/10.5281/zenodo.24658145)

> **These docs are best viewed at [hulacon.github.io/mmmdata](https://hulacon.github.io/mmmdata/).**
> This repo contains the source markdown files only; the rendered, navigable version lives at the link above.

Canonical dataset documentation for the Multi-Modal Memory Dataset (MMMData) project.

This repo is consumed as a **git submodule** by:
- [hulacon/mmmdata](https://github.com/hulacon/mmmdata) — rendered on the Jekyll site at `docs/doc/shared/`
- [jhutchin/mmmdata-agents](https://github.com/jhutchin/mmmdata-agents) — read as plain markdown at `docs/shared/`

## Structure

```
Overview
├── study-overview.md              # Study design, participants, scanner
│
├── Experimental Design/
│   ├── experimental-design.md     # Phase overview, shared tasks
│   ├── session-schedule.md        # 30-session canonical schedule
│   ├── tasks-localizer.md         # PRF, fLoc, auditory, tonotopy, motor
│   ├── tasks-trial-based.md       # Paired-associate encoding & cued recall
│   ├── tasks-naturalistic.md      # Movie-watching & free recall
│   └── tasks-final-session.md     # ses-29 behavioral + ses-30 final tests
│
├── Stimuli/
│   ├── stimuli.md                 # Overview, directory structure, assignment
│   ├── stimuli-visual.md          # NSD shared1000 images + COCO metadata
│   ├── stimuli-auditory.md        # Toronto Word Pool (twp1000) audio
│   ├── stimuli-movies.md          # Short films, recall conditions, annotations
│   └── stimuli_features.md        # Computational features (viz2psy)
│
├── Data Acquisition/
│   ├── data-acquisition.md        # Modality summary table
│   ├── mri-sequences.md           # MRI acquisition parameters
│   └── behav-physio.md            # Behavioral, eye-tracking, physiological
│
├── Data Organization/
│   ├── data-organization.md       # BIDS overview
│   ├── file-organization.md       # BIDS directory tree & naming conventions
│   ├── sourcedata.md              # Source data structure
│   ├── derivatives.md             # Derivative trees & what each contains
│   ├── preprocessing-spaces.md    # Output spaces & preprocessing steps
│   └── bidsification.md           # BIDSification pipeline & conversion details
│
├── quality-assurance.md           # QA procedure, IQMs, run-level decision records
│
├── access.md                      # Data access & availability
└── contributors.md                # Project team & affiliations
```

## Contributing

Edit files here, commit, and push to GitHub. **That is the whole workflow** —
a GitHub Action (`.github/workflows/notify-consumers.yml`) fires on every push
to `main` and bumps the submodule pointer in both consumer repos
automatically. Wait a minute or two, then `git pull` in the consumer.

Two rules that matter:

- **Never commit a submodule bump by hand.** The Action owns those commits;
  a manual bump races it.
- **Never push from a submodule checkout** (`docs/shared/` or
  `docs/doc/shared/`). Commit in this clone and push from here.

## What belongs here

These pages describe **the dataset**: how the study was designed and run,
how the data were acquired, converted and preprocessed, and how they are
organised. They are public, and they are meant to stay correct as the
dataset changes. So:

- **No status, no plans.** Nothing here says what is done, in progress,
  blocked or planned, when something ran, or what was deleted. That goes
  stale silently and is the lab's working record, not the dataset's
  description; it lives in the lab's private repo. Describe a pipeline or
  derivative here once its output exists, in the present tense.
- **The shared dataset sets the scope.** What a collaborator receives is
  documented here, and nothing is described as part of the dataset that they do
  not receive. Material that exists but is withheld is listed as such in
  `data-organization.md`, which also states the dataset version these pages
  describe. Check with `share_tree.py docs` in mmmdata. How the study was run is
  in scope whether or not it left files.
- **No results.** Findings from analyses of the data are not published here.
- **No coverage claims.** Which subjects and sessions exist, and what each
  pipeline has covered, is answered by the catalog
  (`inventory/catalog.duckdb`), not by prose. Durable structural facts (how
  many movie stimuli exist, what the task labels are) are fine.
- **Data described generically.** Example paths use `sub-##`, `ses-##`,
  `YYYY-MM-DD` rather than real filenames or acquisition times.
- **No instructions for running the code.** Say what was done to the data, and
  link to [mmmdata](https://github.com/hulacon/mmmdata) for how to run it: its
  guides are in `docs/repo/`, read on GitHub. The site also has a *Tools* section,
  built from mmmdata, for the tools people use on a copy of the dataset; what goes
  there is listed in mmmdata's `scripts/README_DOCS.md`.

## Front matter

Each file includes Jekyll YAML front matter (title, parent, nav_order, and
optionally grand_parent and has_children) for rendering on the mmmdata site.
This is harmless when reading the files as plain markdown.
