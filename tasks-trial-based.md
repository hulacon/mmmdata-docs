---
title: Trial-Based Memory Tasks
parent: Experimental Design
grand_parent: Dataset Description
nav_order: 3
---

# Trial-Based Memory Tasks (ses-04 to ses-18)

Paired-associate memory paradigm. During encoding, a single word is played
through headphones (from the Toronto Word Pool) while an image is presented on
screen (from NSD shared1000). Image–word pairings are randomly assigned per
subject, except for the six super-repeat pairs, which are the same for every
subject. During cued recall, one pairmate is presented and the participant must
recall the other.

| BIDS task label | Description |
|---|---|
| `task-TBencoding` | Paired image + word encoding (3 runs per session, ses-04 to ses-17; ses-18 has no encoding) |
| `task-TBretrieval` | Cued recall with one pairmate as cue (4 runs per session; 2 in the first and last trial-based sessions, ses-04 and ses-18) |
| `task-TBmath` | Math distractor task |
| `task-TBresting` | Resting state between task blocks |
| `task-TB2AFC` | Two-alternative forced-choice recognition (`beh/`, no BOLD) |

These are the labels in the files. The `TB*` prefixes were applied during
BIDSification.

## Encoding
- Task: "How well are you able to associate the word with the image?" Select 1 if it was not at all, 2 for somewhat, and 3 for very well. In the events, `resp` records the button codes `6`, `7`, `8` for ratings 1, 2, 3.
- Conditions: one pair presented once ("single"), one pair presented three times ("repeats"), sequence of pairs (x3) presented three times ("triplets"), and pairs presented three times every session ("super repeats")
- The image was shown on the screen for 3s, followed by a fixation dot for 1.5s. Each run has a 9 s lead-in, then 65 trials of 4.5 s: 61 image–word trials and 4 blank fixation trials.
- The session's three runs hold 183 image–word trials presenting 77 distinct pairs: 24 singles (presented once), 23 repeat pairs, 24 triplet pairs (8 sequences of three) and 6 super-repeat pairs (each presented three times).
- Images were drawn square at **0.6 × screen height** (PsychoPy `height` units, full-screen). That is 648 × 648 px on a 1920 × 1080 display, the size the film-session logs record. The trial-based logs do not record the display size themselves. See [Movie Stimuli](stimuli-movies.md#on-screen-presentation) for how films compare.

## Cued Recall
- Task: "Please retrieve the image/word associated with the word/image cue as vividly as possible, and rate the vividness of your memory." Select 1 for least vivid, 2 for somewhat vivid, and 3 for most vivid. In the events, `resp` records the button codes `6`, `7`, `8` for ratings 1, 2, 3.
- Conditions: within session for if the participant saw that pairmate during that fMRI encoding session and across session for if the participant saw that pairmate in the previous fMRI session.
- There are four retrieval runs per session: in two the participant was given the word and had to retrieve the image, and in the other two the image was the cue and the word was retrieved (run order varies by session). The first trial-based session (ses-04) has two runs testing within-session pairs only, and the last (ses-18, which has no encoding) has two runs testing across-session pairs only; each has one run per cue type.

## 2-AFC
- Shown two images on the screen and heard a word. "Which image was paired with the word?" 1 for high left image confidence, 2 for low left image confidence, 3 for right image low confidence, and 4 for right image high confidence.
- Conditions: image-word pairs also fell within the within session and across session conditions.

## Fixation Calibration Task
- The trial-based sessions contain no calibration run in the dataset. The eye-tracking calibration run (`task-fixation`: a 75 s video, 15 s of instructions then 60 s of following a moving fixation cross with the eyes) was acquired in the final session; see the [localizer page](tasks-localizer.md#fixation-task-fixation).
