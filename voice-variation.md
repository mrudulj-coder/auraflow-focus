# Voice variation experiments

**Branch:** `experiment/voice-variation` (for experiments only, not to be merged into `main`)

## Question
Does detection of "Mrudul" and "Excuse me" work equally well across speakers of different genders, ages and pitch?

## Privacy rules
- Ask for consent before recording anyone. For children, get a parent's or guardian's permission.
- Never commit recordings or datasets. This repository is public.
- Use speaker IDs (S01, S02), not names.

## Setup
| Item | Value |
|---|---|
| Laptop and mic | |
| Room(s) | |
| Distance(s) from mic | |
| Model version | |
| Detection threshold | |

## Test speakers (never used for training)
| ID | Gender | Age group | Median pitch (Hz) |
|---|---|---|---|
| S01 | | | |
| S02 | | | |

## Method
1. Measure a baseline with the current model.
2. Change one thing at a time (for example, more varied synthetic voices or pitch-shift augmentation).
3. Rerun the same test set with the same settings.
4. Check false triggers on normal talk and TV.

## Detection results
| Run | Change | Speaker ID | Phrase | Detected / total calls |
|---|---|---|---|---|
| 1 | Baseline | | | |

## False triggers
| Run | Audio type | Hours tested | False triggers | Per hour |
|---|---|---|---|---|
| 1 | | | | |

## Observations


## Limitations
- A few speakers can only suggest a gap, not prove one.
- Pitch shifting imitates only some differences between real voices.
- Repeated tuning on the same test speakers can overfit to them. Keep a few others for a final check.
