# fNIRS dataset recorded during real use of a cosmetic product

The original source files (sourcedata/) are not part of this NEMAR copy: they were removed on 2026-12-25. Statements below about sourcedata/ describe earlier versions.

In short: fNIRS prefrontal responses to real use of a cosmetic foundation in young women (Kawabata Duncan et al. 2019).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.3389%2Ffnhum.2019.00016-blue)](https://doi.org/10.3389/fnhum.2019.00016)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

A dataset of 30 female participants (average age: 21.2, SD : 0.86, range 20-22), with 1 csv file of brain data per subject and 1 .pos file of registration data per subject Information regarding the triggers can be found in the "Trigger info.txt" file. Brain hemodynamics were measured using the ...


## Citation and contact

Duncan, Keith Kawabata, Ippeita Dan, Tagai, Keiko, Sato, Chiho, Tokuda, Tatsuya. "fNIRS dataset recorded during real use of a cosmetic product". https://doi.org/10.6084/m9.figshare.7409834.v4. This deposit is a converted from upstream recordings BIDS conversion of that release.

## Source

- Repository: figshare (figshare:7409834)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.7409834.v4 (figshare version 4, 2018-12-03T07:47:20Z)
- URL: https://figshare.com/articles/dataset/fNIRS_dataset_recorded_during_real_use_of_a_cosmetic_product/7409834/4
- Creators (repository metadata): Duncan, Keith Kawabata; Ippeita Dan; Tagai, Keiko; Sato, Chiho; Tokuda, Tatsuya
- Publication year: 2018
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/fnhum.2019.00016 (Willingness-to-Pay-Associated Right Prefrontal Activation During a Single, Real Use of Cosmetics as Revealed by Functional Near-Infrared Spectroscopy) [paper link (confirmed, repo;reverse;title)]


## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the CC-BY-4.0 licence stated by Figshare 7409834 v4).
- Ethics approvals recorded in dataset_description.json: under the approval of the local ethics committees of both Chuo University and Shiseido Global Innovation Center.


## At a glance

- 30 participant(s); 30 SNIRF recording(s); task(s): cosmetic; device (sidecar): Hitachi ETG-4000; sampling 10.0 Hz (104 optical channels per recording at 10.0 Hz; see Conversion below).

## Contents of this copy

- Recordings converted: 30 of 30 selected (table files in the release); subjects: 30; total duration: 5.972 h.
- fNIRS recording files found by the census, by format: {'table': 30}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'pos': 30, 'xlsx': 2}. They stay available from the source repository.
- The 30 Subject<nn>.csv files are all converted; not converted: 30 Subject<nn>.pos digitiser files, Behavioral data.xlsx, Questionnaire data.xlsx and Trigger info.txt.
- Tasks (BIDS task labels): cosmetic.
- Device (census): Hitachi.
- Wavelengths (census, nm): 830.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 3120}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 30 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Release text: 30 female participants, average age 21.2 (SD 0.86, range 20-22); no per-subject demographics are given. The csv header fields Sex/Age are export-template placeholders and are not used.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- signal tables were written to SNIRF 1.1. Raw light-intensity columns became CW amplitude channels (SNIRF dataType 1, one channel per source-detector pair and wavelength); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Hitachi ETG-4000 MES csv exports (Mode 3x11, 52 channels): 40 header lines ending with 'Data', a header row 'Probe1,CH1(703.7),CH1(828.7),...,CH52(...),Mark,Time,BodyMovement,RemovalMark,PreScan', one row per sample. CH<k>(<wavelength>) columns are raw light intensities (unit not stated), 52 channels x 2 wavelengths.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The identity mapping (`01`–`30` -> `01`–`30`, containing no names, initials, or dates) is included in `sourcedata/participant_codes.tsv`.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 30 of 30 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: signal table without a probe layout: source/detector indices are the table channel numbers; time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row).

## Known issues

