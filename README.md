[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001739-blue)](https://doi.org/10.82901/nemar.nm001739)

# Raw EEG data of Schoknecht and Vasishth (2026)

## What this dataset is

BIDS (raw) EEG dataset: Raw EEG data of Schoknecht and Vasishth (2026). This deposit contains 98 participants (`sub-0001` through `sub-0100`, with literal `sub-006` and absent `sub-0073`), 0 session directories, and 98 BrainVision EEG recordings for task `questions`. Source record: https://zenodo.org/records/23192855.
This repository contains the EEG data of the experiment using comprehension questions. The companion experiment using acceptability judgments is available under https://zenodo.org/records/17178030.

- **Participants:** 98 (`sub-0001`..`sub-0005`, `sub-006`, `sub-0007`..`sub-0072`, `sub-0074`..`sub-0100`), listed in `participants.tsv`
- **Sessions:** 0 session directories (`sub-*/eeg/` stored directly under each subject folder)
- **Recordings:** 98 continuous BrainVision EEG recordings (`*_task-questions_eeg.{vhdr,vmrk,eeg}`)
- **Total recording duration:** 110.1060 hours (396,381.5440 s across all 98 recordings)
- **Channels:** 31 channels per recording in every `*_channels.tsv` and `*_eeg.json` (`EEGChannelCount=31`; 25 scalp EEG electrodes plus 6 EOG channels `VEOGlo`, `VEOGro`, `HEOGli`, `HEOGre`, `VEOGlu`, `VEOGru`, all typed as `EEG`)
- **Sampling rate:** `500.0` Hz across all 98 recordings
- **Events:** 98 `*_events.tsv` files (159 distinct integer `value` trigger codes mapping 1-to-1 to `Stimulus/S*` `trial_type` labels, with shared `*_events.json` column descriptions) and companion `.vmrk` marker files

## Citation and contact

Schoknecht, Pia, Vasishth, Shravan. "Raw EEG data of Schoknecht and Vasishth (2026)". https://zenodo.org/records/23192855. This deposit is a signal-identical BIDS conversion of that release.

## Source
- **Upstream record:** Raw EEG data of Schoknecht and Vasishth (2026), https://doi.org/10.5281/zenodo.23192855 (CC-BY-4.0, Version `2026-10-06`).
- **Zenodo concept DOI:** https://doi.org/10.5281/zenodo.18746363
- **Associated preprints:** Schoknecht & Vasishth (2026), https://doi.org/10.31234/osf.io/3b27u_v1; Schoknecht et al. (2025), https://doi.org/10.31219/osf.io/y8jf6_v3

## Ethics and licence

The experiment was approved by the Institutional Review Board of the University of Potsdam (project number 08/2021). Participants gave written informed consent. See Schoknecht & Vasishth (2026), https://doi.org/10.31234/osf.io/3b27u_v1, and Schoknecht et al. (2025), https://doi.org/10.31219/osf.io/y8jf6_v3.

The dataset is distributed under the `CC-BY-4.0` licence (see `LICENSE`).

## What was converted
- Every BrainVision EEG recording found in the upstream Zenodo release is converted one-to-one into a BIDS recording without altering signal values. Because the original filenames do not use BIDS entities, subject and task labels (`sub-0001`..`sub-0100`, with literal `sub-006` and absent `sub-0073`; `task-questions`) were assigned one-to-one from the upstream release files and documentation.
- BrainVision files (`.vhdr`, `.vmrk`, `.eeg`) retain original signal data and marker positions; markers are also exported in `*_events.tsv`.
- Anonymisation edit in BrainVision marker files: the acquisition date/time field of the `New Segment` marker is set to `19000101000000000000` in all 98 `.vmrk` files; marker positions, types, and descriptions are unchanged.
- The free-text `[Comment]` block of the BrainVision headers (amplifier set-up and impedance table) was emptied (keeping the `[Comment]` section header) in all 98 `.vhdr` headers; channel table, markers, and signal data are unchanged.

## What was left out
Non-recording auxiliary files from the upstream Zenodo release are omitted; no per-subject demographics beyond `participant_id` were added (`participants.tsv` lists the 98 subject labels only), and auxiliary analysis scripts, raw source files, and derivative directories are not included.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`, Brain Products amplifier) with BIDS sidecars without altering signal values. All 98 `*_eeg.json` sidecars report 31 EEG channels (`EEGChannelCount=31`) and `SamplingFrequency=500.0` Hz (`PowerLineFrequency`, `EEGReference`, `EEGGround`, `EEGPlacementScheme` set to `n/a`).

## Directory layout

Top-level data and metadata files are:

```text
LICENSE
dataset_description.json
participants.tsv
participants.json
CHANGES
README
sub-0001/ ... sub-0005/
sub-006/
sub-0007/ ... sub-0072/
sub-0074/ ... sub-0100/
```

There are 98 subject folders total (`sub-006` is named `sub-006` on disk, and `sub-0073` is absent). Each subject folder contains:
- `sub-XXXX_scans.tsv` (1 row per subject referencing `eeg/sub-XXXX_task-questions_eeg.vhdr` with `acq_time=n/a`; `scans.json` is not present)
- `eeg/`: `sub-XXXX_task-questions_eeg.vhdr`, `sub-XXXX_task-questions_eeg.vmrk`, `sub-XXXX_task-questions_eeg.eeg`, `sub-XXXX_task-questions_eeg.json`, `sub-XXXX_task-questions_channels.tsv`, `sub-XXXX_task-questions_events.tsv`, and `sub-XXXX_task-questions_events.json`

Repository configuration at the top level also includes `.bidsignore`, `.gitignore`, `.nemar/`, and `.github/`; no analysis script, auxiliary source, or derivative directories are present.

## Changes
See `CHANGES`.
