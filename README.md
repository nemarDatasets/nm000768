[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000768-blue)](https://doi.org/10.82901/nemar.nm000768)

# fNIRS dataset recorded during real use of a cosmetic product

This raw BIDS-NIRS dataset contains prefrontal light intensities from 30 participants who applied cosmetic foundations and evaluated their willingness to pay. Each participant has one continuous SNIRF recording. The task label `cosmetic` covers all four phases of each trial.

## Source

Please cite Keith Kawabata Duncan, Ippeita Dan, Keiko Tagai, Chiho Sato, Tatsuya Tokuda (2018), *fNIRS dataset recorded during real use of a cosmetic product*, Figshare version 4, https://doi.org/10.6084/m9.figshare.7409834.v4.
The [versioned dataset](https://figshare.com/articles/dataset/fNIRS_dataset_recorded_during_real_use_of_a_cosmetic_product/7409834/4) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See LICENSE for the terms. The conversion and additions are described below.

The [study paper](https://doi.org/10.3389/fnhum.2019.00016) links to this release in its supplementary data statement. Its participant section states the following.

> The experiment was conducted in the Applied Cognitive Neuroscience Laboratory in Chuo University, Bunkyo-ku, Tokyo during the first half of 2017 under the approval of the local ethics committees of both Chuo University and Shiseido Global Innovation Center. All subjects gave written informed consent in accordance with the Declaration of Helsinki.

## Scope and inventory

All 30 Hitachi CSV recordings were converted. The 30 position files supplied optode coordinates, and Trigger info.txt supplied the event key. The participant table contains participant_id and age. Age comes from the questionnaire. Behavioral responses and the remaining questionnaire measures are omitted.

The current tree contains none of the 63 original Figshare files. In particular, the dated CSV exports, Behavioral data.xlsx and Questionnaire data.xlsx are absent. The original files remain available at the versioned source. Acquisition clock times are excluded from the signal time axis.

Each participant directory contains a SNIRF file, recording metadata, channel and event tables, an optode table and coordinate metadata. The two derivatives describe the fNIRS montage and NeuralReport quality checks. The code directory contains conversion and processing scripts and historical review reports. Repeating the conversion requires separately obtaining the Figshare inputs.

## Conversion and interpretation

The Hitachi Medical Corporation ETG-4000 sampled at 10 Hz. The 30 recordings total 5.9717 hours (214,982 samples per channel across recordings). The conversion retains that rate and the raw intensity values without filtering, resampling or rescaling. Sample times are relative to the start of each recording. Each of 52 measurement pairs contributes two continuous-wave amplitude channels at nominal wavelengths of 695 and 830 nm, giving 104 channels per recording. The export does not specify an intensity unit. Of the 22,358,128 intensity values, 19,627 are nonpositive, so check them before taking logarithms for optical density.

The 3 × 11 holder has 17 physical sources and 16 detectors. The SNIRF and BIDS tables use 52 source and 52 detector labels because each pair has its own labels. Labels for a shared physical probe repeat its coordinates. The channel order follows the Hitachi 3 × 11 layout. Digitized positions are in millimetres, with the original x and y signs reversed so positive x points right and positive y points forward. The coordinates are specific to each participant and have no template registration.

## Events

Each recording contains six trials and 48 event rows, for 1,440 rows overall. The Mark codes are 2 for baseline, 1 for applying foundation, 4 for evaluation and 9 for typing a value. Each phase has two successive marks with the same code. Subtract the first onset from the second to obtain its duration. The duration column is `n/a`. BodyMovement, RemovalMark and PreScan columns are excluded.

## Channel Quality Notes

The recorded values have an upper limit of 5.0. In all 30 recordings, 80 of the 3,120 channels are marked `status="bad"` in the `*_channels.tsv` tables, with a reason in `status_description`:

- 17 channels in 7 participants are at the limit throughout and hold no signal.
- 40 channels are at the limit for at least half of the recording. Together with the 17 above, this makes 57 channels in 11 participants.
- 22 channels are at the limit for 13 to 46% of the recording. Their `status_description` calls them flat or partial-flat, but the cause is the limit.
- 1 channel (S34_D34 at 695 nm in sub-13) has zero or negative values in 63.9% of the samples, so no optical density can be computed for them.

The group of 22 does not follow a fixed threshold: 12 channels that are at the limit for 13 to 36% of the recording are still marked `good`. For a uniform rule, count the samples at 5.0 in each channel and apply your own threshold.

Four more channels at 695 nm are zero or negative in 30 to 36% of the samples: S52_D52 in sub-06, S1_D1 in sub-20 (marked `bad` for the limit), and S33_D33 and S43_D43 in sub-21. The same holds for S34_D34 at 830 nm in sub-13 (36%). Check them before computing HbO and HbR.