- Raw light intensity as released contains zero or negative samples in 8 of 30 runs (32 of 3120 channel recordings; 0.088% of all samples). Light intensity is positive, so these are dark or disconnected channels, or values from which the device or export subtracted an offset; the release does not say which. The values are kept as released, so a logarithmic optical-density conversion is undefined for these samples.
- Paper/report check, placement.n_sources: the paper states 17 (doi:10.3389/fnhum.2019.00016, page 4, paragraph 28); the deposited data show 52. The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_detectors: the paper states 16 (doi:10.3389/fnhum.2019.00016, page 4, paragraph 28); the deposited data show 52. The data were kept as released (raw data are the reference).

## Optode positions

- The recording files now carry optode positions (SNIRF probe/sourcePos3D and detectorPos3D, millimetres); optodes.tsv lists the same coordinates and coordsystem.json describes the frame.
- Source: the Hitachi ETG-4000 3D position file of each participant in the release (Subject01.pos ... Subject30.pos, section [Probe1]: 33 digitised probes of the 3x11 holder, plus the reference points LeftEar, RightEar, Nasion, Back, Top). The publication (doi:10.3389/fnhum.2019.00016) states that the probe position was recorded with a 3D digitizer and that the 3x11 holder has 17 illuminating and 16 detecting probes arranged alternately at an inter-probe distance of 3 cm, giving 52 channels.
- Frame and units: millimetres, in the frame of the position file with the signs of x and y reversed so that +x points to the right ear point, +y to the nasion and +z up (x = -X, y = -Y, z = Z of the file); the origin lies on the line through the two ear points. The positions are those of each participant's own digitisation; no template or MNI registration was applied, so coordsystem.json says Other. The reference points of each file are quoted in that participant's coordsystem.json description.
- Which probe belongs to which channel: the position files number the 33 probes row by row (11 per row; the digitised neighbour distances confirm this: median 30 mm along rows and between rows). In the ETG 3x11 holder odd-numbered probes illuminate (17) and even-numbered probes detect (16); channels 1-10 lie between neighbouring probes of row 1, 11-21 between rows 1 and 2, 22-31 within row 2, 32-42 between rows 2 and 3, 43-52 within row 3. This is the channel order implemented by mne.io.read_raw_hitachi (function _compute_pairs) for the mode stated in every recording header (Mode 3x11). With it, channel 39 falls over the right lateral prefrontal region in every participant, as the publication reports for channel 39.
- The recording files keep their per-channel optode labels (S<k> and D<k> are the illuminating and detecting probe of channel k), so several labels share one physical probe and therefore one position. Source-detector distances computed from these positions are the digitised distances of each channel (median about 30 mm).
- The orientation values of the position files (A, E, R, NX, NY, NZ) are not converted.

## Events

- 1440 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events come from the Mark column; codes per the release's 'Trigger info.txt': 1 = Apply, 2 = Baseline, 4 = Evaluate, 9 = Type. Each phase is marked twice with the same code, at its start and at its end, so consecutive rows with the same trial_type are the onset and the offset of one phase (6 trials x 4 phases x 2 marks = 48 rows per recording); trial_type is the raw code and duration is n/a (the phase duration is the offset row minus the onset row).

## Known gaps

