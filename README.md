[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001302-blue)](https://doi.org/10.82901/nemar.nm001302)

# (In review) Evaluating portable EEG: A comparison between two wireless systems (EPOC Flex and LiveAmp) and the wired BrainAmp system

## What this dataset is

Raw scalp EEG from a within-subject comparison of three EEG systems: 19 participants, each recorded in three sessions, one per system: the wired BrainProducts BrainAmp (`ses-BA`), the wireless EMOTIV EPOC Flex (`ses-EM`) and the wireless BrainProducts LiveAmp (`ses-LA`). In each session the participant performed five tasks in a fixed order in one continuous recording: steady-state visual evoked potentials (SSVEP), active auditory oddball, passive auditory oddball, face perception and resting state. The recordings are raw, at each system's recorded sampling rate; none of the source record's processed outputs are included.

The dataset name is the title of the source record, which still begins with "(In review)"; the associated article has since been published (see Source).

## Source

- Source title: (In review) Evaluating portable EEG: A comparison between two wireless systems (EPOC Flex and LiveAmp) and the wired BrainAmp system
- Source record: Epinat-Duclos, Justine (2025). Zenodo, version published 2025-06-24, https://doi.org/10.5281/zenodo.15698441 . This is the newest of the record's four versions; earlier versions have other DOIs and file sets and were not used.
- Licence of the source record: Creative Commons Attribution 4.0 International. This dataset is distributed under the same licence (`CC-BY-4.0`).
- Publication: Epinat-Duclos, J., et al. (2026). Evaluating portable EEG: a comparison between two wireless systems (EPOC Flex and LiveAmp) and the wired BrainAmp system. PeerJ 14:e20416. https://doi.org/10.7717/peerj.20416 . Its methods and data availability statement name this exact record (https://zenodo.org/records/15698441).

## What was converted and what was left out

The source record is one archive, `dataset.zip`, with two folders.
- Converted: the folder `raw data`, which holds the 57 raw recordings (19 participants x 3 sessions): 38 BrainVision recordings (BrainAmp and LiveAmp; header, marker and data file each) and 19 EDF recordings (EPOC Flex). The folder already used BIDS-style names; subject, session, task and run labels were taken from them unchanged.
- Left out: the folder `statistical analyses`, which holds processed outputs of the authors' analyses: 857 BrainVision file sets (header, marker and data file), 513 of them SSVEP signal-to-noise results and 344 standardized measurement error results. They are derived data, not recordings, and remain available in the source record.
- The EDF and BrainVision signal data were not modified. The EDF header's start date and the patient and recording identification fields were anonymised. In the 38 BrainVision marker files the date and time of the `New Segment` marker was replaced by `19000101000000000000`; all other marker positions, types and descriptions are unchanged.

## Participants, sessions and recordings

- Participants: 19. The publication states that twenty-one volunteers took part and that data from two of them were excluded (technical issues and an experimenter error), giving a final sample of 19. The source record holds the recordings of these 19; the subject labels (`sub-001` to `sub-021`, without `sub-017` and `sub-019`) are the source folder names. `participants.tsv` lists the labels only; no demographic data were added.
- Sessions: `ses-BA` (BrainAmp), `ses-EM` (EMOTIV EPOC Flex), `ses-LA` (LiveAmp); every participant has all three.
- Recordings: 57 continuous recordings (one per participant and session), 34.90 h in total, measured from the file headers.
- Task label `all`: the source's label for the continuous recording of the five tasks in the order given above.
- Run labels: as in the source file names. Every session has a single recording; for three EPOC Flex sessions the source file is numbered `run-2` or `run-3` instead of `run-1`, and the source does not say why.
- Events: `events.tsv` lists the markers of each recording (BrainVision marker files; EDF annotations for EPOC Flex). `trial_type` holds the marker descriptions as recorded and `value` the event code. The record does not document the meaning of each code.

## Channels and sampling rates

- BrainAmp (`ses-BA`): 32 EEG channels. Sampling rate as recorded: 250 Hz in 9 recordings and 500 Hz in 10. The publication describes 250 Hz as the BrainAmp's native rate; the files are kept at the rate they were recorded at.
- LiveAmp (`ses-LA`): 32 EEG channels at 500 Hz.
- EMOTIV EPOC Flex (`ses-EM`): 32 EEG channels plus two EMOTIV marker channels (`MarkerValueInt`, `MARKER_HARDWARE`, typed `TRIG`), at 128 Hz.
The publication describes both wireless systems as having 32 electrodes.

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (Methods, Participants): "All participants provided written informed consent, and the study was approved by the University of Lyon ethics committee (CER-UdL n° 2023-06-15-003)."

## Citation

Please cite the source record (Epinat-Duclos, 2025, https://doi.org/10.5281/zenodo.15698441) and the publication (https://doi.org/10.7717/peerj.20416).
