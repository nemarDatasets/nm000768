VERDICT: FIX

# QA review: figshare_7409834 (tree converted 2026-11-05 ~05:00Z, converter ee5138b20f, config = fix_configs/g3/figshare_7409834.json, byte-identical)

## Summary
30 Hitachi ETG-4000 (3x11) MES csv recordings, one per participant, mapped to sub-01..sub-30 through the generic table reader. Each has 104 raw intensity channels (52 x 695/830 nm nominal) at 10 Hz. Signal values, sampling rate and subject grouping match the source. The events have a structural error: the Mark column holds an onset and an offset mark for every phase, and the tree stores both as separate events with no duration. The README "(each appears 12 times per file)" hides that these are 6 trials x 2 marks. The README also repeats the generic wrong lines seen in other table datasets. Source/detector pairs and the per-subject .pos positions are not converted (disclosed).

## Findings

P1-1 Phase onset and offset marks are stored as separate events and durations are lost
- Evidence, from the Subject01.csv Mark column (column 106; 48 non-zero rows):
  - 2 at rows 746/849 (10.3 s apart)
  - 1 at 857/1159 (30.2 s)
  - 4 at 1199/1252 (5.3 s)
  - 9 at 1254/1315 (6.1 s)
  - then the cycle repeats, 6 times in all.
- sub-01 events.tsv has onsets 74.5 and 84.8, both trial_type 2 with duration n/a, then 85.6 and 115.8 both trial_type 1, and so on.
- Across all 30 events.tsv files, every odd/even row pair has the same code (n=48, 0 unpaired in 30/30). Each file is therefore 6 trials x 4 phases (Baseline, Apply, Evaluate, Type per 'Trigger info.txt') x onset/offset. An analysis that epochs on trial_type gets twice the trials, with half of them locked to phase ends.
- events_note says "each appears 12 times per file; the durations are not stated". The durations are in the data (offset minus onset).
- The gate cannot detect this: events.expected counts the same reader's non-zero marks (1440 == 1440).
- Fix (config, now): events_note and known_gaps that explain the onset/offset pairs and give the code labels (below).
- NEEDS_CODE: readers_table option `marker_pairs: "onset_offset"`, giving one event per pair with duration = offset - onset, plus `marker_labels` {1: Apply, 2: Baseline, 4: Evaluate, 9: Type} from 'Trigger info.txt'. This gives 24 events per file. The same code change fixes figshare_1406984.

P2-1 README text that is false for this dataset
- "Conversion" says "Hemoglobin columns became processed channels (SNIRF dataType 99999 ...)". This copy has only raw intensity (NIRSCWAMPLITUDE x 3120).
- "Other files in the release, not converted: {'csv': 30, 'pos': 30, 'xlsx': 2}". The 30 csv files are the converted recordings. Only the 30 .pos, the 2 .xlsx and Trigger info.txt are left out.
- "Wavelengths (census, nm): 830" (census value). The files and the release text say 695 and 830.
- Fix: NEEDS_CODE in dataset_text.py: data-kind-specific sentence, an inventory that excludes converted files, and the wavelengths of the converted files instead of the census value. Until then, use `not_converted_note` in the config.

P2-2 Source/detector layout and positions not converted although the source has them
- ETG-4000 Mode 3x11 has a fixed pairing (MNE read_raw_hitachi reconstructs it), and each subject has a Subject<nn>.pos digitiser file (census position class (b)). The tree uses S<k>_D<k> = channel k, NIRSSource/DetectorOptodeCount 52/52, and n/a positions.
- This is disclosed in known_gaps, so it is not a blocker.
- NEEDS_CODE, as the fixer proposed: in readers_vendor.read_hitachi_mes, pick only the fnirs_cw_amplitude channels, read events from the Mark stim channel, and tolerate the Age field. Then switch back to reader hitachi_csv for real pairs. A .pos reader would add optodes.

P3-1 participants.tsv has only participant_id, but the release text states a uniform population ("30 female participants (average age: 21.2, SD: 0.86, range 20-22)"). Suggest a participants_note saying all are female (release text) and that individual ages are not given. The file header `Sex,Male` / `Age, 0y` are template placeholders and must not be used.
P3-2 The measured per-channel wavelengths (column labels 702.3-704.5 / 827.9-830.1 nm) could go into channels.tsv `wavelength_actual` (NEEDS_CODE). They are stored as the nominal 695/830, which is disclosed.

