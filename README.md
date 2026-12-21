[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001603-blue)](https://doi.org/10.82901/nemar.nm001603)

# Top-Down Effects of Labels on Object Recognition: A Replication of Boutonnet and Lupyan (2015)

This is a derivative EEG dataset converted from the 35 deposited subject-level averaged ERP TSV tables in Dataverse version 2.0 (CC0-1.0). The source paper states that EEG was acquired with a 128-electrode EGI net at 1,000 samples/s; the deposited averaged tables retain 17 monitored EGI sensors. Source processing in NetStation 5.4 included offline 0.1-30 Hz bandpass filtering (recorded in `SoftwareFilters` of each `*_eeg.json`), artifact rejection, bad-channel replacement, average re-referencing, and baseline correction; conversion only writes the deposited values as BrainVision binary_float32.

## Contents

- 35 participants, labelled `sub-01` to `sub-41` (see Directory layout).
- 0 sessions.
- 140 BrainVision `.vhdr` recordings: 4 runs per participant (`run-01` to `run-04`).
- 17 EEG channels per recording, with EGI sensor labels preserved from the source. Units are µV, as stated in each `channels.tsv`.
- 1000 Hz sampling rate. Each recording is one 700-ms epoch (−100 through 599 ms relative to image onset), so 700 samples per channel.
- License: CC0-1.0, full text in `LICENSE`.
- Ethics: Human-subjects protocol reviewed and approved by the Vassar College Institutional Review Board (IRB), with informed consent obtained from all participants (de Leeuw et al., 2021, Collabra: Psychology 7(1):29763, https://doi.org/10.1525/collabra.29763), recorded in `dataset_description.json`.

Each participant has four 700-ms epochs. `run-01` to `run-04` are, respectively, match/label, match/sound, non-match/label, and non-match/sound. The event in each file is at 0.100 s because the stored epoch begins 100 ms before image onset.

Scope: this conversion includes only the 35 averaged ERP tables. It omits raw segmented text archives, behavioral data, R objects, logs, experiment materials, and source archives.

## Directory layout

```
CHANGES
LICENSE
README
dataset_description.json
participants.tsv
sub-01/eeg/ ... sub-41/eeg/   (35 subject directories)
```

Hidden files at the root: `.bidsignore`, `.gitignore`, and `.nemar/metadata.json`.

The subject directories are `sub-01` to `sub-41` except `sub-04`, `sub-13`, `sub-14`, `sub-23`, `sub-31`, and `sub-32`, which are not in this tree.

Each `sub-XX/eeg/` directory holds, for each of `run-01` to `run-04`, seven files: `_channels.tsv`, `_eeg.eeg`, `_eeg.json`, `_eeg.vhdr`, `_eeg.vmrk`, `_events.json`, and `_events.tsv`.

There is no `participants.json` and no `*_scans.tsv` file in this tree.
