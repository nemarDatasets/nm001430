[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001430-blue)](https://doi.org/10.82901/nemar.nm001430)

# Data for: A high-performance speech neuroprosthesis

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of 20 ms binned spike-band power (`50 Hz`) recordings from human BrainGate2 clinical trial participant `sub-T12` (4 x 64-channel Utah microelectrode arrays, 256 channels in `area6v` and `area44`), converted from Dryad (`doi:10.5061/dryad.x69p8czpq`, version `9`, `CC0-1.0`) and Willett et al. (2023, *Nature*, `doi:10.1038/s41586-023-06377-x`; preprint `doi:10.1101/2023.01.21.524489`).

Upstream Dryad tarballs release denoised 20 ms `spikePow` and `tx1`-`tx4` threshold crossings alongside microphone audio variables and Kaldi/TensorFlow ML models. This NEMAR derivative conversion extracts only the 256 neural `spikePow` channels across `sentences.tar.gz`, `diagnosticBlocks.tar.gz`, `tuningTasks.tar.gz`, and the held-out blocks in `competitionData.tar.gz`, yielding **391 BrainVision iEEG recordings** totaling **40.9674 header-measured hours** across 28 session dates.

## Scope: Converted vs Omitted

- **Converted**:
  - `task-sentences`: 306 continuous block recordings split by `blockNum` from `sentences.tar.gz`.
  - `task-sentences_acq-holdout`: 15 discontinuous session recordings from `competitionData/competitionHoldOut` (the early-day held-out blocks removed from `sentences.tar.gz`).
  - `task-diagnostic`: 32 continuous blocks from `diagnosticBlocks.tar.gz`.
  - `task-tuning`: 38 continuous blocks from `tuningTasks.tar.gz` (orofacial movement, phoneme, and 50-word tuning tasks).
- **Omitted for Privacy and Redundancy**:
  - `audio` (30 kHz participant microphone voice snippets), `audioEnvelope`, and `audioFeatures` (42-D MFCC acoustic features) inside `.mat` files were strictly omitted and never written to BIDS.
  - `competitionData/train` and `competitionData/test` snippets (redundant subsets of `sentences.tar.gz`), `tx1`-`tx4` threshold crossings, `derived.tar.gz` (8.1 GB TFRecords/RNN weights), `languageModel.tar.gz` (14.1 GB Kaldi FSTs), and `languageModel_5gram.tar.gz` (38.2 GB Kaldi FSTs) were excluded.

## Limitations

- Signals are 20 ms binned `spikePow` (`50 Hz`, `units = n/a`), and 3D stereotactic coordinates are omitted (`x/y/z = n/a`), with array parcellation (`area6v`, `area44`) in `*_electrodes.tsv`.

## At a glance

- 1 participant (`sub-T12`); 28 sessions; 391 BrainVision iEEG recordings; 256 channels at 50 Hz; 40.9674 h total.

## Ethics & Regulatory Approval

> Participant T12 gave informed consent and was enrolled in the BrainGate2 Neural Interface System clinical trial (ClinicalTrials.gov Identifier: NCT00912041), conducted under an Investigational Device Exemption (IDE #G090003) granted by the US Food and Drug Administration and approved by the Institutional Review Board of Stanford University (protocol #52060).

Source: Willett, Kunz, Fan, Avansino, Wilson et al. (2023), Nature doi:10.1038/s41586-023-06377-x; bioRxiv doi:10.1101/2023.01.21.524489 (NCT00912041).
