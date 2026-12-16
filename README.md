[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001185-blue)](https://doi.org/10.82901/nemar.nm001185)

# Aberrant Neural Entrainment to Word-Level Speech Patterns in Fragile X Syndrome: Evidence for a Statistical Learning Deficit

## Dataset overview

Raw continuous 128-channel scalp EEG recordings (`DatasetType: "raw"`, `1000.0 Hz`, converted from EEGLAB `.set` to IEEE float32 BrainVision `.vhdr/.vmrk/.eeg`) from 48 participants (17 children with Fragile X Syndrome and 31 typically developing controls; `task-statisticallearning`) listening to a continuous trisyllabic nonsense-word statistical learning stream while watching a silent video at Cincinnati Children's Hospital:

- Upstream Zenodo release: Ernest Pedapati and Laura Batterink, https://doi.org/10.5281/zenodo.18746668 (`CC-BY-4.0`)
- Companion article: Pedapati et al. (2026), *Autism Research*, https://doi.org/10.1002/aur.70312

Total duration across all 48 recordings is `10.10 hours` measured directly from the BrainVision headers.

## Task label key and event markers

- `task-statisticallearning`: Continuous auditory statistical learning speech stream (Batterink & Paller, 2019; Pedapati et al., 2026; upstream filenames `*_SL_structured.set` mapped to `sub-<ID>_task-statisticallearning_eeg.*`).
- During `pybv` BrainVision export, EGI NetStation digital input (`DIN*`) markers were prefixed with `'Comment/'` (`139,680` markers total). Because per-code `DIN*` assignments are not tabulated in the paper, those levels are marked `'not documented upstream'` in root `events.json` (`value` holds the sequential MNE event ID).

## Participant count and omitted files (`sourcedata/README`)

Participant count: All 48 participants in Zenodo 18746668 and Pedapati et al. (2026) (17 children with Fragile X Syndrome + 31 typically developing controls) are represented one-to-one across the 48 sub-* directories. Companion files `statistical_learning_group_and_iq.csv` (`5.2 KB`) and `statistical_learning_analysis_scripts.zip` (`23.2 KB`) are omitted from the BIDS tree.

## Acquisition and BIDS conversion

EEG was recorded at `1000.0 Hz` (`60 Hz` US mains, online reference `Cz`) on an `EGI NetAmp 400` amplifier with a 128-channel `HydroCel Geodesic Sensor Net` (`low_cutoff` and `high_cutoff` `'n/a'` as hardware passband bounds are not specified in the paper).

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching Zenodo `10.5281/zenodo.18746668`).
- Ethics approval (from Pedapati et al., 2026, https://doi.org/10.1002/aur.70312, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "All procedures were approved by the Cincinnati Children's Hospital Institutional Review Board (IRB #2015–8425). Written informed consent was obtained from parents or legal guardians, and children provided age‐appropriate assent when possible."