## Checks performed
- Source Subject01.csv (CRLF): 40 header lines, then `Data`. Header row has 110 columns (Probe1, CH1(703.7) .. CH52(829.4), Mark, Time, BodyMovement, RemovalMark, PreScan). `Sampling Period[s],0.1`, `Mode,3x11`, `Wave[nm],695,830`. The Time column (clock time) advances 10.3 s over 103 rows, consistent with 10 Hz over the whole file (5898 rows, 589.8 s).
- Output sub-01 SNIRF (h5py): (5898, 104); wavelengths [695, 830]; channel k / wavelength order equal to the csv column order. Row 1 (2.21221924 2.34054565 2.21298218 1.62872314) and the last row (2.75283813 2.39135742) are equal to the source. Four stim groups (1, 2, 4, 9), and the onsets equal (row-1)/10.
- kind_map: the 7xx and 8xx labels map one-to-one (fixer test plus the header check). Subjects: Subject01..30 -> sub-01..30, which matches the release text (30 participants) and census (30).
- Privacy: the header fields ID (sponsor), Name (date-session code), Date (real acquisition date), Birth Date, Age and Sex are not carried over. grep of the tree for the year, the sponsor and the comment token found nothing. SNIRF MeasurementDate/Time is unknown. privacy.json shows 0 findings. Licence CC-BY-4.0 and authors match the census/DataCite.

## Not covered
- The MNE load check (coordinator). I did not inspect the .pos file contents or the paper's trial structure beyond the Mark timing.

## NEEDS_CODE
- readers_table onset/offset marker pairing with durations and labels (P1-1, shared with figshare_1406984).
- dataset_text.py README fixes (P2-1). read_hitachi_mes stim-channel fix and a .pos reader (P2-2). wavelength_actual column (P3-2).

## PROPOSED_CONFIG
```json
{
 "reader": "table",
 "include_regex": "^Subject\\d{2}\\.csv$",
 "table": {
  "kind": "csv",
  "sep": ",",
  "skiprows": 40,
  "header": true,
  "time_col": null,
  "fs": 10,
  "fs_source": "file header 'Sampling Period[s],0.1' (all 30 files); the clock-time Time column advances 0.1 s per row",
  "columns": "^CH\\d+\\(\\d+(?:\\.\\d+)?\\)$",
  "kind_map": {
   "raw:695": "\\((?:6[5-9]\\d|7[0-4]\\d)(?:\\.\\d+)?\\)",
   "raw:830": "\\((?:8[0-6]\\d)(?:\\.\\d+)?\\)"
  },
  "channel_regex": "^CH(\\d+)\\(",
  "marker_col": "Mark"
 },
 "subject_regex": "^Subject(\\d{2})\\.csv$",
 "subjects_expected": 30,
 "subjects_evidence": "figshare description: 'A dataset of 30 female participants ... with 1 csv file of brain data per subject'; 30 files Subject01..Subject30.csv",
 "task": "cosmetic",
 "wavelengths_evidence": "figshare description: 'ETG-4000 (Hitachi Medical Corporation ...), with two wavelengths of near-infrared light (695 and 830 nm)'; file header 'Wave[nm],695,830'. The per-channel measured wavelengths in the column labels (702.3-704.5 nm and 827.9-830.1 nm) are mapped to the nominal 695/830",
 "table_note": "Hitachi ETG-4000 MES csv exports (Mode 3x11, 52 channels): 40 header lines ending with 'Data', a header row 'Probe1,CH1(703.7),CH1(828.7),...,CH52(...),Mark,Time,BodyMovement,RemovalMark,PreScan', one row per sample. CH<k>(<wavelength>) columns are raw light intensities (unit not stated), 52 channels x 2 wavelengths.",
 "not_converted_note": "The 30 Subject<nn>.csv files are all converted; not converted: 30 Subject<nn>.pos digitiser files, Behavioral data.xlsx, Questionnaire data.xlsx and Trigger info.txt.",
 "participants_note": [
  "Release text: 30 female participants, average age 21.2 (SD 0.86, range 20-22); no per-subject demographics are given. The csv header fields Sex/Age are export-template placeholders and are not used."
 ],
 "events_note": "Events come from the Mark column; codes per the release's 'Trigger info.txt': 1 = Apply, 2 = Baseline, 4 = Evaluate, 9 = Type. Each phase is marked twice with the same code, at its start and at its end, so consecutive rows with the same trial_type are the onset and the offset of one phase (6 trials x 4 phases x 2 marks = 48 rows per recording); trial_type is the raw code and duration is n/a (the phase duration is the offset row minus the onset row).",
 "known_gaps": [
  "source/detector pairs of the ETG-4000 3x11 probe are not reconstructed by the table reader: S<k>_D<k> = channel k (mne.io.read_raw_hitachi would give them, but the converter's read_hitachi_mes currently crashes on the Mark/BodyMovement/RemovalMark/PreScan stim channels)",
  "3D digitiser positions (Subject<nn>.pos, Polhemus ISOTRAK II) are not converted",
  "intensity unit not stated",
  "per-channel measured wavelengths (702.3-704.5, 827.9-830.1 nm) are stored as the nominal 695/830 nm",
  "Behavioral data.xlsx and Questionnaire data.xlsx are not converted",
  "BodyMovement, RemovalMark and PreScan columns are not converted",
  "phase start and end marks are not paired into events with durations (both kept as rows)"
 ]
}
```
