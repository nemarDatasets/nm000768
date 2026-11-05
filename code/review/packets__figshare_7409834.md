# Review packet: figshare_7409834

- cid: figshare:7409834 | family: table | census format: generic:csv | device: Hitachi | licence: CC-BY-4.0 | census hours 5.89 | census participants 30
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_7409834/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/855021f909/scripts/fnirs_bids (commit 855021f909)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/855021f909/scripts/fnirs_bids/configs/figshare_7409834.json

## Gate report
```json
{
 "id": "figshare_7409834",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 901,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 630,
   "warning:JSON_KEY_RECOMMENDED": 271
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 30,
  "ok": 30,
  "data_exact": 30,
  "n_times_ok": 30,
  "time_equal": 30,
  "mne_ok": 30
 },
 "events": {
  "expected": 1440,
  "tsv": 1440,
  "src_stim_rows": 1440,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 186,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 186,
 "bytes": 189521711,
 "subjects": 30,
 "hours": 5.972,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 30, 'duplicates_by_fingerprint': 0}; selected 30; ok 30; fail 0; subjects 30 (census measured 30); hours 5.972; subject rules {'regex': 30}
- errors: 0
- first and last recordings (of 30):
  - {"bids": "sub-01/nirs/sub-01_task-cosmetic_nirs.snirf", "n_times_src": 5898, "n_times_out": 5898, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 10.0, "duration_s": 589.8, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row)"], "types": {"NIRSCWAMPLITUDE": 104}}
  - {"bids": "sub-02/nirs/sub-02_task-cosmetic_nirs.snirf", "n_times_src": 7041, "n_times_out": 7041, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 10.0, "duration_s": 704.1, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row)"], "types": {"NIRSCWAMPLITUDE": 104}}
  - {"bids": "sub-03/nirs/sub-03_task-cosmetic_nirs.snirf", "n_times_src": 6666, "n_times_out": 6666, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 10.0, "duration_s": 666.6, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row)"], "types": {"NIRSCWAMPLITUDE": 104}}
  - {"bids": "sub-29/nirs/sub-29_task-cosmetic_nirs.snirf", "n_times_src": 6813, "n_times_out": 6813, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 10.0, "duration_s": 681.3, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row)"], "types": {"NIRSCWAMPLITUDE": 104}}
  - {"bids": "sub-30/nirs/sub-30_task-cosmetic_nirs.snirf", "n_times_src": 7991, "n_times_out": 7991, "n_ch_src": 104, "data_exact": true, "time_equal": true, "events_src": 48, "events_tsv": 48, "events_from": "reader_stim", "fs": 10.0, "duration_s": 799.1, "pos_dim": 0, "mne_ok": true, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers", "time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row)"], "types": {"NIRSCWAMPLITUDE": 104}}
- aggregates over recordings: {'data_exact': 30, 'time_equal': 30, 'mne_ok': 30, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 30, 'events_from_reader_stim': 30}

## Tree (top level + first subject; tree total 186 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- sub-20

## dataset_description.json
```
{
  "Name": "fNIRS dataset recorded during real use of a cosmetic product",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Duncan, Keith Kawabata",
    "Ippeita Dan",
    "Tagai, Keiko",
    "Sato, Chiho",
    "Tokuda, Tatsuya"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.7409834",
    "https://doi.org/10.3389/fnhum.2019.00016"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "855021f909",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.7409834",
      "URL": "https://doi.org/10.6084/m9.figshare.7409834"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/fnhum.2019.00016)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-06
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14
sub-15
sub-16
sub-17
sub-18
sub-19
sub-20
sub-21
sub-22
sub-23
sub-24
sub-25
sub-26
sub-27
sub-28
sub-29
sub-30

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# fNIRS dataset recorded during real use of a cosmetic product

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

A dataset of 30 female participants (average age: 21.2, SD : 0.86, range 20-22), with 1 csv file of brain data per subject and 1 .pos file of registration data per subject Information regarding the triggers can be found in the "Trigger info.txt" file. Brain hemodynamics were measured using the [...]

## Source

- Repository: figshare (figshare:7409834)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.7409834
- URL: https://doi.org/10.6084/m9.figshare.7409834
- Creators (repository metadata): Duncan, Keith Kawabata; Ippeita Dan; Tagai, Keiko; Sato, Chiho; Tokuda, Tatsuya
- Publication year: 2018
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/fnhum.2019.00016 (Willingness-to-Pay-Associated Right Prefrontal Activation During a Single, Real Use of Cosmetics as Revealed by Functional Near-Infrared Spectroscopy) [paper link (confirmed, repo;reverse;title)]

