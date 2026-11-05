# Review packet: figshare_28309157

- cid: figshare:28309157 | family: snirf | census format: nirs; nirx; snirf | device: NIRx | licence: CC-BY-4.0 | census hours 16.95 | census participants 39
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_28309157/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/e51079b965/scripts/fnirs_bids (commit e51079b965)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/e51079b965/scripts/fnirs_bids/configs/figshare_28309157.json

## Gate report
```json
{
 "id": "figshare_28309157",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1913,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1560,
   "warning:JSON_KEY_RECOMMENDED": 352,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 78,
  "ok": 78,
  "data_exact": 78,
  "n_times_ok": 78,
  "time_equal": 78,
  "mne_ok": 78
 },
 "events": {
  "expected": 3650,
  "tsv": 3650,
  "src_stim_rows": 3650,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 396,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 396,
 "bytes": 92299373,
 "subjects": 39,
 "hours": 16.822,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 78, 'nirs': 78, 'nirx': 78, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 4}; selected 78; ok 78; fail 0; subjects 39 (census measured 39); hours 16.822; subject rules {'auto:census': 78}
- errors: 0
- first and last recordings (of 78):
  - {"bids": "sub-01/nirs/sub-01_task-unknown_run-1_nirs.snirf", "n_times_src": 11182, "n_times_out": 11182, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 51, "events_tsv": 51, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 1099.24, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-01/nirs/sub-01_task-unknown_run-2_nirs.snirf", "n_times_src": 10543, "n_times_out": 10543, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 51, "events_tsv": 51, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 1036.42, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-10/nirs/sub-10_task-unknown_run-1_nirs.snirf", "n_times_src": 6762, "n_times_out": 6762, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 33, "events_tsv": 33, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 664.732, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-39/nirs/sub-39_task-unknown_run-1_nirs.snirf", "n_times_src": 6669, "n_times_out": 6669, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 33, "events_tsv": 33, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 655.589, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-39/nirs/sub-39_task-unknown_run-2_nirs.snirf", "n_times_src": 6608, "n_times_out": 6608, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 33, "events_tsv": 33, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 649.593, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 78, 'time_equal': 78, 'mne_ok': 78, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 78, 'events_from_snirf_stim': 78}

## Tree (top level + first subject; tree total 396 files)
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
  "Name": "Impact of transcranial alternating current stimulation on psychological stress (fNIRS, tACS and sham)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Khan, M. N. Afzal"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.28309157",
    "https://doi.org/10.1371/journal.pone.0319702"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "e51079b965",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.28309157",
      "URL": "https://doi.org/10.6084/m9.figshare.28309157"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1371/journal.pone.0319702)."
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
sub-31
sub-32
sub-33
sub-34
sub-35
sub-36
sub-37
sub-38
sub-39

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
# Impact of transcranial alternating current stimulation on psychological stress (fNIRS, tACS and sham)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

The data contains fNIRS recordings for two groups under stimulation, i.e., tACS and

## Source

- Repository: figshare (figshare:28309157)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.28309157
- URL: https://doi.org/10.6084/m9.figshare.28309157
- Creators (repository metadata): Khan, M. N. Afzal
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1371/journal.pone.0319702 (Impact of transcranial alternating current stimulation on psychological stress: A functional near-infrared spectroscopy study) [paper link (confirmed, reverse)]

## Contents of this copy

- Recordings converted: 78 of 78 selected (snirf files in the release); subjects: 39; total duration: 16.822 h.
- fNIRS recording files found by the census, by format: {'snirf': 78, 'nirs': 78, 'nirx': 78, 'listing_copies': 4}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'nirs': 85, 'wl1': 85, 'wl2': 85, 'roh': 85, 'hdr': 85, 'mat': 85, 'tri': 84}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 3120}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 39 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- The release holds folders for 39 participants; the paper reports 40. Group (tACS or sham) per participant is not given in the release folder structure.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 78 of 78 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 3650 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: 1; 2; 3; 4; 5.

## Known gaps

- Three recordings in a whole-day archive inside the S27 folder (about 358 s, 105 s and 5 s) were left out: they cannot be assigned to a participant. The archive's other members are identical copies of the S26 and S27 recordings converted here..
- sub-06 holds extra trigger codes 3-5 at short intervals; they are kept as recorded..


```
## sample sub-01/nirs/sub-01_task-unknown_run-1_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 40,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 7,
  "RecordingDuration": 1099.24,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-01/nirs/sub-01_task-unknown_run-1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D4 760	NIRSCWAMPLITUDE	S3	D4	760.0	n/a	good
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	n/a	good
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S6_D4 760	NIRSCWAMPLITUDE	S6	D4	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S7_D5 760	NIRSCWAMPLITUDE	S7	D5	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.0	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S3_D4 850	NIRSCWAMPLITUDE	S3	D4	850.0	n/a	good
S4_D2 850	NIRSCWAMPLITUDE	S4	D2	850.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S4_D5 850	NIRSCWAMPLITUDE	S4	D5	850.0	n/a	good
S5_D3 850	NIRSCWAMPLITUDE	S5	D3	
```
## sample sub-01/nirs/sub-01_task-unknown_run-1_events.tsv
```
onset	duration	trial_type	value
31.516032	10.0	1	1.0
52.00618667	10.0	2	1.0
69.42756267	10.0	1	1.0
89.89956267	10.0	2	1.0
107.3147093	10.0	1	1.0
127.78464	10.0	2	1.0
145.2019627	10.0	1	1.0
165.6848427	10.0	2	1.0
183.106752	10.0	1	1.0
203.5592107	10.0	2	1.0
220.9946027	10.0	1	1.0
242.134528	10.0	2	1.0
259.5834027	10.0	1	1.0
280.034304	10.0	2	1.0
298.925888	10.0	1	1.0
319.362496	10.0	2	1.0
336.795584	10.0	1	1.0
357.2837547	10.0	2	1.0
374.7003307	10.0	1	1.0
395.1546667	10.0	2	1.0
412.58784	10.0	1	1.0
434.035328	10.0	2	1.0
451.481984	10.0	1	1.0
471.9174613	10.0	2	1.0
489.3505493	10.0	1	1.0
510.6679893	10.0	2	1.0
528.100864	10.0	1	1.0
549.0327253	10.0	2	1.0
566.4996053	10.0	1	1.0
588.645504	10.0	2	1.0
607.6954027	10.0	1	1.0
631.0415147	10.0	2	1.0
648.4761813	10.0	1	1.0
672.7504427	10.0	2	1.0
691.9092053	10.0	1	1.0
717.188928	10.0	2	1.0
736.05984	10.0	1	1.0
763.33728	10.0	2	1.0
782.2107093	10.0	1	1.0
810.1121067	10.0	2	1.0
829.0137173	10.0	1	1.0
857.877632	10.0	2	1.0
877.053568	10.0	1	1.0
907.474048	10.0	2	1.0
926.396672	10.0	1	1.0
957.9053867	10.0	2	1.0
977.1328427	10.0	1	1.0
1010.415744	10.0	2	1.0
1029.289365	10.0	1	1.0
1063.775488	10.0	2	1.0
1082.646699	10.0	1	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z
S1	source	-51.83	55.753	37.164
S2	source	-54.498	68.788	-18.293
S3	source	-35.609	78.819	16.092
S4	source	-0.235	62.434	65.513
S5	source	0.181	89.249	-7.826
S6	source	35.272	78.97	16.408
S7	source	51.167	56.349	37.498
S8	source	54.021	69.084	-17.587
D1	detector	-64.987	49.59	10.244
D2	detector	-29.48	60.438	57.351
D3	detector	-29.23	85.182	-14.189
D4	detector	-0.04	83.39	31.683
D5	detector	28.847	60.759	57.469
D6	detector	29.184	85.158	-13.797
D7	detector	64.38	50.37	10.803

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