- source/detector pairs of the ETG-4000 3x11 probe are not reconstructed by the table reader: S<k>_D<k> = channel k (mne.io.read_raw_hitachi would give them, but the converter's read_hitachi_mes currently crashes on the Mark/BodyMovement/RemovalMark/PreScan stim channels).
- 3D digitiser positions (Subject<nn>.pos) were added on 2026-11-28 (see Optode positions).
- intensity unit not stated.
- per-channel measured wavelengths (702.3-704.5, 827.9-830.1 nm) are stored as the nominal 695/830 nm.
- Behavioral data.xlsx and Questionnaire data.xlsx are not converted.
- BodyMovement, RemovalMark and PreScan columns are not converted.
- phase start and end marks are not paired into events with durations (both kept as rows).

## Source data, code and quality checks (version 1.0.2)

- sourcedata/figshare_7409834/: retains the 30 `Subject01.csv`–`Subject30.csv` Hitachi ETG-4000 source CSVs, 30 `Subject01.pos`–`Subject30.pos` digitiser files, `Trigger info.txt`, `MANIFEST.tsv`, and `EXCLUDED.tsv` (see `sourcedata/README`); the 2 `.xlsx` behavioral and questionnaire workbooks (`Behavioral data.xlsx`, `Questionnaire data.xlsx`) were removed in v1.0.15 and remain available at `doi:10.6084/m9.figshare.7409834.v4`.
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK (raw (note): 6% of channels have non-positive samples, 1% a median <= 0 (dark / disconnected channels or a device offset; most channels positive)); channel layout CONSISTENT, 0 outlier recordings.

## Paper and verification

- Paper: Keith J. Kawabata Duncan (first author) (2019). Willingness-to-Pay-Associated Right Prefrontal Activation During a Single, Real Use of Cosmetics as Revealed by Functional Near-Infrared Spectroscopy. Frontiers in Human Neuroscience. https://doi.org/10.3389/fnhum.2019.00016
- Association with this dataset: confirmed (data statement: figshare record 'fNIRS dataset recorded during real use of a cosmetic product' repeats the paper's sample and device / deposit ReferencesAndLink ...; N: 30 female participants / deposit 30 sub-* folders; task: real application of cosmetic foundations and willingness-to-pay rating / deposit TaskName cosmetic; device: Hitachi ETG-4000, 695/830 nm, 3x11 holder, 52 channels / deposit ETG-4000 csv exports (3x11, 52 channels), 10 Hz, 695/830 nominal; authors: Kawabata Duncan K.J., Tokuda T., Sato C., Tagai K., Dan I. (Front Hum Neurosci 2019) / deposit Authors: Duncan, Keith Kawabata; Ippeita Dan; Tagai; Sat ...).
- Checked against this deposit at commit eac88d055d94 (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Agrees (3): device.wavelengths_nm (695, 830); placement.n_channels (52); participants.n (30).
- Filled in from the paper (3): Manufacturer = Hitachi in *_nirs.json (30 files) (doi:10.3389/fnhum.2019.00016, page 4, paragraph 26); ManufacturersModelName = ETG-4000 in *_nirs.json (30 files) (doi:10.3389/fnhum.2019.00016, page 4, paragraph 26); EthicsApprovals = under the approval of the local ethics committees of both Chuo University and Shiseido Global Innovation Center in dataset_description.json (doi:10.3389/fnhum.2019.00016, page 2, paragraph 13).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (11): placement.holder (3 x 11 multichannel probe holder); placement.sd_distance_mm (30); placement.anchors_10_20 (Fpz, T3, T4); placement.regions (prefrontal cortex, dorsolateral prefrontal cortex); placement.digitized (yes); placement.digitizer (Polhemus 3D digitizer (Patriot per the paper; ISOTRAK II per the repository reco ...); participants.age_mean (21.2); participants.age_sd (0.86); participants.age_range (20, 22); participants.age_unit (years); participants.population (adults).
- Disagrees (2): placement.n_sources: deposit 52, paper 17; placement.n_detectors: deposit 52, paper 16. The data were kept; see Known issues.
- Ethics (paper): "under the approval of the local ethics committees of both Chuo University and Shiseido Global Innovation Center" (doi:10.3389/fnhum.2019.00016, page 2, paragraph 13); consent: "All subjects gave written informed consent in accordance with the Declaration of Helsinki.".

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (2 x .xlsx) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.

## Directory layout
- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-cosmetic_events.json`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-01/`..`sub-30/nirs/`: 30 subject directories containing 30 continuous-wave SNIRF recordings (104 optical channels per recording at 10.0 Hz, `task-cosmetic`) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `sourcedata/`: 68 upstream source files total (`Subject01..30.csv`, `Subject01..30.pos`, `Trigger info.txt`, `MANIFEST.tsv`, `EXCLUDED.tsv`, anonymous `01`–`30` `sourcedata/participant_codes.tsv`, `sourcedata/paper/`, `sourcedata/README`, and `sourcedata/LICENCE-source.txt`).
- `code/`: BIDS-NIRS conversion, QC, and paper-match scripts/reports.
- `derivatives/neuralreport/`: 4-file automated signal-quality report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
