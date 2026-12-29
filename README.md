[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001055-blue)](https://doi.org/10.82901/nemar.nm001055)

# EEG and ECoG dataset of Cortical evoked potentials from deep brain stimulation of the superolateral medial forebrain bundle: An exploratory study

Cortical evoked potentials from single-pulse deep brain stimulation of the superolateral medial forebrain bundle (slMFB-DBS). This repository contains the ECoG part of FreiData release 1 (DOI: 10.60493/2zetz-24k45), with exactly 4 subjects, 8 sessions, and 8 recordings. Each session contains one continuous EEGLAB `.set` recording for task `slMFBDBSSinglePulse`.

## Participants and sessions

The exact subjects are `sub-01`, `sub-02`, `sub-03`, and `sub-04`. The exact sessions are `sub-01/ses-S1d3`, `sub-02/ses-S1d2`, `sub-02/ses-S2d3`, `sub-03/ses-S1d3`, `sub-03/ses-S2d4`, `sub-04/ses-S1d1`, `sub-04/ses-S2d2`, and `sub-04/ses-S3d3`. All participants are female, aged 37–69 years, with major depressive disorder as recorded in `participants.tsv`.

## Recordings

Every recording is sampled at 22000 Hz and has six channels in recording order: four ECoG channels (`ECoG01`–`ECoG04`) followed by two EOG channels (`EOG vertical`, `EOG horizontal`). The four Misc channels declared in an earlier sidecar version are not present in this curated copy; all eight sidecars now report `MiscChannelCount: 0`.

| Subject | Session | Recording | Channels | Sampling rate |
| --- | --- | --- | ---: | ---: |
| sub-01 | ses-S1d3 | `sub-01_ses-S1d3_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-02 | ses-S1d2 | `sub-02_ses-S1d2_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-02 | ses-S2d3 | `sub-02_ses-S2d3_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-03 | ses-S1d3 | `sub-03_ses-S1d3_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-03 | ses-S2d4 | `sub-03_ses-S2d4_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-04 | ses-S1d1 | `sub-04_ses-S1d1_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-04 | ses-S2d2 | `sub-04_ses-S2d2_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |
| sub-04 | ses-S3d3 | `sub-04_ses-S3d3_task-slMFBDBSSinglePulse_ieeg.set` | 6 (4 ECoG, 2 EOG, 0 Misc) | 22000 Hz |

Recordings were segmented into stimulation blocks; segments outside the blocks are not included and blocks are separated by boundary events (discontinuities). Stimulation parameters for each block are in the corresponding `events.tsv`; DBS pulses are marked as `dbs_pulse` and/or `stimulator_trigger` events. Electrode positions are provided in MNI152NLin2009cAsym coordinates in millimetres.

### HDF5 `.set` screening evidence

All 8 hydrated MATLAB v7.3 HDF5 recordings were screened in place with `h5py` (inspecting all `180,374` HDF5 `uint16` character/metadata datasets across all 8 files). The files retain their original `float32` signal arrays and structures; each has `nbchan=6`, `srate=22000`, unchanged signal shape (`5,280,000` to `45,540,000` samples), and channel labels in this exact order: `ECoG01`, `ECoG02`, `ECoG03`, `ECoG04`, `EOG vertical`, `EOG horizontal`. Subject identifiers (`01`..`04`), set names (`01_S1d3`..`04_S3d3`), workstation paths, and dates finer than year were verified clean across all character datasets, with 0 remaining personal names, paths, or identifying dates.

## Privacy and acquisition times

The identifier/privacy screen was applied to all eight recordings. Acquisition dates and times are not retained: each session-level `*_scans.tsv` records `acq_time` as `n/a`, and no recording-date field is present in the recording JSON sidecars. Subject labels are dataset-local (`sub-01`–`sub-04`) and no direct identifiers are included.

## Directory layout

```text
dataset_description.json
participants.tsv
participants.json
task-slMFBDBSSinglePulse_events.json
CHANGES
LICENSE
README
derivatives/neuralreport/
  summary.json
  report.html
  README.md
  dataset_description.json
sub-01/ses-S1d3/
  sub-01_ses-S1d3_scans.tsv
  ieeg/sub-01_ses-S1d3_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-01_ses-S1d3_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-01_ses-S1d3_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-01_ses-S1d3_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-01_ses-S1d3_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-01_ses-S1d3_space-MNI152NLin2009cAsym_coordsystem.json
sub-02/ses-S1d2/
  sub-02_ses-S1d2_scans.tsv
  ieeg/sub-02_ses-S1d2_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-02_ses-S1d2_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-02_ses-S1d2_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-02_ses-S1d2_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-02_ses-S1d2_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-02_ses-S1d2_space-MNI152NLin2009cAsym_coordsystem.json
sub-02/ses-S2d3/
  sub-02_ses-S2d3_scans.tsv
  ieeg/sub-02_ses-S2d3_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-02_ses-S2d3_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-02_ses-S2d3_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-02_ses-S2d3_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-02_ses-S2d3_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-02_ses-S2d3_space-MNI152NLin2009cAsym_coordsystem.json
sub-03/ses-S1d3/
  sub-03_ses-S1d3_scans.tsv
  ieeg/sub-03_ses-S1d3_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-03_ses-S1d3_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-03_ses-S1d3_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-03_ses-S1d3_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-03_ses-S1d3_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-03_ses-S1d3_space-MNI152NLin2009cAsym_coordsystem.json
sub-03/ses-S2d4/
  sub-03_ses-S2d4_scans.tsv
  ieeg/sub-03_ses-S2d4_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-03_ses-S2d4_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-03_ses-S2d4_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-03_ses-S2d4_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-03_ses-S2d4_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-03_ses-S2d4_space-MNI152NLin2009cAsym_coordsystem.json
sub-04/ses-S1d1/
  sub-04_ses-S1d1_scans.tsv
  ieeg/sub-04_ses-S1d1_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-04_ses-S1d1_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-04_ses-S1d1_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-04_ses-S1d1_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-04_ses-S1d1_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-04_ses-S1d1_space-MNI152NLin2009cAsym_coordsystem.json
sub-04/ses-S2d2/
  sub-04_ses-S2d2_scans.tsv
  ieeg/sub-04_ses-S2d2_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-04_ses-S2d2_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-04_ses-S2d2_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-04_ses-S2d2_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-04_ses-S2d2_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-04_ses-S2d2_space-MNI152NLin2009cAsym_coordsystem.json
sub-04/ses-S3d3/
  sub-04_ses-S3d3_scans.tsv
  ieeg/sub-04_ses-S3d3_task-slMFBDBSSinglePulse_ieeg.set
  ieeg/sub-04_ses-S3d3_task-slMFBDBSSinglePulse_ieeg.json
  ieeg/sub-04_ses-S3d3_task-slMFBDBSSinglePulse_channels.tsv
  ieeg/sub-04_ses-S3d3_task-slMFBDBSSinglePulse_events.tsv
  ieeg/sub-04_ses-S3d3_space-MNI152NLin2009cAsym_electrodes.tsv
  ieeg/sub-04_ses-S3d3_space-MNI152NLin2009cAsym_coordsystem.json
```

The `.set` files are hydrated HDF5 recordings and remain in place; no recording content is deleted.

## Citation and license

Please cite Pereira et al. (2026), *Clinical Neurophysiology*, doi:10.1016/j.clinph.2026.2112451, and the FreiData source release DOI 10.60493/2zetz-24k45. This dataset is distributed under CC BY 4.0; see `LICENSE`.