## Contents of this copy

- Recordings converted: 30 of 30 selected (table files in the release); subjects: 30; total duration: 5.972 h.
- fNIRS recording files found by the census, by format: {'table': 30}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 30, 'pos': 30, 'xlsx': 2}. They stay available from the source repository.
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

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Hitachi ETG-4000 MES csv exports (Mode 3x11, 52 channels): 40 header lines ending with 'Data', a header row 'Probe1,CH1(703.7),CH1(828.7),...,CH52(...),Mark,Time,BodyMovement,RemovalMark,PreScan', one row per sample. CH<k>(<wavelength>) columns are raw light intensities (unit not stated), 52 channels x 2 wavelengths.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 30 of 30 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: signal table without a probe layout: source/detector indices are the table channel numbers; time = sample index / 10 Hz (file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 1440 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events come from the Mark column; codes per the release's 'Trigger info.txt': 1 = Apply, 2 = Baseline, 4 = Evaluate, 9 = Type. Each phase is marked twice with the same code, at its start and at its end, so consecutive rows with the same trial_type are the onset and the offset of one phase (6 trials x 4 phases x 2 marks = 48 rows per recording); trial_type is the raw code and duration is n/a (the phase duration is the offset row minus the onset row).

## Known gaps

- source/detector pairs of the ETG-4000 3x11 probe are not reconstructed by the table reader: S<k>_D<k> = channel k (mne.io.read_raw_hitachi would give them, but the converter's read_hitachi_mes currently crashes on the Mark/BodyMovement/RemovalMark/PreScan stim channels).
- 3D digitiser positions (Subject<nn>.pos, Polhemus ISOTRAK II) are not converted.
- intensity unit not stated.
- per-channel measured wavelengths (702.3-704.5, 827.9-830.1 nm) are stored as the nominal 695/830 nm.
- Behavioral data.xlsx and Questionnaire data.xlsx are not converted.
- BodyMovement, RemovalMark and PreScan columns are not converted.
- phase start and end marks are not paired into events with durations (both kept as rows).


```
## sample sub-01/nirs/sub-01_task-cosmetic_nirs.json
```
{
  "TaskName": "cosmetic",
  "SamplingFrequency": 10.0,
  "NIRSChannelCount": 104,
  "NIRSSourceOptodeCount": 52,
  "NIRSDetectorOptodeCount": 52,
  "RecordingDuration": 589.8,
  "RecordingType": "continuous"
}

```
## sample sub-01/nirs/sub-01_task-cosmetic_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 695	NIRSCWAMPLITUDE	S1	D1	695.0	n/a	good
S1_D1 830	NIRSCWAMPLITUDE	S1	D1	830.0	n/a	good
S2_D2 695	NIRSCWAMPLITUDE	S2	D2	695.0	n/a	good
S2_D2 830	NIRSCWAMPLITUDE	S2	D2	830.0	n/a	good
S3_D3 695	NIRSCWAMPLITUDE	S3	D3	695.0	n/a	good
S3_D3 830	NIRSCWAMPLITUDE	S3	D3	830.0	n/a	good
S4_D4 695	NIRSCWAMPLITUDE	S4	D4	695.0	n/a	good
S4_D4 830	NIRSCWAMPLITUDE	S4	D4	830.0	n/a	good
S5_D5 695	NIRSCWAMPLITUDE	S5	D5	695.0	n/a	good
S5_D5 830	NIRSCWAMPLITUDE	S5	D5	830.0	n/a	good
S6_D6 695	NIRSCWAMPLITUDE	S6	D6	695.0	n/a	good
S6_D6 830	NIRSCWAMPLITUDE	S6	D6	830.0	n/a	good
S7_D7 695	NIRSCWAMPLITUDE	S7	D7	695.0	n/a	good
S7_D7 830	NIRSCWAMPLITUDE	S7	D7	830.0	n/a	good
S8_D8 695	NIRSCWAMPLITUDE	S8	D8	695.0	n/a	good
S8_D8 830	NIRSCWAMPLITUDE	S8	D8	830.0	n/a	good
S9_D9 695	NIRSCWAMPLITUDE	S9	D9	695.0	n/a	good
S9_D9 830	NIRSCWAMPLITUDE	S9	D9	830.0	n/a	good
S10_D10 695	NIRSCWAMPLITUDE	S10	D10	695.0	n/a	good
S10_D10 830	NIRSCWAMPLITUDE	S10	D10	830.0	n/a	good
S11_D11 695	NIRSCWAMPLITUDE	S11	D11	695.0	n/a	good
S11_D11 830	NIRSCWAMPLITUDE	S11	D11	830.0	n/a	good
S12_D12 695	NIRSCWAMPLITUDE	S12	D12	695.0	n/a	good
S12_D12 830	NIRSCWAMPLITUDE	S12	D12	830.0	n/a	good
S13_D13 695	NIRSCWAMPLITUDE	S13	D13	695.0	n/a	good
S13_D13 830	NIRSCWAMPLITUDE	S13	D13	830.0	n/a	good
S14_D14 695	NIRSCWAMPLITUDE	S14	D14	695.0	n/a	good
S14_D14 830	NIRSCWAMPLITUDE	S14	D14	830.0	n/a	good
S15_D15 695	NIRSCWAMPLITUDE	S15	D15	695.0	n/a	good
S15_D15 830	NIRSCWAMPLITUDE	S15	D15
```
## sample sub-01/nirs/sub-01_task-cosmetic_events.tsv
```
onset	duration	trial_type	value
74.5	n/a	2	1.0
84.8	n/a	2	1.0
85.6	n/a	1	1.0
115.8	n/a	1	1.0
119.8	n/a	4	1.0
125.1	n/a	4	1.0
125.3	n/a	9	1.0
131.4	n/a	9	1.0
149.6	n/a	2	1.0
159.9	n/a	2	1.0
160.6	n/a	1	1.0
190.9	n/a	1	1.0
195.1	n/a	4	1.0
200.3	n/a	4	1.0
200.6	n/a	9	1.0
205.1	n/a	9	1.0
269.4	n/a	2	1.0
279.7	n/a	2	1.0
280.4	n/a	1	1.0
310.7	n/a	1	1.0
315.9	n/a	4	1.0
321.2	n/a	4	1.0
321.4	n/a	9	1.0
324.4	n/a	9	1.0
339.0	n/a	2	1.0
349.2	n/a	2	1.0
350.0	n/a	1	1.0
380.2	n/a	1	1.0
383.4	n/a	4	1.0
388.7	n/a	4	1.0
388.9	n/a	9	1.0
393.4	n/a	9	1.0
458.9	n/a	2	1.0
469.2	n/a	2	1.0
470.0	n/a	1	1.0
500.2	n/a	1	1.0
505.1	n/a	4	1.0
510.4	n/a	4	1.0
510.6	n/a	9	1.0
516.8	n/a	9	1.0
529.1	n/a	2	1.0
539.3	n/a	2	1.0
540.1	n/a	1	1.0
570.4	n/a	1	1.0
573.1	n/a	4	1.0
578.3	n/a	4	1.0
578.6	n/a	9	1.0
583.5	n/a	9	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
S23	source	n/a	n/a	n/a	n/a	n/a	n/a
S24	source	n/a	n/a	n/a	n/a	n/a	n/a
S25	source	n/a	n/a	n/a	n/a	n/a	n/a
S26	source	n/a	n/a	n/a	n/a	n/a	n/a
S27	source	n/a	n/a	n/a	n/a	n/a	n/a
S28	source	n/a	n/a	n/a	n/a	n/a	n/a
S29	source	n/a	n/a	n/a	n/a	n/a	n/a
S30	source	n/a	n/a	n/a	n/a	n/a	n/a
S31	source	n/a	n/a	n/a	n/a	n/a	n/a
S32	source	n/a	n/a	n/a	n/a	n/a	n/a
S33	source	n/a	n/a	n/a	n/a	n/a	n/a
S34	source	n/a	n/a	n/a	n/a	n/a	n/a
S35	source	n/a	n/a	n/a	n/a	n/a	n/a
S36	source	n/a	n/a	n/a	n/a	n/a	n/a
S37	source	n/a	n/a	n/a	n/a	n/a	n/a
S38	source	n/a	n/a	n/a	n/a	n/a	n/a
S39	source	n/a	n/a	n/a	n/a	n/a	n/a
S40	source	n/a	n/a	n/a	n/a	n/a	n/a
S41	source	n/a	n/a	n/a	n/a	n/a	n/a
S42	source	n/a	n/a	n/a	n/
```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
